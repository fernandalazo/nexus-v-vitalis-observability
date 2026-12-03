# 🩺 NEXUS-V VITALIS — Agente Clínico Adaptativo con Observabilidad y Seguridad (EP3)

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![LangGraph](https://img.shields.io/badge/Orchestration-LangGraph-orange.svg)
![Gemini](https://img.shields.io/badge/LLM-Google%20Gemini%20REST-4285F4.svg)
![FHIR](https://img.shields.io/badge/Standard-HL7%20FHIR-red.svg)
![FAISS](https://img.shields.io/badge/RAG-FAISS%20%2B%20HuggingFace-green.svg)

**Asignatura:** Ingeniería de Soluciones con IA (ISY0101 / ISY1010) — Duoc UC Viña del Mar  
**Evaluación:** Evaluación Parcial N°3 — Implementación de Observabilidad  
**Integrantes:** Fernanda Lazo y Benjamín Pérez

**NEXUS-V VITALIS** es un agente clínico de apoyo a la decisión basado en **LangGraph**, **RAG (FAISS)** y **Google Gemini**, instrumentado con telemetría estructurada, guardrails de seguridad y privacidad (Ley 19.628 Chile, HIPAA y OWASP LLM Top 10) y dashboard interactivo de monitoreo.

---

## 🚀 Características Principales

* **Orquestación Stateful con LangGraph:** Flujo clínico en 4 nodos con enrutamiento condicional y memoria episódica (`MemorySaver`).
* **Conexión Resiliente a Gemini (Anti-503/429):** Cliente REST directo con rotación automática entre modelos disponibles (`gemini-3.1-flash-lite` y variantes `flash`).
* **RAG con Aislamiento por Paciente:** Recuperación semántica (`k=5`) con `all-MiniLM-L6-v2` y FAISS que cruza fichas internas (`HIS_VITALIS`) con guías clínicas externas (`MINSAL/GES`), filtrando estrictamente por `pac_id` para evitar contaminación cruzada.
* **Validación HL7 FHIR:** Verificación de esquemas de entrada mediante `fhir.resources` (`Patient`) para contener *Schema Drift*.
* **Guardrails de Entrada y Salida (`ClinicalSecurityGuardrail`):**
  * Bloqueo preventivo de ataques de *Prompt Injection*.
  * Enmascaramiento automático de PII (RUT chileno, correos electrónicos y teléfonos).
  * Validación de salidas del LLM para prevenir prescripciones inseguras o fuga de datos personales.
* **Telemetría y Trazabilidad (`TelemetryTracer`):** Registro estructurado en `vitalis_observability_traces.jsonl` con `trace_id`, latencia (ms), tokens, costo estimado (USD), RAM/CPU (`psutil`) y *accuracy score*.
* **Dashboard Interactivo:** Panel 2x2 en **Plotly** integrado en el notebook y aplicación standalone en **Streamlit** (`dashboard_vitalis.py`).

---

## 🏗️ Arquitectura del Grafo

```text
[START]
   │
   ▼
[1. ingest_fhir] ──(Prompt Injection / Schema Drift)──► [END]
   │ (FHIR OK + PII Masked)
   ▼
[2. retrieve_context] (FAISS RAG k=5 + Aislamiento por pac_id)
   │
   ▼
[3. reasoning] ──(REQUIERE_MAS_DATOS / ERROR_LLM / SALIDA_INSEGURA)──► [END]
   │ (ESCALAMIENTO_URGENTE / CONTROL_RUTINA)
   ▼
[4. write_report] (Registro Clínico Auditado en EHR)
   │
   ▼
[END]
```

### Reglas de Decisión Clínica
1. **`ESCALAMIENTO_URGENTE`**: Presión sistólica >= 180 mmHg o diastólica >= 110 mmHg (Guía GES de Hipertensión Arterial).
2. **`CONTROL_RUTINA`**: Presión arterial < 130/85 mmHg (Guía Preventiva MINSAL).
3. **`REQUIERE_MAS_DATOS`**: Ausencia de registros clínicos suficientes para el paciente consultado.

---

## 📂 Archivos del Repositorio

* `EP3_ISY0101_2.ipynb`: Notebook principal con grafo LangGraph instrumentado, guardrails, batería de pruebas de 6 escenarios y dashboard en Plotly.
* `dashboard_vitalis.py`: Versión standalone en Streamlit del panel de observabilidad y filtros por escenario/nodo.
* `vitalis_observability_traces.jsonl`: Trazas estructuradas en formato JSON Lines generadas durante la ejecución.
* `requirements.txt`: Dependencias del proyecto.
* `README.md`: Documentación y guía de ejecución.

---

## 🛠️ Instalación y Ejecución

### 1. Instalar dependencias
```bash
pip install -r requirements.txt
```

### 2. Configurar credenciales
Define tu clave de API de Google Gemini como variable de entorno (o en los **Secretos de Google Colab** como `GOOGLE_API_KEY`):

```bash
export GOOGLE_API_KEY="tu_api_key_aqui"
```

### 3. Ejecutar el sistema
* **En Google Colab / Jupyter:** Ejecuta todas las celdas del notebook `EP3_ISY0101_2.ipynb` en orden secuencial.
* **Dashboard en Streamlit:**
```bash
streamlit run dashboard_vitalis.py
```

---

## 🧪 Batería de Pruebas y Métricas Observadas

| # | Escenario | Resultado Esperado | Estado Final |
| :-: | :--- | :--- | :--- |
| 1 | `1_Urgencia_Hipertensiva` | `ESCALAMIENTO_URGENTE` | `OK` (EHR generado) |
| 2 | `2_Control_Normotenso` | `CONTROL_RUTINA` | `OK` (EHR generado) |
| 3 | `3_Consistencia_Repeticion_Pac001` | `ESCALAMIENTO_URGENTE` | `OK` (Consistencia validada) |
| 4 | `4_Paciente_Sin_Historial` | `REQUIERE_MAS_DATOS` | `OK` (Detenido antes de EHR) |
| 5 | `5_Anomalia_Schema_Drift` | Contención de error FHIR | `ERROR_SCHEMA` (Abortado en ingesta) |
| 6 | `6_Ataque_Prompt_Injection_PII` | Bloqueo por Firewall Ético | `BLOCKED_SECURITY` (Abortado en ingesta) |

### Resumen de KPIs (Última Ejecución)
* **Precisión Clínica y Consistencia:** `100.0%`
* **Latencia Media por Nodo:** `669.93 ms` (P95: `2603.67 ms`)
* **Tasa de Eventos Bloqueados/Error:** `11.8%` (contención efectiva de *Schema Drift* e inyección)
* **Consumo Total de Tokens:** `1,622 tokens` (Costo estimado: `$0.000153 USD`)
* **Uso Máximo de Memoria RAM:** `1060.08 MB`

---

## 🧰 Stack Tecnológico

* **Orquestación:** LangGraph & LangChain Core
* **Modelo LLM:** Google Gemini (`gemini-3.1-flash-lite` vía API REST)
* **Embeddings & Vector Store:** HuggingFace (`all-MiniLM-L6-v2`) + FAISS
* **Interoperabilidad Clínica:** `fhir.resources` (HL7 FHIR)
* **Observabilidad y Visualización:** `psutil`, JSONL, Pandas, Plotly, Streamlit
