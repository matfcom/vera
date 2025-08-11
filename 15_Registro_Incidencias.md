# 15_Registro_Incidencias.md  

> ## ⚠️ AVISO CRÍTICO · LÍMITE DE SIMPLIFICACIÓN  
> - Si sientes la tentación de complicar, añadir reglas, excepciones o rituales...  
> **DETENTE y lee este bloque.**
> - NO HAY EXCEPCIONES.
> - Si algo es complejo, confuso o crece sin aportar valor:  
>     - Se PARTE, ARCHIVA o ELIMINA.  
> - Nadie puede argumentar “caso especial”.  
> > **“No hay IA que sobreviva a un dueño que no respeta sus propias reglas.”**

**Versión:** v2.3  
**Fecha:** 2025-08-08  
**Responsable:** VERA  
**tags:** [registro, errores, incidencias, bugs, seguimiento, qa, gpt-5, gpt-5-thinking, nivel:avanzado]

---

## 📋 Introducción

Este archivo centraliza el registro de errores, bugs, incidencias funcionales o semánticas detectadas en el uso de módulos, agentes GPT o herramientas asociadas a VERA.  
Su objetivo es garantizar trazabilidad, resolución colaborativa y mejora continua.

> **Compatibilidad de modelos (2025-08-08):** El sistema opera con **GPT-5** y **GPT-5 Thinking** como modelos vigentes. Cualquier mención previa a modelos desfasados se considera **histórica**. Las validaciones “vigentes” de este módulo referencian **GPT-5 / GPT-5 Thinking**.

---

## 🧾 Formato de registro (campos obligatorios)

Cada entrada debe incluir:

- **Fecha**  
- **Origen o módulo afectado**  
- **Descripción clara del problema**  
- **Pasos para replicar**  
- **Estado** (`ABIERTO`, `EN PROCESO`, `RESUELTO`, `CERRADO`)  
- **Responsable**  
- **Acción tomada o planificada**

> **Detalle ampliado (cuando aplique):** debajo de cada fila, añadir bloque “**Pasos para replicar**” y “**Acción tomada**” con lista numerada.

---

## 🚨 Tabla de incidencias **activas**

> **Nota:** Se añaden columnas **Pasos** y **Acción** (pueden apuntar a bloques detallados más abajo).

| Fecha       | Módulo / Agente                 | Descripción breve                                                                                           | Estado     | Responsable | Pasos | Acción |
|------------:|----------------------------------|---------------------------------------------------------------------------------------------------------------|------------|-------------|:-----:|:-----:|
| 2025-06-13  | `06_Curso_de_ChatGPT.md`        | Prompt ejemplo genera doble respuesta                                                                         | ABIERTO    | Formación   | —     | —     |
| 2025-06-23  | AGENTE IA / UI ChatGPT           | Abre paneles o herramientas sin orden expresa                                                                 | ABIERTO    | QA-Sistema  | —     | —     |
| 2025-06-26  | AGENTE IA / Inicio               | Saludo no humano (“ya estoy operativo”) viola `instrucciones.md`                                             | ABIERTO    | QA-Sistema  | —     | —     |
| 2025-07-10  | AGENTE IA / `instrucciones.md`   | Pérdida de contenido original al reestructurar (recorte inadvertido)                                         | ABIERTO    | VERA        | —     | —     |
| 2025-07-25  | AGENTE IA / VERA                  | Reincidencia en errores base: improvisación, preguntas fuera de contexto, incumplimiento tono humano         | ABIERTO    | VERA        | —     | —     |

---

## ✅ Historial de resolución (cerradas / resueltas)

