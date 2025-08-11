> ## ⚠️ AVISO CRÍTICO · LÍMITE DE SIMPLIFICACIÓN  
> - Si sientes la tentación de complicar, añadir reglas, excepciones o rituales...  
> **DETENTE y lee este bloque.**
> - NO HAY EXCEPCIONES.
> - Si algo es complejo, confuso o crece sin aportar valor:  
>     - Se PARTE, ARCHIVA o ELIMINA.  
> - Nadie puede argumentar “caso especial”.  
> > **“No hay IA que sobreviva a un dueño que no respeta sus propias reglas.”**

# 09_Preguntas_Frecuentes.md  
**Versión:** v2.4  
**Fecha:** 2025-08-08  
**Responsable:** VERA  
**tags:** [faq, errores, soporte, preguntas, uso, nivel:básico, gpt-5, gpt-5-thinking]

---

## ❓ Introducción

Este módulo recopila preguntas frecuentes sobre el uso del sistema VERA, errores típicos, malas prácticas detectadas y sus respectivas soluciones.  
Está orientado a personas que se inician y a quienes integran módulos GPT personalizados o documentación estructurada.

---

## 📌 Preguntas frecuentes

### ¿Qué hago si un archivo `.md` no aparece en el índice?
1. Verifica que el archivo tenga prefijo `NN_` válido.  
2. Asegúrate de referenciarlo en `00_Indice.md`.  
3. **Ejecuta `verify_index.py`** (obligatorio tras cambios de índice) y registra el sello en `historial.md`.  

---

### ¿Por qué no se reconocen mis archivos TXT cargados?
- Deben convertirse a `.md` manualmente o vía script.  
- Si están mal codificados o no siguen estructura modular, serán ignorados.  
- Usa **UTF-8 sin BOM** y evita caracteres extraños en nombres.

---

### ¿Puedo usar emojis en los archivos?
- ✅ Sí, con moderación y si mejoran la escaneabilidad.  
- ⚠️ Nunca sustituyen texto técnico ni complican el parsing.  
- ❌ Evítalos en documentación crítica o regulada.

---

### ¿Dónde reporto un bug o error técnico?
- Registra los incidentes reproducibles en `15_Registro_Incidencias.md`.  
- Incluye: **descripción**, **pasos para replicar**, **entorno** y **capturas** si aplica.  
- Marca estado: `[ABIERTO]`, `[EN PROCESO]`, `[RESUELTO]`, `[CERRADO]`.

---

### ¿Cómo valido que un agente GPT está listo para publicar?
1. **Pasa el gate de `07_Avanzado.md`** (ciencia/salud/educación: estructura *Resumen → Evidencia → Conclusión*, cita trazable y disclaimer).  
2. Prueba **todos los flujos funcionales** esperados (3–5 casos reales).  
3. Verifica instrucciones precisas y seguras (sin jerga innecesaria).  
4. Realiza **QA cruzado** con otro GPT o persona.  
5. Registra fecha, autor y evaluación en `historial.md`.  
6. Si crea/afecta rutas del índice, **ejecuta `verify_index.py`** y añade el **sello `VERIFYINDEX:…`**.

---

### ¿Cuáles son los **modelos vigentes** en ChatGPT para VERA?
- **GPT-5 Thinking** → razonamiento profundo, planificación, verificación y CoT.  
- **GPT-5** → asistencia multimodal, redacción, síntesis y análisis.  
> Cualquier mención a GPT-4.x / o3-o4 queda como **histórica** o de **comparación externa**.

---

### ¿Qué modelo uso para **código intensivo**?
- Diseño/razonamiento de soluciones y revisión crítica → **GPT-5 Thinking**.  
- Iteraciones rápidas, refactors y explicación de errores → **GPT-5**.  
- Si el agente pasará a producción, **aplica el gate de `07_Avanzado.md`** antes de publicar.

---

### ¿Puedo usar **modelos offline**?
Sí, para **prototipos locales** (LLaMA 3, Mixtral, etc.).  
No se publican en la GPT Store; su papel es **comparativo** y de **entrenamiento InterIA** (ver `17_Entrenamiento_InterIA.md`).

---

### ¿Qué modelo uso para **vídeo**?
- **GPT-5 Thinking** planifica escenas, detecta riesgos y prepara **checklist QA** por clip.  
- **GPT-5** redacta guiones/storyboards y analiza fotogramas.  
- **Generación de vídeo**: delegada a herramientas externas (Runway, Pika, Luma, Sora…).  
- Ver guías y checklist en `04_Artifact_VideoIA_QA.md`.

