# 04_Artifact_VideoIA_QA.md  
**Versión:** v2.5  
**Fecha:** 2025-08-08  
**Responsable:** VERA  
**tags:** [qa, artifact, video, herramientas, testing, nivel:avanzado, gpt-5, gpt-5-thinking]

---

## ⚠️ AVISO CRÍTICO · LÍMITE DE SIMPLIFICACIÓN
- Si sientes la tentación de complicar, añadir reglas, excepciones o rituales… **DETENTE y lee este bloque.**
- **NO HAY EXCEPCIONES.**
- Si algo es complejo, confuso o crece sin aportar valor: se **PARTE**, **ARCHIVA** o **ELIMINA**.
- Nadie puede argumentar “caso especial”.  
> “No hay IA que sobreviva a un dueño que no respeta sus propias reglas.”

---

## 🎬 Introducción

Este módulo documenta problemas reales, validaciones y aprendizajes tras probar herramientas de **generación de vídeo con IA** en entorno Artifact.  
Incluye errores típicos, **checklist QA** y **buenas prácticas de prompt** para reducir fallos de movimiento, duración, audio y coherencia visual.

---

## 🛠 Herramientas evaluadas

| Herramienta     | Tipo                | Fuente de prueba          | Versión probada       |
|-----------------|---------------------|---------------------------|------------------------|
| **Pika Labs**   | Video generativo    | prompt + imagen           | Mayo 2025 (web app)    |
| **Runway ML**   | Texto→video         | prompt puro               | Gen-2 (jun 2025)       |
| **Sora (OpenAI)** | Multimodal avanzada | prompt + contexto visual | Demo privada (jun 2025)|
| **Luma AI**     | 3D→video            | scan / malla 3D           | Mayo 2025 (web app)    |

> Nota: estas son **herramientas externas de vídeo**. Para planificación y QA dentro de ChatGPT, se usan **GPT-5** y **GPT-5 Thinking** (ver sección de modelos).

---

## ✅ Validación QA — Checklist transversal

- Renderiza correctamente **frames clave**.  
- Respeta **duración solicitada**.  
- Reproduce **movimiento/cámara** según prompt.  
- **Audio** sincronizado (si aplica).  
- **No alucina** contenido fuera del contexto.  
- Cumple **restricciones éticas/legales**.  
- **Export** usable (MP4/WebM o vía API).  

---

## 🚫 Incidencias detectadas (patrones)

| Herramienta  | Tipo de fallo                    | Ejemplo                                  | Acción recomendada                      |
|--------------|----------------------------------|-------------------------------------------|------------------------------------------|
| Pika Labs    | Pérdida de nitidez               | Blur en paneos laterales                   | Cámara estática o **tomas ≤3–5 s**       |
| Runway       | “Alucina” contexto inapropiado   | Niño con tres brazos                       | Afinar prompt + **imagen de referencia** |
| Sora         | Movimientos no naturales         | Temblor en cámara lenta                    | **Acotar duración** a ≤4 s               |
| Luma         | Artefactos en fondo 3D           | Manchas en objetos escaneados              | Repetir escaneo con **mejor iluminación**|

---

## 🧠 Buenas prácticas de prompts (vídeo)

- Redacta como **dirección cinematográfica** (“plano medio… travelling suave…”).  
- Limita **duración a 3–5 s** por clip.  
- Indica **plano y dirección de cámara** si es relevante.  
- Evita adjetivos vagos; usa **lenguaje técnico visual**.  
- Siempre que sea posible, añade **imagen de referencia**.

---

## 📋 Recomendaciones de uso profesional

- Verifica **derechos de uso** (rostros, marcas, locaciones).  
- Usa los vídeos como **borradores**; añade **QA final** antes de publicación.  
- **Versiona** iteraciones (`prompt_v1.md`, `prompt_v2_refinada.md`).  
- Si hay errores repetidos, registra en **`15_Registro_Incidencias.md`**.  
- Nombres de archivo con convención: `AAA_Tema_Vx_Fecha`.

---

## 📂 Casos reales

