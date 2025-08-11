> ## ⚠️ AVISO CRÍTICO · LÍMITE DE SIMPLIFICACIÓN  
> - Si sientes la tentación de complicar, añadir reglas, excepciones o rituales...  
> **DETENTE y lee este bloque.**
> - NO HAY EXCEPCIONES.
> - Si algo es complejo, confuso o crece sin aportar valor:  
>     - Se PARTE, ARCHIVA o ELIMINA.  
> - Nadie puede argumentar “caso especial”.  
> > **“No hay IA que sobreviva a un dueño que no respeta sus propias reglas.”**

# 01_Fundamentos_y_Herramientas.md  
**Versión:** v3.1  
**Fecha:** 2025-08-08  
**Responsable:** VERA  
**tags:** [fundamentos, herramientas, glosario, curso, técnica, nivel:sistema, gpt-5, gpt-5-thinking]

---

## 🧱 Objetivo del módulo

Definir los fundamentos, modelos, herramientas y conceptos clave para el uso y despliegue de VERA, incluyendo el glosario y las mejores prácticas técnicas.  
Este módulo es **referencia única** para cualquier persona o agente que necesite comprender la base funcional del sistema.

---

## 📚 Sección Técnica Integrada

### Glosario de términos (fusión con `10_Glosario.md`)

| Término                    | Definición breve                                                                 |
|----------------------------|-----------------------------------------------------------------------------------|
| Agente                     | Programa autónomo basado en IA que responde, actúa o coordina tareas             |
| API                        | Interfaz para comunicación entre sistemas con peticiones/respuestas              |
| Archivo modular `.md`      | Documento Markdown estructurado por secciones y con metadatos                    |
| Chunking                   | Proceso de dividir contenido extenso en partes más pequeñas                      |
| Contexto                   | Info relevante usada por el modelo para generar respuesta                        |
| Custom Instructions        | Instrucciones del sistema que definen comportamiento de un GPT                   |
| Dataset de regresión       | Conjunto de entradas históricas para validar comportamiento esperado             |
| Embedding                  | Representación vectorial de texto para búsquedas semánticas                      |
| Eval                       | Evaluación automática de calidad o desempeño de una salida de IA                 |
| Fine-tuning                | Ajuste del modelo con datos específicos para tareas concretas                    |
| Función (tool/action)      | Componente conectado a GPT que permite ejecutar código o consultar fuentes externas|
| GPT                        | Generative Pre-trained Transformer (modelo de lenguaje entrenado por OpenAI)    |
| IA generativa              | IA que produce contenido nuevo (texto, imagen, audio, video)                     |
| Indexación (de archivos)   | Añadir archivos al sistema para consulta estructurada por GPT                    |
| Latencia                   | Tiempo entre petición y respuesta de un modelo                                   |
| LLM                        | Large Language Model. Modelo de lenguaje de gran escala                         |
| Output                     | Resultado generado por un GPT                                                    |
| Prompt                     | Instrucción que da lugar a una respuesta del modelo                              |
| Prompt Engineering         | Diseño estratégico de instrucciones para obtener salidas útiles                  |
| QA                         | Quality Assurance. Proceso de validación funcional, semántica y técnica          |
| RAG                        | Retrieval-Augmented Generation: búsquedas externas + generación de texto         |
| Score                      | Valor numérico asignado a una salida o desempeño del modelo                      |
| Token                      | Unidad mínima de texto interpretada por el modelo                                |
| Track de conversación      | Secuencia de mensajes intercambiados con el modelo                              |
| Validación cruzada         | Evaluación por más de una persona/sistema para reducir sesgo                     |
| Vector Store               | Base de datos de vectores usada para búsquedas semánticas                       |

---

## 🧠 Modelos vigentes en la plataforma ChatGPT (agosto 2025)

> **Sustitución vigente:** Los **únicos** modelos operativos en la plataforma son **GPT-5** y **GPT-5 Thinking**.  
> Toda mención previa a GPT-4.x, o3/o4, etc. se considera **histórica** o **comparativa externa**.

