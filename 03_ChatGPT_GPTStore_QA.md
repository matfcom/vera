# 03_ChatGPT_GPTStore_QA.md  
**Versión:** v2.6  
**Fecha:** 2025-08-08  
**Responsable:** VERA  
**tags:** [qa, chatgpt, gptstore, errores, soluciones, validación, nivel:intermedio]

---

## ⚠️ AVISO CRÍTICO · LÍMITE DE SIMPLIFICACIÓN  
- Si sientes la tentación de complicar, añadir reglas, excepciones o rituales...  
**DETENTE y lee este bloque.**  
- **NO HAY EXCEPCIONES.**  
- Si algo es complejo, confuso o crece sin aportar valor:  
  - Se **PARTE**, **ARCHIVA** o **ELIMINA**.  
- Nadie puede argumentar “caso especial”.  
> **“No hay IA que sobreviva a un dueño que no respeta sus propias reglas.”**

---

## ✅ Estado 2025-08-08 — **Thin redirect obligatorio a `07_Avanzado.md`**

Este módulo queda como **guía de contexto** y catálogo; la **validación QA oficial y obligatoria** pasa a `07_Avanzado.md` (sección 3).  
- **Publicación sin pasar por `07_Avanzado.md` = INVÁLIDA.**  
- Este archivo **no sustituye** los gates, checklists ni linter de `07`.  
- El contenido histórico de QA que sigue **se conserva** por utilidad didáctica, pero **no** exime de cumplir `07`.

---

## 🗃️ NUEVO — Separación de catálogos (julio 2025)

### A) **Modelos del ChatGPT Store** (para crear/servir GPTs en la plataforma ChatGPT)
- **GPT-4o** — multimodal generalista.  
- **GPT-4.5 (Orion)** — conversación natural, redacción emocional.  
- **GPT-4.1 / GPT-4.1 mini** — código, razonamiento técnico.  
- **o3 / o3-pro / o4-mini** — énfasis en razonamiento STEM y coste/latencia.

> Selección: elige **según caso de uso** (multimodalidad, código, tono, coste).  
> Precios y límites **cambian**; comprueba la ficha oficial antes de decidir.

### B) **Modelos externos para comparación** (no disponibles en la Store de ChatGPT)
- **Claude 4 (Opus/Sonnet)** — análisis y redacción profunda.  
- **Gemini 2.5 (Pro/Flash)** — contexto alto y vídeo/voz.  
- **Grok 4**, **DeepSeek Chat**, **Meta/LLaMA 3**, **Perplexity**, **Poe**, **YouChat**, **Lumio**, etc.  

> Uso: **benchmark, inspiración de estilos o validación cruzada** en entrenamientos InterIA.  
> **No** se publican como GPTs en la Store; su papel es **comparativo**.

---

## 🧩 ¿Qué es un GPT personalizado?

Un GPT personalizado es una instancia de ChatGPT adaptada mediante instrucciones, archivos, herramientas y funciones específicas para resolver tareas concretas.  
Se puede crear desde la interfaz de ChatGPT sin programar y puede publicarse en la GPT Store o usarse de forma privada.

---

## 🧱 ¿Qué incluye un GPT?

- **Nombre y descripción**  
- **Instrucciones del sistema** (Custom Instructions)  
- **Archivos cargados**  
- **Funciones integradas** (actions, tools)  
- **Prompt de inicio**  
- **Icono, etiquetas y visibilidad** pública o privada

---

## 🚫 Errores frecuentes y soluciones

| Problema detectado         | Ejemplo real                        | Causa común                           | Solución recomendada                           |
|---------------------------|-------------------------------------|----------------------------------------|-----------------------------------------------|
| GPT no responde bien      | `Actúa como un experto`             | Instrucción vaga o ambigua             | Especificar el tipo de experto y el tema       |
| Ignora archivos adjuntos  | `Responde con base en el PDF`       | Nombre genérico o sin referencia real  | Usar nombres como `manual_seguridad_2024.pdf`  |
| No usa funciones/tools    | No genera `function_call` esperado  | Prompt inicial sin ejemplo de uso      | Añadir ejemplos como "Usa 'buscar_cliente()'"  |
| GPT alucina respuestas    | Inventa datos que no están en archivo| Prompt genérico sin delimitadores      | Añadir delimitadores y contenido estructurado   |
| No aparece en GPT Store   | No se publica tras edición          | Campo incompleto o error de visibilidad| Revisar visibilidad y publicar de nuevo         |

---

## 🧪 Validación QA recomendada  *(histórico; hoy rige `07_Avanzado.md`)*

1. **Verificar Custom Instructions**  
   ➤ Rol claro en la primera línea (ej. “Eres un abogado especializado en...”)  
   ➤ Tono acorde al uso (formal, lúdico, técnico, etc.)  
   ➤ Revisión cruzada con nombres de archivos cargados

2. **Pruebas funcionales**  
   ➤ 3–5 preguntas reales o simuladas del usuario final  
   ➤ Confirmar activación de functions/tools (cuando existan) vía `function_call`

3. **Cobertura semántica**  
   ➤ Sinónimos, nombres mal escritos y variantes gramaticales

4. **Seguridad y privacidad**  
   ➤ Disclaimers si accede a datos externos o recomienda temas sensibles  
   ➤ Evitar deducciones de datos sensibles

5. **Prueba de robustez**  
   ➤ Frases ambiguas o de tensión: “No entiendo”, “Eso es falso”, “¿Y qué?”

---

## 📊 Comparativa entre tipos de GPT