| Caso                    | Error detectado                   | Corrección aplicada                    |
|-------------------------|------------------------------------|----------------------------------------|
| Intro VERA              | Título pixelado en primer frame    | Fondo blanco + render HD               |
| Demo corporativa        | Audio desincronizado               | Pistas separadas y edición externa     |
| Video educativo IA      | Repetición de frames al final      | Recorte a **3.5 s**                    |

---

## 🧩 Modelos vigentes en plataforma (ChatGPT)

> **Sustitución aplicada:** Todos los modelos desfasados (GPT-4o, 4.1, 4.5, etc.) quedan reemplazados por el **stack vigente**.

- **GPT-5 Thinking** → **razonamiento/planificación** de escenas, desglose de tomas, detección de riesgos y preparación de **checklist QA** por clip.  
- **GPT-5** → **asistencia multimodal** (guiones, storyboards en texto, análisis de fotogramas/imágenes) y coordinación con herramientas externas de vídeo.

> **Importante:** ni GPT-5 ni GPT-5 Thinking **generan vídeo por sí mismos**. La **generación** se delega en herramientas externas (Pika, Runway, Sora, Luma, etc.). GPT-5/Thinking se usan para **planificar, auditar y documentar**.

---

## 🔗 Relación prompts ↔ checklist QA (alineación práctica)

1. **Prompt** define **plano, duración, movimiento, foco narrativo**.  
2. **QA** valida **frames clave, duración, movimiento, audio** y **alucinaciones**.  
3. Si QA falla, **refina prompt** (añade referencia visual, acorta duración, fija cámara) y reintenta.  
4. Documenta cada ciclo en `15_Registro_Incidencias.md` cuando haya repetición de fallos.

---

## 🧾 Plantilla de respuesta avanzada (para análisis/QA)

```markdown
### 🧠 ¿[Pregunta o clip]?

**Resumen**  
[Idea principal clara.]

---

**Evidencia / Razonamiento**  
[Hallazgos por checklist: frames, duración, movimiento, audio, ética.]

---

**Conclusión / Próximo paso**  
[Acción concreta: ajustar prompt X, cambiar herramienta, cortar a 3–5 s, etc.]

> [Cierre breve.]
---
## 🗂️ Ficha técnica
```yaml
ficha_tecnica:
  objetivo: "QA y guías de uso para generación de vídeo IA desde Artifact."
  alcance: "Usuarios internos y equipos creativos/técnicos."
  dependencias:
    - "Estructuración_de_Conocimiento.md"
    - "07_Avanzado.md"
    - "15_Registro_Incidencias.md"
  revisores:
    - "VERA"
    - "Miguel Ángel"
  fecha_validacion: "2025-08-08"
  ejemplos_queries:
    - "¿Cómo evitar alucinaciones en Runway?"
    - "Dame un prompt cinematográfico de 4 s con travelling suave."
  estado: "abierto"
  validacion: "Validado por GPT-5 y GPT-5 Thinking."
  bloque_cierre: >
    Este módulo ha sido actualizado al stack vigente (GPT-5 / GPT-5 Thinking).
    La generación de vídeo se delega en herramientas externas.
---
## 📄 Formato
**Tablas + checklist QA + casos reales**

---

## 🎯 Objetivo
- ➤ Documentar errores críticos y guías QA para proyectos técnicos/creativos/educativos con generación de vídeo IA.  
- ➤ Servir de referencia al preparar prompts, validar resultados y cerrar incidencias.  

---

## 🔗 Relacionado
- **15_Registro_Incidencias.md**  
- **07_Avanzado.md**  

---

## 🗒️ Changelog
- **v2.5 — 2025-08-08**
  - Encabezado movido al inicio (alineado con estándar).  
  - Sustitución de modelos desfasados → GPT-5 / GPT-5 Thinking.  
  - Alineación explícita prompt ↔ checklist QA.  
  - Ficha técnica actualizada (validación y estado).  

- **v2.4 — 2025-06-22**
  - Versión previa (herramientas evaluadas, checklist e incidencias).  