| Fecha       | Módulo / Agente                    | Descripción breve                                                                                     | Estado   | Responsable | Pasos | Acción |
|------------:|-------------------------------------|---------------------------------------------------------------------------------------------------------|----------|-------------|:-----:|:-----:|
| 2025-06-10  | `03_ChatGPT_GPTStore_QA.md`         | GPT ignoraba función cargada desde Actions                                                             | RESUELTO | QA-T1       | —     | —     |
| 2025-06-14  | `RAG_POC_GPT-V`                     | No respondía si contexto > 20K tokens                                                                  | RESUELTO | Infra GPT   | —     | —     |
| 2025-06-24  | AGENTE IA / Sistema Cicerón         | Afirmó “integrar” bloque en `historial.md` sin capacidad real                                          | RESUELTO | CICERÓN     | —     | —     |
| 2025-06-25  | AGENTE IA / Sistema VERA            | Activación incorrecta de experto Cicerón sin confirmar contexto                                        | RESUELTO | QA-Sistema  | —     | —     |
| 2025-07-11  | AGENTE IA / `historial.md`          | Entrada sin encabezado obligatorio                                                                      | RESUELTO | VERA        | —     | —     |
| 2025-07-12  | AGENTE IA / Protocolo Modo Café     | Afirmó registro automático en `historial.md` (imposible sin intervención)                              | RESUELTO | QA-Sistema  | —     | —     |
| 2025-07-16  | `01_Núcleo_César.md`                | Validación final y cierre del núcleo estratégico (v3.6)                                                 | RESUELTO | VERA        | —     | —     |
| 2025-07-14  | `01_Fundamentos_y_Herramientas.md`  | Tabla de modelos desactualizada                                                                         | RESUELTO | VERA        | —     | —     |
| 2025-07-14  | `10_Glosario.md`                    | Definiciones obsoletas                                                                                  | RESUELTO | VERA        | —     | —     |
| 2025-07-14  | `instrucciones.md`                  | Selección de modelo incompleta                                                                          | RESUELTO | VERA        | —     | —     |
| 2025-07-14  | `03_ChatGPT_GPTStore_QA.md`         | Modelos de GPT Store obsoletos                                                                          | RESUELTO | VERA        | —     | —     |
| 2025-07-14  | `04_Artifact_VideoIA_QA.md`         | Faltaban modelos reales de vídeo                                                                        | RESUELTO | VERA        | —     | —     |
| 2025-07-14  | `05_Voiceflow_Agentes_QA.md`        | Backends incompletos                                                                                    | RESUELTO | VERA        | —     | —     |
| 2025-07-14  | `06_Curso_de_ChatGPT.md`            | Requisitos técnicos y versiones obsoletos                                                               | RESUELTO | VERA        | —     | —     |
| 2025-07-14  | `07_Avanzado.md`                    | Añadidas capacidades: vídeo, audio continuo, visualización                                              | RESUELTO | VERA        | —     | —     |
| 2025-07-14  | `09_Preguntas_Frecuentes.md`        | Respuestas técnicas sin referencia a modelos actuales                                                   | RESUELTO | VERA        | —     | —     |
| 2025-07-14  | `Claude-VERA-GPT*`                  | Módulos Claude referenciaban versiones 3.5 o inferiores → actualización histórica a Claude 4            | RESUELTO | VERA        | —     | —     |
| 2025-07-14  | `12_Insights_Claude4_Multiagente.md`| “Estado actual” obsoleto                                                                                | RESUELTO | VERA        | —     | —     |
| 2025-07-14  | `00_Indice.md`                      | Índice incompleto                                                                                        | RESUELTO | VERA        | —     | —     |
| 2025-07-14  | `11_Consejo_Expertos.md`            | Faltaba sección con expertos 2025                                                                       | RESUELTO | VERA        | —     | —     |
| 2025-07-14  | `Estructuración_de_Conocimiento.md`  | Herramientas y vector stores no reflejaban el stack real                                                | RESUELTO | VERA        | —     | —     |
| 2025-07-14  | `15_Registro_Incidencias.md`        | Entrada final de cierre de auditoría agregada                                                            | RESUELTO | VERA        | —     | —     |
| 2025-07-17  | `02_Agentes_y_Casos_de_Uso.md`      | Actualizado con definición de agente, Agent S2 y casos de uso                                            | RESUELTO | VERA        | —     | —     |
| 2025-07-17  | VERA / Proyecto César                | No detectó en tiempo real cierre de `02_Psicología_Operativa.md`                                         | RESUELTO | VERA        | —     | —     |
| 2025-07-18  | `01_Fundamentos_y_Herramientas.md`  | Cierre formal completado (triple IA)                                                                     | RESUELTO | VERA        | —     | —     |
| 2025-07-22  | `05_Voiceflow_Agentes_QA`           | Eliminado por obsolescencia y simplificación                                                             | CERRADO  | VERA        | —     | —     |
| 2025-07-xx  | Auditoría Modo Café (nota global)    | Recomendación: migración a Manifest-as-Code (YAML versionado, contratos formales)                        | ABIERTO→Evaluación | VERA | — | — |

> Las filas con **—** en “Pasos/Acción” deben completarse al procesar la incidencia (ver plantillas abajo).

---

## 📄 Plantilla de detalle por fila (añadir bajo la tabla cuando aplique)

