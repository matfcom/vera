# Claude-VERA-GPT401.md  
**Versión:** v1.6  
**Fecha:** 2025-08-08  
**Responsable:** VERA  
**tags:** [coordinación, multiagente, workflows, YAML, AI-trazabilidad, visualización, avanzado, referencias, microcaso]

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

## 📘 Objetivo

Definir, coordinar y auditar la colaboración entre múltiples agentes GPT en el sistema VERA, aplicando workflows operativos formales (YAML/Markdown), visualización estructurada, trazabilidad exhaustiva de IA externa y documentación de casos reales.

---

## 1. Introducción

Este módulo es el **núcleo de coordinación operativa avanzada** para sistemas multiagente Claude-VERA y GPT. Asegura la interoperabilidad, control y orquestación de tareas complejas, con capacidad de adaptación y registro crítico.

---

## 2. Principios de coordinación multiagente

- **Orquestación declarativa**: uso de workflows estructurados y plantillas YAML.  
- **Separación de roles**: cada agente define su alcance, límites y criterios de éxito.  
- **Validación cruzada**: toda respuesta relevante debe auditarse, cuando aplique, con IA externa y anotarse en historial.  
- **Resiliencia y fallback**: definir rutas alternativas ante fallo parcial o respuesta ambigua.  

### 2.1 Actualización 2025-08-08 — **Política “Fallback, no excepciones”** (obligatoria)
1) **Un único fallback por categoría de fallo** (ambigüedad, cobertura de conocimiento, latencia/tiempo).  
2) **Criterio de entrada**: condición observable que dispara el fallback (p. ej., “confianza < umbral”, “fuente no trazable”, “timeout > N s”).  
3) **Criterio de salida**: el fallback **permanece** solo si aporta **mejora ≥10%** sobre la métrica objetivo (calidad, tiempo, cobertura) en ventana definida; si no, **se elimina**.  
4) **Prohibido encadenar fallbacks** (fallback→fallback). Si ocurre, registrar incidencia y simplificar.  
5) **Registro mínimo**: cada ejecución de fallback queda en log (motivo, acción, resultado).  

---

## 3. Workflows operativos formales

### 3.0 Plantilla **YAML mínima obligatoria** (anti-ritual)
> Usar **solo** estos campos por defecto. Todo campo extra debe justificar su impacto directo en calidad/seguridad/trazabilidad.

```yaml
workflow_id: gpt401_{tarea}
título: "{objetivo conciso}"
roles:
  - agente: "{nombre}"
    rol: "{alcance y límites}"
criterios_exito:
  - "{criterio medible 1}"
  - "{criterio medible 2}"
fallback:
  categoria: "{ambigüedad|cobertura|latencia}"
  accion: "{qué hace y hasta dónde}"
  criterio_entrada: "{trigger observable}"
  criterio_salida: "mejora >=10% o se elimina"
log:
  - evento: inicio|fallback|cierre
    detalle: "{motivo/resultado/decisión}"
---
# 📋 Workflow Multiagente y QA — Claude-VERA-GPT401

## 🛑 Reglas estructurales
- Si el workflow no requiere más, no se añaden campos.
- QA automático: si faltan `criterios_exito`, `fallback` o `log`, el workflow no es válido.

## 3.1 Plantilla Workflow de Tarea (YAML) — extendida
```yaml
workflow_id: gpt401_{tarea}
título: "Coordinación multiagente para {objetivo}"
agentes_involucrados:
  - nombre: Claude-4
    rol: análisis
  - nombre: GPT-4.1
    rol: síntesis y verificación
  - nombre: Gemini-2.5
    rol: validación externa
tareas:
  - id: 1
    agente: Claude-4
    acción: "Análisis detallado del input"
    output_esperado: "Informe analítico"
  - id: 2
    agente: GPT-4.1
    acción: "Síntesis del informe y verificación de lagunas"
    output_esperado: "Resumen estructurado y checklist"
  - id: 3
    agente: Gemini-2.5
    acción: "Validación cruzada de coherencia y utilidad"
    output_esperado: "Aprobación o propuestas de mejora"
criterios_exito:
  - "Cero contradicciones relevantes entre agentes"
  - "Formato Markdown validado"
  - "Registro en historial.md"
fallback:
  - "Si cualquier IA falla, ejecutar fallback manual por VERA y marcar incidencia"
