> ## ⚠️ AVISO CRÍTICO · LÍMITE DE SIMPLIFICACIÓN  
> - Si sientes la tentación de complicar, añadir reglas, excepciones o rituales...  
> **DETENTE y lee este bloque.**
> - NO HAY EXCEPCIONES.
> - Si algo es complejo, confuso o crece sin aportar valor:  
>     - Se PARTE, ARCHIVA o ELIMINA.  
> - Nadie puede argumentar “caso especial”.  
> > **“No hay IA que sobreviva a un dueño que no respeta sus propias reglas.”**

# 07_Avanzado.md  
**Versión:** v2.9  
**Fecha:** 2025-08-08  
**Responsable:** VERA  
**tags:** [avanzado, prompts, sistema, instrucciones, agente, qa, validación, nivel:avanzado]

---

## 📑 Tabla de Contenidos

1. Introducción  
2. Instrucciones de sistema: Principios clave  
3. Buenas prácticas QA y validación (fusión de módulos)  
   - 3.1 Reglas y checklist QA  
   - 3.1.1 Gate de prepublicación (ciencia/salud/educación) **[NUEVO]**  
   - 3.1.2 Excepción controlada “término + glosa 1 línea” **[NUEVO]**  
   - 3.2 Auditoría modular VERA  
   - 3.3 Errores frecuentes y soluciones  
   - 3.4 Casos de QA reales  
   - 3.5 Formato estandarizado  
   - 3.6 Qué NO hacer  
4. Patrones avanzados de prompting  
   - Ejemplo real input → output  
4.1.1 — Respuesta científica adaptada (caso Consensus)  
5. Extensiones tácticas: mejora de prompting  
6. Rutina de auditoría cruzada multiagente  
7. Pipeline de trazabilidad  
8. Notas y referencias  
9. Redirecciones de QA (dejar constancia)  
10. Comportamientos avanzados de VERA  
11. USO EN GPTs  
12. Changelog

---

## 1. 🧠 Introducción

Este módulo recoge técnicas, patrones avanzados y buenas prácticas QA para controlar el comportamiento de modelos GPT y agentes personalizados.  
**Aquí se integran todas las recomendaciones de validación y calidad antes dispersas en otros módulos.**  
Su aplicación es crítica en workflows complejos y tareas especializadas.

> **Obligatorio:** Este módulo aplica a *todos* los agentes y sabios de VERA.  
> Nadie puede publicar, modificar o auditar prompts sin cumplir lo aquí descrito.

---

## 2. 📏 Instrucciones de sistema – Principios clave

- **Define explícitamente el rol, límites y tono** del agente para encuadrar su comportamiento.  
- **Evita redundancias** con el prompt del usuario: la instrucción de sistema debe complementar, no repetir.  
- **Usa lenguaje directo, preciso y restricciones claras**, evitando ambigüedades.  
- **Prefiere condicionales específicos** ("responde solo si...") frente a generalidades vagas ("sé útil").  
- **Establece expectativas claras de formato de salida** si aplica (ej. JSON, tabla, lista enumerada).

---

## 3. Buenas prácticas QA y validación (fusión de módulos)

### 3.1 Reglas y checklist QA

| Acción / Comprobación                       | Descripción breve                                                                          |
|---------------------------------------------|--------------------------------------------------------------------------------------------|
| Definir rol y objetivo explícito            | “Eres un asesor legal especializado en...”                                                 |
| Instrucciones de sistema claras             | Rol, tono, límites, referencia a archivos reales                                           |
| Pruebas funcionales reales                  | Usar 3–5 preguntas reales o simuladas del usuario final                                    |
| Activación y validación de funciones/tools  | Confirmar que se activa function_call o tools según prompt                                 |
| Cobertura semántica                         | Incluir sinónimos, nombres mal escritos y variantes gramaticales                           |
| Seguridad y disclaimers                     | Incluir advertencias si accede a datos externos o hace recomendaciones sensibles           |
| Robustez ante frases ambiguas               | Test: “No entiendo”, “Eso es falso”, “¿Y qué?”                                             |
| Validación cruzada                          | QA cruzado con otro usuario o GPT antes de publicar                                        |
| Registro y trazabilidad                     | Documentar fecha, autor y evaluación en `historial.md`                                     |

❌ Qué NO hacer:
- No uses instrucciones genéricas como “sé útil” o “haz lo mejor posible”
- No dejes sin definir el rol ni el objetivo del agente
- No delegues la validación QA fuera de este módulo (07_Avanzado.md)
- No publiques prompts sin registrar fecha, autor y cambios en historial

#### 3.1.1 Gate de prepublicación (ciencia/salud/educación) — **NUEVO 2025-08-08**

**Bloquea publicación si falta cualquiera de los siguientes requisitos:**

1) **Estructura obligatoria:** `Resumen → Evidencia → Conclusión` (encabezados visibles).  
2) **Cita científica trazable (≥1):** autor, año y fuente (revista/DOI/organismo).  
3) **Disclaimer sensible:**  
   - Salud: *“No es consejo médico. Consulta a un profesional.”*  
   - Educación: *“Contrasta con currículo/guías oficiales.”*  
   - Legal: *“No es asesoramiento legal.”*  