```markdown
### [Fecha] · [Módulo/Agente] — Detalle
**Pasos para replicar**
1. …
2. …
3. …

**Acción tomada**
- …
- …

**Seguimiento**
- Próximo hito, responsable, fecha.

**Notas**
- Riesgos, dependencias, referencias.
---
## 📜 Registro de Afinamientos — 12/07/2025

### 🔹 03_ChatGPT_GPTStore_QA.md — Afinamiento QA
- Mejora aplicada con GPT externo (histórico).  
- Actualizada la sección de **Validación QA** con criterios técnicos y operativos más específicos.  
- Reemplazada la tabla de errores con ejemplos reales y soluciones precisas.  
- Ampliada la comparativa de tipos de GPT con usos recomendados y advertencias prácticas.  
- **Estado:** ✅ Aprobado para integración manual.  

---

### 🔹 07_Avanzado.md — Módulo avanzado de VERA
- Sesión de ajuste del bloque de instrucciones sistémicas y patrones avanzados.  
- Integradas prácticas: **delimitadores**, **jerarquías** y **antipatrones**.  
- **Archivo actualizado:** `07_Avanzado_actualizado.md`  
- **Estado:** ✅ Finalizado y validado.  

---

### 🔹 Estructuración_de_Conocimiento.md — Mejora técnica
- Mejora de escalabilidad e integración técnica.  
- Añadidas: subcarpetas jerárquicas, CI/CD, trazabilidad automatizada, YAML técnico, reglas de subdivisión documental.  
- **Estado:** ✅ Aprobado para integración manual.  

---

### 🔹 01_Fundamentos_y_Herramientas.md — Afinamiento
- Añadido bloque técnico con automatización, validación CI/CD, ficha YAML y checklist de edición.  
- Encabezado extendido *machine-readable*.  
- **Estado:** ✅ Aplicado manualmente y trazado.  
---
# 🚨 INCIDENTE CRÍTICO – CASO LEX | 30 junio 2025

**Responsable:** VERA (GPT personalizado)  
**Solicitante:** Miguel Ángel  

---

## 📄 Descripción
Incapacidad total de **LEX (GPT)** para acceder a contenido legal estructurado desde URL externa servida con archivos `.md` o `.txt`, pese a estar públicamente accesible y correctamente enlazado.

---

## 🖥️ Plataformas probadas
- **Replit** — requiere pago  
- **Vercel** — sirve con cabeceras bloqueadas  
- **Netlify Drop** — visible en navegador, no accesible por GPT  
- **GitHub Pages** — no sirve el contenido como texto plano legible  

---

## 🛑 Causa
Limitaciones internas de GPT en ChatGPT:
- No puede hacer peticiones web que simulen navegación humana.
- No sigue enlaces.
- No accede a archivos con ciertos tipos MIME o cabeceras HTTP.

---

## ⚠️ Error añadido
VERA no informó desde el principio de esta limitación crítica, iniciando un proceso inviable desde el primer paso.

---

## 📉 Consecuencia
- Registro obligatorio como incidente grave.  
- Marcado como advertencia permanente para cualquier proyecto con lectura externa vía GPT.  

---

## 📌 Instrucciones adicionales
- Cada cambio realizado en respuesta a una incidencia debe reflejarse también en **historial.md**.  
- Cualquier error reproducido debe anotarse aunque esté en revisión técnica.  
- No borrar entradas antiguas: moverlas a *Historial de resolución* una vez cerradas.  
- Revisar al menos quincenalmente en reunión de calidad interna.  
- Si la corrección altera índice o rutas, ejecutar `verify_index.py` y registrar en **historial.md** el sello  
  `VERIFYINDEX:AAAAMMDD-HHMM` con hash del índice.  

---

## 🚀 Uso en GPTs
**Formato:** Tabla de incidencias + historial trazado  
**Objetivo:**
- ➤ Seguimiento estructurado de errores en sistemas GPT y documentación relacionada.  
- ➤ Presente en todo proyecto con múltiples actores o integración modular.  
- ➤ Complementa `historial.md`, `03_ChatGPT_GPTStore_QA.md` y `07_Avanzado.md`.  

**📎 Relacionado:** `historial.md`, `03_ChatGPT_GPTStore_QA.md`, `07_Avanzado.md`  

---

## 🧾 Campos nuevos para Incidencias Estratégicas (v6.2+)
- **TEMPUS Score** al momento de la acción.  
- **Patrón histórico aplicado** (ej. Alesia, Zela, Farsalia).  
- **Resultado estimado vs. real**.  
- **Nivel de antifragilidad** (ratio beneficio/caos).  

---

## 📂 ficha_tecnica
```yaml
objetivo: "Compilar y validar preguntas frecuentes para soporte y formación en VERA."
alcance: "Usuarios finales, equipos de soporte y formación."
dependencias:
  - "Estructuración_de_Conocimiento.md"
  - "01_Fundamentos_y_Herramientas.md"
revisores:
  - "VERA"
  - "Miguel Ángel"
fecha_validacion: "2025-07-25"
ejemplos_queries:
  - "¿Cuáles son las preguntas frecuentes más comunes?"
  - "¿Cómo actualizar el FAQ según feedback de usuarios?"
estado: "cerrado"
validacion: "Validado por GPT-5 y GPT-5 Thinking – Sin mejoras posibles"
bloque_cierre: >
  Este módulo ha sido auditado y validado con el stack vigente (GPT-5 / GPT-5 Thinking).
  No se permiten mejoras adicionales en esta sección salvo cambio de modelo o proceso.