---
## 3.2 Ejemplo de Workflow en Markdown
| Paso | Agente     | Acción                                        | Output esperado         |
| ---- | ---------- | --------------------------------------------- | ----------------------- |
| 1    | Claude-4   | Analiza contexto y extrae riesgos             | Informe de riesgos      |
| 2    | GPT-4.1    | Sintetiza y propone acciones                  | Protocolo operativo     |
| 3    | Gemini-2.5 | Valida utilidad real y compara con benchmarks | Diagnóstico final       |
| 4    | VERA       | Registra resultado e incide en historial      | Entrada en historial.md |
---
## 4.1 Mapa mental de coordinación
graph TD
    A[VERA] --> B[Claude-4<br>Análisis]
    A --> C[GPT-4.1<br>Verificación/Síntesis]
    A --> D[Gemini-2.5<br>Validación externa]
    B --> E[Output Análisis]
    C --> F[Output Síntesis]
    D --> G[Validación]
    F --> H[Registro en historial.md]
    G --> H
---
## 4.2 Diagrama de proceso
flowchart LR
    Inicio --> Claude4[Análisis Claude-4]
    Claude4 --> GPT41[Verificación GPT-4.1]
    GPT41 --> Gemini[Validación Gemini 2.5]
    Gemini --> Registro[Registro en historial.md]
    Registro --> Fin
---
## 5.1 Protocolo de trazabilidad AI externa
- Cada uso de IA externa se anota con modelo, fecha, objetivo y resultado crítico.
- Mejora real → integrar en corpus y anotar en historial.md.
- Si supera a VERA → marcar FALLO ESTRUCTURAL y registrar evolución.
---
## Plantilla historial.md
## 🧠 TRAZABILIDAD AI EXTERNA
- Fecha: 2025-07-21
- Proceso: Auditoría Claude-VERA-GPT401.md
- Modelos: Claude-4, Gemini-2.5, GPT-4.1
- Diagnóstico: Claude-4 mejora la estructura de workflows; Gemini-2.5 recomienda mayor visualización. Mejora incorporada.
- Acción: Se integra bloque YAML y visualización en el módulo. Marcado como EVOLUCIÓN en historial.md.
- Resultado: SUPERADO, corpus actualizado, auditado por IA externa.
---
## 6. Ejemplo de workflow completo
workflow_id: gpt401_nueva_funcionalidad
título: "Integración de alerta automatizada ante conflicto de outputs"
agentes_involucrados:
  - nombre: Claude-4
    rol: detectar conflicto semántico
  - nombre: GPT-4.1
    rol: proponer solución automática
  - nombre: Gemini-2.5
    rol: validar aplicabilidad
tareas:
  - id: 1
    agente: Claude-4
    acción: "Detectar conflicto >30% en embedding de outputs"
    output_esperado: "Log de conflicto registrado"
  - id: 2
    agente: GPT-4.1
    acción: "Proponer solución, harmonizar vocabulario"
    output_esperado: "Nuevo output armonizado"
  - id: 3
    agente: Gemini-2.5
    acción: "Validar si la solución mejora la coherencia >10%"
    output_esperado: "Aprobación y cierre"
criterios_exito:
  - "Log de conflicto registrado"
  - "Solución aplicada y aprobada"
  - "Cierre documentado en historial.md"
fallback:
  - "Si algún paso falla, activar revisión manual y notificar a Miguel Ángel"
---
## 7. Microcaso real documentado
- Claude-4 detectó ambigüedades en tareas y fallback.
- GPT-4.1 reestructuró la secuencia, eliminando redundancias.
- Gemini-2.5 propuso visualización en diagramas.
- VERA documentó y actualizó plantilla YAML.
- Entrada en historial.md como EVOLUCIÓN.

## 8. Referencias internas
- **07_Avanzado.md** — QA de roles, patrones y validación avanzada.  
- **12_Insights_Claude4_Multiagente.md** — Lógica de evolución y coordinación multiagente.  
- **historial.md** — Trazabilidad completa, registro de validaciones y evolución.  

## 9. USO EN GPTs
Todos los proyectos multiagente, revisión cruzada o desarrollo modular usan **Claude-VERA-GPT401.md** como referencia y plantilla.  
Cualquier nueva función, integración, IA o herramienta se registra y valida según los protocolos de este módulo.  
Onboarding de nuevos usuarios mediante diagramas, flujos YAML y mapas mentales, para facilitar comprensión y adopción.  
Auditoría mensual y evolución registrada, alineada con el historial y la hoja de ruta VERA.  

📌 **Estado y validación**  
Validado por triple auditoría IA externa (Claude-4, Gemini-2.5, GPT-4.1).  
Sin mejoras pendientes a fecha **2025-07-21**.  

🔁 **Changelog 2025-08-08 (v1.6)**
- **Nuevo:** Política “Fallback, no excepciones” (un fallback por categoría, criterios de entrada/salida, prohibido encadenar, log mínimo, mejora ≥10%).  
- **Nuevo:** Plantilla YAML mínima obligatoria (anti-ritual) y QA automático de campos.  
- **Mantenimiento:** Resto del contenido preservado; se mantiene plantilla extendida como opción justificada.  