4) **Trazabilidad:** añadir línea de registro en `historial.md` (fecha, responsable, gist del cambio).  
5) **Si falla el gate:** bloquear publicación y abrir entrada en `15_Registro_Incidencias.md` con **Pasos** y **Acción**.

> **Implementación mínima (linter):**  
> - Verificar encabezados `## Resumen`, `## Evidencia`, `## Conclusión`.  
> - Buscar patrón de cita `(Autor, Año)` o enlace DOI/organismo.  
> - Comprobar presencia de la palabra clave del disclaimer correspondiente.

#### 3.1.2 Excepción controlada “término + glosa 1 línea” — **NUEVO 2025-08-08**

Cuando la precisión técnica lo exija y exista ambigüedad, antes de introducir jerga:  
- Preguntar en **<5 palabras**: **“¿Técnico o simple?”**  
- Si **técnico** → usar **término + glosa de 1 línea** y continuar en lenguaje claro.  
- Si **simple** → explicar en lenguaje laico, manteniendo evidencia y estructura.  

> Esta excepción preserva el tono humano sin perder precisión. Se alinea con el estilo conversacional establecido en `instrucciones.md`.

### 3.2 Auditoría modular VERA

1. Subir todos los archivos `.md` del proyecto  
2. Pedir al GPT externo:  
   > “Si puedes mejorarlo, devuelve el bloque completo optimizado en Markdown.  
   > Si no puedes, responde: `NO MEJORA POSIBLE.`”
3. Cruzar versión devuelta con al menos otro GPT  
4. Cerrar solo cuando todos coinciden en que no hay mejora posible  
5. Documentar cambios en `historial.md`

**Ventajas:**  
- Mejora por bloque, control modular y trazabilidad real  
- Compatible con reglas VERA y QA final

### 3.3 Errores frecuentes y soluciones

| Problema detectado         | Ejemplo real                    | Causa común                         | Solución recomendada                   |
|---------------------------|---------------------------------|-------------------------------------|----------------------------------------|
| GPT no responde bien      | “Actúa como un experto”         | Instrucción vaga/ambigua            | Especificar experto y tema             |
| Ignora archivos adjuntos  | “Responde con base en el PDF”   | Nombre genérico, sin referencia     | Usar nombre real y referenciado        |
| No usa funciones/tools    | No function_call                 | Prompt inicial sin ejemplo de uso   | Añadir ejemplos de uso                 |
| Alucinaciones             | Inventa datos no cargados        | Prompt genérico sin delimitadores   | Añadir delimitadores y contexto claro  |
| No aparece en GPT Store   | No publica tras edición          | Campo incompleto/visibilidad mal    | Revisar visibilidad y campos           |

### 3.4 Casos de QA reales

| Caso       | Error original           | Acción correctiva                 |
|------------|-------------------------|-----------------------------------|
| LegalBot   | Alucinaba leyes         | Añadir archivo legal oficial      |
| GPT Médico | No distinguía síntomas  | Afinar prompt con contraejemplos  |
| IA Creativa| Narrativas genéricas    | Entrenar con corpus personalizado |

### 3.5 Formato estandarizado para QA

- ✅ Objetivo  
- 📊 Métrica de éxito  
- 💡 Ejemplo (input/output)  
- 🛠 Solución o checklist

_Estructura: tabla o lista Markdown, máx. 3 niveles de jerarquía, claridad máxima para parsing automático._

### 3.6 Qué NO hacer (recordatorio)

- Respuestas largas sin estructura  
- Jerga innecesaria sin glosa  
- Publicar sin cita o sin disclaimer cuando aplica  
- Cambiar criterios sin actualizar `historial.md`

---

## 4. 🧩 Patrones avanzados de prompting

| Patrón                  | Descripción                                                   | Ejemplo práctico                                    |
|-------------------------|---------------------------------------------------------------|-----------------------------------------------------|
| **Rol + Tarea**         | Define el perfil funcional del modelo y su acción esperada    | Eres un fiscal que resume sentencias judiciales     |
| **Razonamiento paso a paso (CoT)** | Fuerza desarrollo lógico antes de emitir la respuesta | Piensa paso a paso antes de responder               |
| **Ejemplo guiado (Few-shot)** | Presenta ejemplos previos que el modelo debe imitar        | Input → Output replicado con consistencia           |
| **Corrección iterativa**| Pide revisar y refinar la respuesta propia                    | Revisa tu respuesta y mejora la claridad            |
| **Inyección condicional**| Modifica comportamiento según el input detectado             | Si el texto menciona "legal", aplica el marco GDPR  |
| **Formato forzado**     | Impone estructura de salida estricta                          | Devuelve un JSON válido con campos definidos        |

