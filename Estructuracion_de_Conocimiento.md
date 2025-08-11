## ⚠️ AVISO CRÍTICO · LÍMITE DE SIMPLIFICACIÓN  
- Si sientes la tentación de complicar, añadir reglas, excepciones o rituales...  
**DETENTE y lee este bloque.**  
- NO HAY EXCEPCIONES.  
- Si algo es complejo, confuso o crece sin aportar valor:  
    - Se PARTE, ARCHIVA o ELIMINA.  
- Nadie puede argumentar “caso especial”.  
> **“No hay IA que sobreviva a un dueño que no respeta sus propias reglas.”**

# Estructuración_de_Conocimiento.md  
**Versión:** v3.1  
**Fecha:** 2025-08-08  
**Responsable:** VERA  
**tags:** [estructura, modularidad, multiagente, conocimiento, corpus, nivel:sistema, gpt-5, gpt-5-thinking]

---

## 🧱 Objetivo

Definir el estándar estructural, semántico y técnico para todos los archivos del sistema VERA bajo la arquitectura multiagente, memoria jerárquica y lógica de clones.  
Es la norma base para producir, auditar y mantener módulos `.md` compatibles con clones expertos, workflows multiagente y flujos RAG avanzados.

---

## 📐 Principios estructurales multiagente

| Principio         | Descripción                                                                      |
|-------------------|----------------------------------------------------------------------------------|
| Modularidad       | Cada archivo trata un único tema; prefijo `NN_`; facilita memoria y consenso     |
| Metadatos         | Encabezado con versión, fecha, responsable y tags (tema y nivel obligatorios)    |
| Multiagente       | Todo módulo indica si requiere validación cruzada o acción coordinada            |
| Memoria           | Módulos con logs internos, aprendizajes y trazabilidad entre sesiones            |
| Validación        | QA estructurado, pruebas reales, registro en `historial.md`                      |
| Trazabilidad      | Errores/incidencias documentados en `15_Registro_Incidencias.md`                 |
| Versionado        | Cambios mayores reflejados en `historial.md`                                     |

---

## 🧾 Formato de encabezado obligatorio

Cada archivo `.md` empieza con:

```markdown
# NN_Nombre_del_Archivo.md  
**Versión:** vX.X  
**Fecha:** AAAA-MM-DD  
**Responsable:** [persona]  
**tags:** [tema, categoría, nivel]
---
# 🧩 Directrices de Estructuración y Validación en VERA

---

## 🏷️ Tags
- **Formato obligatorio:** tema + nivel (`básico`, `intermedio`, `avanzado`, `sistema`).  
- **Compatibilidad:** todos los módulos deben ser compatibles con workflows multiagente y contener referencias a clones.

---

## 📚 Estructura modular y referencias cruzadas
- Secciones claras y diferenciadas.  
- Uso de ejemplos, tablas, listas y bloques de código estructurados.  
- Enlaces a módulos relacionados y clones expertos.  

---

## 🧩 Auditoría previa y validación cruzada
**Antes de validar el contenido de un proyecto:**
1. Auditoría de módulos (máx. 20 por proyecto GPT multiagente).  
2. Asignación de responsables y clones por módulo.  
3. Detección de redundancias, solapamientos y posibilidades de fusión.  

---

## ✅ Validación de indexado y memoria
- Todo archivo nuevo se agrega manualmente a `00_Indice.md` y se valida con `verify_index.py` (opcional).  
- El script comprueba:
  - Prefijos
  - Enlaces activos
  - Duplicados
  - Consistencia del corpus  

---

## 🔄 Procedimientos de autonomía y memoria
- Cada integración, aprendizaje o mejora estructural queda registrada en el módulo y en el historial.  
- Bloques obsoletos → archivar, fusionar o eliminar con justificación clara.  
- Clones expertos pueden proponer integraciones, pero solo el orquestador **VERA** valida el corpus definitivo.  

---

## 📦 Buenas prácticas y reglas anti-ruido
- No duplicar contenido en módulos distintos: **referenciar siempre**.  
- Evitar teoría irrelevante: solo técnicas y ejemplos operativos.  
- Eliminar módulos obsoletos tras validación cruzada.  
- No usar emojis salvo onboarding visual.  

---

## 🧠 Uso en VERA multiagente
Cada módulo debe:
- Participar en validación cruzada entre clones.  
- Soportar la memoria jerárquica (aprendizaje y retroalimentación).  
- Integrarse en workflows multiagente (tareas, roles, consenso, fallback).  

---

## 📋 Nomenclatura oficial de archivos
| Prefijo | Categoría             | Ejemplo                               |
|---------|----------------------|---------------------------------------|
| 01–09   | Módulos temáticos    | `01_Fundamentos_y_Herramientas.md`    |
| 10      | Glosario             | `10_Glosario.md`                      |
| 11–12   | Expertos e insights  | `11_Consejo_Expertos.md`              |
| 14      | Evolución            | `14_Evolución_Structural.md`          |
| 15      | Registro de errores  | `15_Registro_Incidencias.md`          |
---
# 🧠 Referencia cruzada y soporte multiagente

Todo módulo con lógica de consenso, memoria compartida o validación cruzada debe indicarlo explícitamente.  
Integración total con workflows **YAML** y **Markdown** (ver `Claude-VERA-GPT401.md`).

---

## 🔄 Actualizaciones 2025-08-08 *(sin eliminar contenido previo)*
Estas reglas complementan lo anterior y corrigen ambigüedades detectadas.  
El contenido histórico se mantiene para trazabilidad.

---

### 1) ✅ Banner whitelisteado antes del encabezado
- Se permite **un banner de alerta** antes del encabezado solo si es exactamente:  
  `"⚠️ AVISO CRÍTICO · LÍMITE DE SIMPLIFICACIÓN"` (o su versión sin emoji).  
- Si existe banner, el encabezado estándar debe aparecer dentro de las **primeras 15 líneas** del archivo.  
- Los linters deben aceptar este caso como válido.  

---

### 2) 🧪 Linter de metadatos y versiones (**obligatorio**)
- **Posición:** por defecto, el encabezado debe estar en la **primera línea**; si hay banner whitelisteado, rige la excepción anterior.  
- **Formato estricto:** `Versión vX.Y`, `Fecha AAAA-MM-DD`, `Responsable`, `tags` con tema y nivel (`nivel:básico|intermedio|avanzado|sistema`).  
- **Consistencia con historial:** la versión del archivo debe coincidir con la última registrada en `historial.md` para ese módulo.  
- Si hay mismatch → marcar **❌ Inconsistencia de metadatos** y **bloquear integración** hasta corregir.  
- **Modelos vigentes:** cuando aplique, los tags deben reflejar compatibilidad con `gpt-5` y/o `gpt-5-thinking`.  

---

### 3) 🧭 Verificación de indexado y memoria — **ahora OBLIGATORIA**
- `verify_index.py` pasa de opcional a **obligatorio** tras cada alta, baja o cambio sustancial del corpus.  
- Registrar en `historial.md` el sello:  
  `VERIFYINDEX:AAAAMMDD-HHMM` + *hash del índice*.  
- Si afecta a rutas del índice → no se publica hasta contar con sello activo.  
- Nota: Se conserva el texto histórico donde figuraba “(opcional)” por trazabilidad, pero rige esta actualización.  

---

### 4) 🧩 Coherencia multiagente — plantillas mínimas y fallback
- Todo workflow documentado debe usar:
  - **Plantilla YAML mínima**.  
  - Política **“Fallback, no excepciones”**:  
    - Un fallback por categoría de fallo, con criterio de entrada y de salida (se elimina si no aporta ≥10% de mejora).  
    - **Prohibido encadenar fallbacks** (`fallback → fallback`).  
    - Log mínimo por ejecución de fallback (motivo, acción, resultado).  
- La referencia formal de coordinación está en `Claude-VERA-GPT401.md`.  

---

### 5) 🧠 Modelos vigentes
- En todo el corpus, las referencias operativas a modelos de ChatGPT deben usar **GPT-5** y **GPT-5 Thinking**.  
- Cualquier mención a modelos previos se considera **histórica** o de **comparación externa** (debe indicarse explícitamente).  

---

### 6) 🗃️ Pruebas de no-duplicidad antes de integrar
**Antes de proponer una integración en cualquier módulo:**
1. Búsqueda literal en el módulo destino y módulos relacionados.  
2. Comparación semántica (umbral sugerido ≥ 0.85) para detectar solapes.  
3. Ejecutar `verify_index.py` si la integración afecta referencias.  
4. Adjuntar en el bloque evidencia breve: términos buscados, módulos revisados y resultado.  
---
## 🧩 Ejemplo de bloque de integración (con evidencias mínimas)

### 📌 Propuesta de integración — [Tema]
- **Contenido:** …  
- **Módulo destino:** `NN_Archivo.md`  
- **Ubicación sugerida:** Sección X, punto Y  
- **Tipo:** `[NUEVO]` / `[FUSIÓN]` / `[SUSTITUCIÓN]`  
- **Razón breve:** …  
- **Evidencias de no-duplicidad:**
  - **Búsqueda literal:** “{término}” en {módulos} → sin coincidencias relevantes  
  - **Similitud semántica (≥0.85):** {módulo candidato} → 0.62 (no solape)  

---

### 🔗 Relación con otros módulos
- **instrucciones.md** — Ley máxima: estilo, tono, trazabilidad silenciosa e índice verificado.  
- **Claude-VERA-GPT401.md** — Coordinación multiagente, YAML mínimo y política de fallback.  
- **14_Evolución_Structural.md** — Integración de aprendizajes y verificación cruzada ejecutable.  
- **15_Registro_Incidencias.md** — Registro de errores/incidencias y pasos/acción.  

---

### 🗂️ Changelog
- **v3.1 — 2025-08-08**
  - Nuevo: Banner whitelisteado antes del encabezado (dentro de 15 líneas).  
  - Nuevo: Linter de metadatos/versión con cruce contra historial.md.  
  - Cambio: `verify_index.py` pasa a **OBLIGATORIO** + sello `VERIFYINDEX:…`.  
  - Alineación: Plantilla YAML mínima y política “Fallback, no excepciones”.  
  - Modelos: Normalización a **GPT-5 / GPT-5 Thinking** en referencias operativas.  

- **v3.0 — 2025-07-23**
  - Versión previa (estándar estructural base, validación y nomenclatura).  