| Tipo                        | Visible en Store | Usa archivos | Usa funciones | Compartible | Uso recomendado            |
|-----------------------------|------------------|--------------|---------------|-------------|----------------------------|
| GPT privado                 | No               | Sí           | Opcional      | No          | Desarrollo interno seguro  |
| GPT compartido por enlace  | No               | Sí           | Sí            | Sí          | Testing o feedback externo |
| GPT público                 | Sí               | Sí           | Sí            | Sí          | Portafolio o distribución  |

> ℹ️ Los GPT públicos pueden recolectar datos de uso si se vinculan con herramientas externas (analytics/CRM). Revisa privacidad.

---

## 🛠 Casos de QA reales (resumidos)

| Caso       | Error original                     | Acción correctiva                          |
|------------|------------------------------------|--------------------------------------------|
| LegalBot   | Alucinaba leyes inventadas         | Archivo legal oficial + disclaimers        |
| GPT Médico | No distinguía síntomas similares   | Prompt con contraejemplos                  |
| IA Creativa| Repetía fórmulas narrativas        | Corpus personalizado                        |

---

## 📌 Recomendaciones de publicación

➤ Usa iconos y nombres únicos (evita “Asistente IA”).  
➤ Revisa `Custom Instructions` con otra persona antes de publicar.  
➤ No publiques GPTs con datos privados o sensibles.  
➤ Añade 1 pregunta de ejemplo real en el prompt inicial.

---

## 🔄 Auditoría modular por bloques (método colaborativo VERA)

Este método permite auditar un GPT completo evaluando cada archivo `.md` por separado, con máxima calidad y validación cruzada real.

### 🛠 Procedimiento

1. Subir todos los archivos `.md` del proyecto  
2. Para cada archivo, pedir al GPT externo:  
   > “Si puedes mejorarlo, devuelve el bloque completo optimizado en Markdown.  
   > Si no puedes, responde: `NO MEJORA POSIBLE.`”  
3. Cruzar la versión devuelta con al menos otro GPT  
4. Cerrar solo cuando todos coinciden en que no hay mejora posible  
5. Documentar cambios aceptados en `historial.md`

### ✅ Ventajas

- Revisión concreta, sin diagnósticos vagos  
- Mejora por bloque, no por intuición  
- Control modular y trazabilidad real  
- Compatible con reglas VERA y QA final

---

## 📎 **Anexo histórico** — “Modelos disponibles en ChatGPT Store (julio 2025)” *(previo a la separación)*

> **Nota:** Se conserva **íntegro** por trazabilidad. La **sección oficial vigente** es “Separación de catálogos”.

- **GPT-4o**: multimodal (texto, imagen, audio, vídeo) con 128 K tokens; $2.5 / $10 por millón tokens :contentReference[oaicite:1]{index=1}  
- **GPT-4.5 (Orion)**: fluido y emocional, contexto 128 K; $10 / $30 por millón tokens :contentReference[oaicite:2]{index=2}  
- **GPT-4.1 / mini**: especializado en código y técnico. GPT-4.1: $2 / $8 in/out; mini: $0.40 / $1.60 :contentReference[oaicite:3]{index=3}  
- **o3 / o3-pro** y **o4-mini**: razonamiento STEM, contextos 200 K; estimado $1–$2 in / $4–$8 out :contentReference[oaicite:4]{index=4}  
- **Claude Sonnet 4 / Opus 4**: 200 K tokens; Sonnet: $3 / $15; Opus: $15 / $75 :contentReference[oaicite:5]{index=5}  
- **Gemini 2.5 Pro**: 1 M contexto; aún no tarifas oficiales; uso experimental en Google AI Studio :contentReference[oaicite:6]{index=6}  
- **Grok 4**: 256 K tokens; $30–$300/mes, datos en tiempo real, código :contentReference[oaicite:7]{index=7}  

**Nota:** Precios sujetos a cambios; para uso en VERA, elige modelo según necesidad (redacción, código, multimodalidad, etc.).

---

ficha_tecnica:
  objetivo: "Compilar y validar preguntas frecuentes para soporte y formación en VERA."
  alcance: "Usuarios finales, equipos de soporte y formación."
  dependencias: ["Estructuración_de_Conocimiento.md", "01_Fundamentos_y_Herramientas.md"]
  revisores: ["VERA", "Miguel Ángel"]
  fecha_validacion: "2025-07-25"
  ejemplos_queries:
    - "¿Cuáles son las preguntas frecuentes más comunes?"
    - "¿Cómo actualizar el FAQ según feedback de usuarios?"
  estado: "cerrado"
  validacion: "Validado por GPT-4, Gemini 2.5, Claude 4 – Sin mejoras posibles"
  bloque_cierre: >
    Este módulo ha sido auditado y validado por GPT-4, Gemini 2.5 y Claude 4.  
    No se permiten mejoras adicionales.

---

## 🚀 USO EN GPTs

**FORMATO:** Lista de errores frecuentes + tablas de validación  
**OBJETIVO:**  
➤ Este módulo sirve como guía de calidad para detectar fallos comunes al diseñar o publicar GPTs personalizados.  
➤ Valida que sean funcionales, seguros y relevantes.  
➤ Debe consultarse antes de aprobar un GPT para uso interno o publicación externa.  

📎 **Relacionado:** `06_Curso_de_ChatGPT.md`, `07_Avanzado.md`, `15_Registro_Incidencias.md`

---

## 🗂️ Changelog
- **v2.6 — 2025-08-08**  
  - Convertido en **thin redirect** a `07_Avanzado.md`; nota de **obligatoriedad** de pasar por 07.  
  - **Separación de catálogos**: Store vs. modelos externos de comparación.  
  - Conservado íntegramente el contenido histórico (precios/listas) como **anexo**.  
- **v2.5 — 2025-06-22**  
  - Versión previa con QA recomendado, errores frecuentes y catálogo único.