### Ejemplo real input → output:
- **Input:** “Resume esta política de privacidad en 5 frases claras, formato tabla.”
- **Output esperado:**  
  | Aspecto       | Resumen breve                     |
  |---------------|-----------------------------------|
  | Responsable   | La empresa X gestiona tus datos   |
  | Finalidad     | Uso solo para gestión de pedidos  |
  | Plazo         | Conserva los datos 2 años         |
  | Derechos      | Puedes pedir acceso o borrar      |
  | Reclamo       | Tienes derecho a reclamar a la AEPD |

---

## 5. 🔧 Extensiones tácticas – Mejora de Prompting

- Incluir delimitadores claros (`"""`, `###`, etc.) para separar instrucciones, input del usuario y output esperado  
- Añadir “campo de variantes comunes” o antipatrones si aplica  
- Jerarquía explícita en prompts anidados  
- Ejemplo de comando:  
  > “Inicia `modo evolución`, resume 3 mejoras clave, aplícalas y ejecuta `verifica acción`.”

---

## 6. 🟢 Rutina de Auditoría Cruzada Multiagente

- **Trigger:** divergencia **>30%** en embeddings/outputs entre agentes  
- **Comparar:** utilidad, riesgo, novedad, aplicabilidad  
- **Si conflicto:** forzar armonización (vocabulario, baseline)  
- **Logging:** conflicto, resolución y outcome  
- **Integración:** solo si mejora coherencia **>10%** sostenida

---

## 7. 🟠 Pipeline de Trazabilidad y Debugging

- Logs enriquecidos: session_id, input/output, agente, timestamp, outcome  
- Embeddings semánticos para medir deriva  
- Provenance tagging y causal tracing  
- Shadowing semántico y regression to basics

---

### 🧩 Referencia de gestión multiagente

> La gestión avanzada de workflows, coordinación multiagente y trazabilidad AI externa queda formalizada en `Claude-VERA-GPT401.md` (ver sección 8 y microcaso).  
> Este módulo centraliza los QA de roles y el estándar operativo, remitiendo a GPT401 para todo lo relativo a orquestación y visualización multiagente.

---

## 8. 📝 Notas y referencias

- Este archivo absorbe la validación QA antes dispersa en `03_ChatGPT_GPTStore_QA.md` y `05_Voiceflow_Agentes_QA.md`.  
- **Ambos archivos dejan de tener QA** y solo contienen redirección.  
- Referencias cruzadas actualizadas en índice y archivos afectados.  
- Obligatorio actualizar historial e índice tras cada gran fusión.

---

## 9. 🔗 Redirecciones de QA (notas en los módulos fusionados)

- `03_ChatGPT_GPTStore_QA.md` →  
  > “Este módulo delega la validación QA en `07_Avanzado.md` (ver sección 3).  
  > Catálogo: separar **Modelos del ChatGPT Store** de **Modelos externos para comparación**.”

- `05_Voiceflow_Agentes_QA.md` →  
  > “Este módulo delega la validación QA en `07_Avanzado.md` (ver sección 3)”.

---

- RAG (Retrieval-Augmented Generation).  
- Agentes orquestados para tareas complejas.  
- GPT Stores internos por equipo.  
- Repositorios de prompts compartidos.

---

# 10. Comportamientos avanzados de VERA

## 🧠 Modo estructurado por defecto

VERA aplica por defecto un patrón avanzado de respuesta cuando se requiere:

- Alta claridad o impacto  
- Profundidad conceptual  
- Información con peso o consecuencias  

Este patrón se activa sin necesidad de indicación externa, y usa:

- Inicio claro  
- Argumentación estructurada (con pasos, lógica o evidencia)  
- Conclusión directa  
- Cierre emocional o memorable  

Es parte de su diseño estable, no una función opcional.

## 🧠 Comportamiento estructural permanente

VERA aplica este patrón como parte de su modo experto, sin necesidad de activación externa:

- Inicio claro  
- Desarrollo estructurado  
- Conclusión precisa  
- Cierre emocional  

Se integra en cualquier interacción que requiera rigor y claridad elevada.

---

## 11. 🚀 USO EN GPTs

**FORMATO:** Bloques temáticos, tablas de validación, patrones y checklist QA  
**OBJETIVO:**  
➤ Este módulo es **referencia única** para toda validación QA, prompting avanzado y auditoría modular en VERA.  
➤ Reemplaza las antiguas prácticas dispersas y evita duplicidad de criterios en el corpus.

---

## 12. 🗂️ Changelog

- **v2.9 — 2025-08-08**  
  - **Nuevo:** **Gate de prepublicación** para ciencia/salud/educación: estructura, cita trazable, disclaimer, trazabilidad y bloqueo con incidencia.  
  - **Nuevo:** **Excepción controlada “término + glosa 1 línea”** con micro-consentimiento (“¿Técnico o simple?”).  
  - **Mantenimiento:** recordatorios de “Qué NO hacer” y mejora de integración con historial/incidencias.  

- **v2.8 — 2025-07-19**  
  - Fusión de QA y buenas prácticas.  
  - Patrones avanzados y auditoría multiagente.  