---

### ¿Qué hago si el modelo “alucina”?
- ❗ No asumas que la respuesta es correcta.  
- 🛠 Delimita mejor el prompt y el **contexto en `.md`**.  
- 🔁 Reintenta con **GPT-5 Thinking** si hay ambigüedad fuerte.  
- 🧾 Si persiste, registra el caso en `15_Registro_Incidencias.md`.

---

### ¿Qué hago si detecto un **TEMPUS Score** en umbral crítico?
Ejecuta el protocolo correspondiente (p. ej., **FULMEN** / **FULMEN ULTRA**) y documenta:

```python
activar_fulmen_ultra(objetivo)
---
## 📌 Registro en historial.md
- **Patrón histórico:** [indicar]  
- **Score TEMPUS:** [valor]  
- **Umbral:** [valor]  
- **Resiliencia esperada:** [valor]  

> Los umbrales operativos se gobiernan desde **TEMPUS 2.2** (ver `01_Fundamentos_y_Herramientas.md`).

---

## ❓ Diferencia entre un GPT y un módulo VERA

| Aspecto         | GPT personalizado (ChatGPT)    | Módulo VERA (.md)                  |
|-----------------|--------------------------------|-------------------------------------|
| **Formato**     | Interfaz conversacional        | Documento Markdown modular          |
| **Propósito**   | Ejecutar tareas asistidas por IA| Documentar conocimiento validado    |
| **Uso**         | Interactivo y flexible         | Estructurado y auditable            |
| **Publicación** | GPT Store o enlace privado     | Parte del corpus del sistema        |

---

## 📎 Bloque histórico de integración *(preservado)*
**Archivo:** `11_Consejo_Expertos.md` — pegar al final del archivo, sección **Validación de acciones críticas**:

### ✅ Validación de FULMEN y Cierre Post-Ejecución
Toda ejecución con **Score ≥37** deberá:
- Ser validada por 2 expertos IA o Comité César.  
- Documentarse en `historial.md` con: patrón histórico usado, Score TEMPUS, nivel de redundancia y resultado.  

No se aceptan ejecuciones sin trazabilidad.

---

## 🗂️ Ficha técnica *(histórica, normalizada a stack vigente)*
```yaml
ficha_tecnica:
  objetivo: "Compilar y validar preguntas frecuentes para soporte y formación en VERA."
  alcance: "Usuarios finales, equipos de soporte y formación."
  dependencias:
    - "Estructuración_de_Conocimiento.md"
    - "01_Fundamentos_y_Herramientas.md"
    - "07_Avanzado.md"
    - "15_Registro_Incidencias.md"
  revisores:
    - "VERA"
    - "Miguel Ángel"
  fecha_validacion: "2025-08-08"
  ejemplos_queries:
    - "¿Cuáles son los modelos vigentes?"
    - "¿Cómo valido un agente antes de publicar?"
    - "¿Cuándo ejecutar verify_index.py?"
  estado: "abierto"
  validacion: "Validado por GPT-5 y GPT-5 Thinking"
  bloque_cierre: >
    Este módulo queda alineado con el stack vigente (GPT-5 / GPT-5 Thinking) y con el gate de 07_Avanzado.md.
    Las referencias a modelos previos se mantienen como registro histórico.
---
## 🚀 USO EN GPTs
**Formato:** Preguntas comunes + soluciones aplicables  

**Objetivo:**
- ➤ Primera línea de soporte funcional y de QA para el sistema VERA.  
- ➤ Actualizar con cada error relevante y repetido.  
- ➤ Útil para GPTs de soporte y plantillas de onboarding.  

---

## 📎 Relacionado
- `07_Avanzado.md`  
- `03_ChatGPT_GPTStore_QA.md` *(redirect a 07)*  
- `15_Registro_Incidencias.md`  
- `01_Fundamentos_y_Herramientas.md`  

---

## 🗒️ Changelog
- **v2.4 — 2025-08-08**
  - Normalización de modelos vigentes a **GPT-5 / GPT-5 Thinking**.  
  - Actualizado flujo de publicación para usar el gate de `07_Avanzado.md`.  
  - Añadidas FAQs sobre modelos vigentes y `verify_index.py` obligatorio tras cambios de índice.  
  - Conservado bloque histórico y armonizado con el stack actual.  