| Modelo            | Uso principal en VERA                                     | Rol recomendado |
|-------------------|------------------------------------------------------------|-----------------|
| **GPT-5 Thinking**| Razonamiento profundo, planificación, verificación, CoT    | Gate de QA, diseño de planes, resolución de ambigüedad |
| **GPT-5**         | Asistencia multimodal general, redacción, síntesis y análisis | Producción general, revisión rápida, coordinación |

**Selección operativa:**  
- Tareas críticas/ambiguas → **GPT-5 Thinking**.  
- Flujo diario y entregables → **GPT-5**.  
- Cualquier cambio del modelo activo **requiere aprobación** (ver `17_Entrenamiento_InterIA.md`, Paso 0).

---

## 🔭 Modelos externos para comparación/entrenamiento InterIA *(no Store de ChatGPT)*

Se mantienen como **referencia comparativa** y para sesiones de entrenamiento InterIA: **Claude 4**, **Gemini 2.5**, **Grok 4**, **LLaMA 3**, **Mixtral**, **DeepSeek**, etc.  
Su papel es **benchmark/inspiración**; no se publican como GPTs en la plataforma.

---

## 🛠 Herramientas base

| Herramienta           | Descripción breve                                   | Uso recomendado                                   |
|-----------------------|-----------------------------------------------------|---------------------------------------------------|
| **ChatGPT (OpenAI)**  | **GPT-5** y **GPT-5 Thinking**                      | General, redacción, código, QA, coordinación      |
| Claude 4 (Anthropic)  | Análisis extenso, workflows, multiagente            | Entrenamiento InterIA y validación cruzada        |
| Gemini 2.5 Pro        | Integración Apps/Docs, vídeo, contexto largo        | Proyectos multimedia y auditorías comparativas     |
| LLaMA 3 / Mixtral     | Open-source local, control total                    | Prototipos on-prem / bajo coste                    |
| DeepSeek              | MOE y código                                        | Validación técnica y prompts críticos              |

> **Regla:** si una herramienta externa sugiere mejoras ≥10% medibles, se propone su integración formal (ver `14_Evolución_Structural.md`).

---

## 🎓 Conceptos clave de curso ChatGPT (fusión `06_Curso_de_ChatGPT.md`)

- **Diferencia entre prompt e instrucción de sistema:**  
  - El prompt es la petición directa.  
  - La instrucción de sistema define el comportamiento base del agente.

- **Estructura recomendada para prompts:**  
  1) Objetivo claro · 2) Contexto o ejemplo · 3) Formato de salida · 4) Restricciones

- **Checklist de validación para prompts:**  
  - ¿Rol del agente definido?  
  - ¿Tarea y resultado esperados claros?  
  - ¿Ambigüedades reducidas?  
  - ¿Salida parseable/revisable?

---

## 🔄 Actualización Estratégica: Núcleo Predictivo y Aprendizaje Autónomo

El sistema VERA incorpora desde la versión v6.2 los siguientes módulos clave:

- **TEMPUS 2.2**: núcleo predictivo/antifrágil (tensión, urgencia, momentum, señales).  
- **GENIUS 2.2**: aprendizaje antifrágil en 6 fases (ajustes dinámicos, transferencia de patrones, sincronización táctica).

> Toda acción estratégica pasa por **TEMPUS 2.2**. Sin predicción, **no hay ejecución**.

---

## 🧩 Identificación y Escalado de Casos de Uso

- Selección por frecuencia, volumen, complejidad y sensibilidad.  
- Matrices de viabilidad: impacto, esfuerzo, madurez.  
- Pilotos con KPIs definidos desde el inicio.  
- Escalado gobernado con soporte técnico y ético.  
- Revisión continua IA-negocio.

---

## 🚀 USO EN GPTs

**FORMATO:**  
- Tabla de modelos vigentes (GPT-5 / GPT-5 Thinking)  
- Glosario técnico  
- Plantillas y checklists  
- Ejemplos de prompts y validación

**OBJETIVO:**  
➤ Ser el módulo de referencia para formación, onboarding y revisión técnica en VERA.  
➤ Todo agente parte de aquí y respeta estas definiciones y prácticas.

---
