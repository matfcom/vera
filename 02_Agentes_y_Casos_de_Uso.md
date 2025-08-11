# 02_Agentes_y_Casos_de_Uso.md  
**Versión:** v2.7  
**Fecha:** 2025-08-08  
**Responsable:** VERA  
**tags:** [agentes, casos-de-uso, diseño, gpt, flujos, qa, nivel:intermedio]

---

## ⚠️ AVISO CRÍTICO · LÍMITE DE SIMPLIFICACIÓN  
- Si sientes la tentación de complicar, añadir reglas, excepciones o rituales...  
  **DETENTE y lee este bloque.**
- NO HAY EXCEPCIONES.
- Si algo es complejo, confuso o crece sin aportar valor:  
  - Se PARTE, ARCHIVA o ELIMINA.  
- Nadie puede argumentar “caso especial”.  
**“No hay IA que sobreviva a un dueño que no respeta sus propias reglas.”**

---

## 🧠 Tipologías de agentes

| Tipo                    | Descripción                                               | Ejemplo práctico                   | Modelo recomendado |
|-------------------------|-----------------------------------------------------------|------------------------------------|-------------------|
| Conversacional          | Responde a consultas frecuentes o guía procesos simples   | Chat de soporte interno            | GPT-4o / Claude   |
| Extractivo              | Extrae datos estructurados de texto libre                 | Parser de facturas PDF             | GPT-4o / Gemini   |
| RAG (Retrieval-Augmented Generation) | Accede a bases vectoriales para responder con contexto | Bot de políticas internas          | GPT-4o + Vector DB |
| Orquestador             | Coordina múltiples herramientas o APIs externas           | Agente de automatización con Jira  | GPT-4o + API tools |
| Generativo              | Crea contenido nuevo a partir de instrucciones            | Redactor de propuestas comerciales | GPT-4o / Claude   |
| Analítico               | Procesa y analiza datos para insights                     | Dashboard automático de KPIs       | GPT-4o + Python   |

---

## 🔁 Casos de Uso en Alta Presión y Decisión Rápida

Todo agente que actúe en escenarios de crisis o alta volatilidad debe integrar:

- **TEMPUS 2.2** para escaneo de entorno en tiempo real.
- Activación condicional de **protocolo FULMEN**, **QUIESCENCIA** o **reserva anti-frágil** según score definido (ver glosario abajo).

> Ejemplo: un agente de ventas activa FULMEN PLUS si Score ≥37 y ventana ≤6h.

---

## ⚙️ Flujo de diseño de agentes

**1. Análisis y definición**
- Objetivo específico: ¿Qué tarea concreta resuelve?
- Audiencia: ¿Quién lo usará y con qué frecuencia?
- Criterios de éxito: KPIs medibles y tiempo de respuesta objetivo

**2. Arquitectura técnica**
- Modelo base: Consultar `01_Fundamentos_y_Herramientas.md`
- Fuentes de datos: Embeddings, APIs, bases vectoriales
- Herramientas: Actions, funciones, navegador web

**3. Desarrollo e implementación**
- Prompt engineering: Usar plantillas de `07_Avanzado.md`
- Integración RAG: Si requiere contexto especializado
- Configuración GPT: Actions y funciones personalizadas

**4. Validación y seguridad**
- QA estructurado: A/B testing, casos límite, regresión
- Seguridad: Sanitización, anti-prompt injection, filtrado PII
- Fallback: Lógica de error, logs, rollback

**5. Despliegue y monitoreo**
- Métricas: Latencia, precisión, satisfacción usuario
- Mantenimiento: Actualizaciones, optimización continua

---

## 🧪 Casos de uso por área funcional

### 📞 Soporte y Operaciones
| Agente | Objetivo | Métrica | Impacto |
|--------|----------|---------|---------|
| Troubleshooting IT | Resolver incidencias L1/L2 | ↓ 40% tiempo/ticket | Reducción carga operativa |
| Chatbot FAQ | Responder consultas comunes | ↑ 90% resolución automática | Liberación recursos humanos |
| Gestor de inventario | Optimizar stock y pedidos | ↓ 25% ruptura stock | Mejora eficiencia logística |

### 💰 Finanzas y Administración
| Agente | Objetivo | Métrica | Impacto |
|--------|----------|---------|---------|
| Extractor de gastos | Procesar facturas/recibos | ↑ 95% precisión | Agiliza cierres contables |
| Analista de presupuestos | Detectar desviaciones | ↓ 30% tiempo análisis | Alertas tempranas |
| Conciliador bancario | Automatizar conciliaciones | ↑ 99% exactitud | Reduce errores manuales |

### 🎯 Ventas y Marketing
| Agente | Objetivo | Métrica | Impacto |
|--------|----------|---------|---------|
| Generador de propuestas | Personalizar ofertas | ↑ 20% ratio Win | Mejora conversión |
| Cualificador de leads | Priorizar oportunidades | ↑ 35% eficiencia comercial | Optimiza tiempo vendedores |
| Asistente de contenido | Crear material marketing | ↓ 50% tiempo producción | Acelera campañas |

### 👥 Recursos Humanos
| Agente | Objetivo | Métrica | Impacto |
|--------|----------|---------|---------|
| Bot de onboarding | Acelerar incorporación | ↓ 30% días productividad | Mejora experiencia empleado |
| Evaluador de CVs | Preseleccionar candidatos | ↑ 60% precisión matching | Optimiza proceso selección |
| Asistente de políticas | Resolver dudas RRHH | ↓ 70% consultas repetitivas | Libera tiempo especialistas |

---

## 📊 Comparativa técnica detallada

| Criterio | Conversacional | Extractivo | RAG | Orquestador | Generativo | Analítico |
|----------|----------------|------------|-----|-------------|------------|-----------|
| **Latencia promedio** | 1-2s | 0.5-1s | 3-5s | 2-8s | 1-3s | 2-10s |
| **Complejidad desarrollo** | Baja | Media | Alta | Muy Alta | Baja | Media-Alta |
| **Dependencia datos externos** | Opcional | Requerida | Crítica | Crítica | Opcional | Requerida |
| **Coste por transacción** | €0.01-0.05 | €0.005-0.02 | €0.05-0.20 | €0.10-0.50 | €0.02-0.10 | €0.05-0.25 |
| **Escalabilidad** | Excelente | Excelente | Buena | Limitada | Excelente | Buena |
| **Mantenimiento** | Bajo | Bajo | Medio | Alto | Bajo | Medio |

---

## 🔒 Framework de QA y seguridad

**Validación técnica**
- Casos límite: Inputs vacíos, caracteres especiales, volúmenes extremos
- Regresión: Pruebas automatizadas pre-deploy
- Performance: Benchmarks de latencia y throughput

**Seguridad y compliance**
- Sanitización: Validar y limpiar entradas
- Prompt injection: Bloquear manipulación
- PII protection: Enmascarar datos sensibles
- Audit trail: Logging completo de interacciones

**Métricas de calidad**
- Precisión técnica: % respuestas correctas vs ground truth
- Utilidad percibida: Satisfacción usuario (1-5 escala)
- Tiempo de resolución: Mediana hasta solución
- Tasa de escalación: % casos que requieren intervención humana

---

## 🚀 Metodología de implementación

**Phase 1: Prototipado rápido (1-2 semanas)**
- MVP funcionalidad básica
- Validación concepto con usuarios piloto
- Ajustes iniciales

**Phase 2: Desarrollo completo (3-4 semanas)**
- Integración con sistemas existentes
- Implementación de seguridad y logging
- QA exhaustivo

**Phase 3: Despliegue gradual (2-3 semanas)**
- Rollout progresivo por usuarios
- Monitoreo intensivo y ajustes
- Documentación y formación

**Phase 4: Optimización continua**
- Análisis de métricas y feedback
- Iteraciones de mejora

---

## 📝 Plantillas de documentación

### Especificación de agente
```markdown
## [Nombre del Agente]
**Objetivo**: [Descripción específica]  
**Tipo**: [Conversacional/Extractivo/RAG/etc.]  
**Audiencia**: [Usuarios objetivo]  
**Modelo**: [GPT-4o/Claude/etc.]  
**Integraciones**: [APIs, bases datos, etc.]  
**Métricas éxito**: [KPIs específicos]  
**Casos de prueba**: [Escenarios críticos]
---
## ✅ Checklist pre-deploy
- Prompt optimizado y validado  
- Casos límite cubiertos  
- Seguridad implementada  
- Métricas configuradas  
- Documentación completa  
- Formación usuarios realizada  
- Plan de rollback preparado  

---

## 🔗 Enlaces y dependencias

### Documentos relacionados
- **01_Fundamentos_y_Herramientas.md** — Modelos y herramientas base  
- **07_Avanzado.md** — Plantillas de prompt avanzadas  
- **15_Registro_Incidencias.md** — Gestión de errores y mejoras  
- **00_Indice.md** — Índice general del proyecto  

### Herramientas recomendadas
- **GPT Builder** — Prototipado  
- **Langchain** — Orquestación  
- **Pinecone / Weaviate** — RAG  
- **Weights & Biases** — Experimentos  
---
# 🧠 ¿Qué es un agente inteligente?
Un agente inteligente es una entidad (física o virtual) que percibe su entorno mediante sensores, procesa esa información y actúa racionalmente para cumplir objetivos, optimizando una función de evaluación mediante sus actuadores o respuestas automáticas.

---

## 📌 Tipos de agentes IA relevantes en VERA

- **Agentes de uso de interfaz (GUI):** Interaccionan con sistemas mediante interfaces gráficas. Ejemplo: Agent S2 (abril 2025), usa *Mixture-of-Grounding* y planificación jerárquica para automatizar tareas en GUIs, superando métodos previos.
- **Agentes conversacionales multimodales:** Combinan **GPT-5** o **GPT-5 Thinking** con audio, visión y texto para sistemas de atención al usuario o entrenamiento corporativo.
- **Agentes autónomos especializados:** Por ejemplo, en e-commerce, finanzas o logística, combinando **GPT-5** para flujos complejos con **GPT-5 Thinking** para tareas técnicas.

---

## 📊 Casos empresa documentados
- **DLA Piper:** 36 h/sem por equipo ahorradas. Prompts compartidos. Estrategia de adopción por fases.
- **Clifford Chance:** Reducción de tiempos operativos drástica. Integración legal + administrativa.
- **Disparti Law Group:** Automatización del 50 % de tareas TI.
- **RBC, CarMax, Air India:** Uso intensivo de GPTs en producción.

---

## 🧩 Casos de uso en VERA (julio 2025)

| Caso de uso                         | Modelos implicados            | Descripción                                                                 |
|-------------------------------------|--------------------------------|-------------------------------------------------------------------------------|
| Automatización de GUI administrativas | Agent S2 + LLaMA 3 local       | Ejecución de procesos repetitivos en ERP/Web, con verificación humana reducida |
| Asistencia técnica multimodal       | GPT-5 + GPT-5 Thinking         | Captura de pantalla + análisis + conversación con usuario para diagnóstico   |
| Tutor corporativo y e-learning      | GPT-5 Thinking + GPT-5         | Creación de módulos de formación interactivos adaptados al usuario           |
| Agente de generación audiovisual    | GPT-5 + Grok 4                 | Storyboard automático + meta-descripciones + edición básica programada       |
| Vigilancia de procesos críticos     | GPT-5 Thinking + OSS R1 (local)| Monitorización y alerta automática en entornos sensibles o aislados          |

---

## 🔗 Relacionado
- **06_Curso_de_ChatGPT.md** — Instalación de Agent S2 en Docker local.  
- **Estructuración_de_Conocimiento.md** — Integrar agentes con Vector DB.  

---

## 📚 Glosario de términos clave
- **FULMEN, QUIESCENCIA, TEMPUS, Score de la matriz, Reserva anti-frágil:** Ver *Estructuración_de_Conocimiento.md*.  
- **RAG:** *Retrieval-Augmented Generation*. Combinación de IA con bases de datos vectoriales para respuestas contextualizadas.  
- **PII:** *Personal Identifiable Information* (datos personales sensibles).  
- **Rollback:** Volver a un estado anterior ante error crítico.  

---

## ✅ Checklist de cierre y revisión
- Todas las definiciones y cuadros tienen claridad y están actualizados.  
- Términos ambiguos cuentan con referencia o definición.  
- El módulo mantiene profundidad, estructura y riqueza original.  
- Validado frente a redundancias, frases densas y ambigüedad.  

---

## 🚦 Nota final
- Revisar y actualizar tras cada nueva integración de agente, caso de uso o aprendizaje relevante.  
- Actualizar **00_Indice.md** tras cada alta, baja o cambio sustancial.  

---

## 📎 ANEXO — KPI Mínimo Viable por caso de uso (NUEVO 2025-08-08)

Obligatorio para evaluar éxito y comparabilidad. Cada agente/caso debe registrar al menos estos campos:

| Campo    | Descripción |
|----------|-------------|
| **Baseline** | Valor inicial y fecha (AAAA-MM-DD). Debe provenir de la misma fuente que las mediciones posteriores. |
| **Ventana** | Horizonte de evaluación (30/60/90 días) o N eventos; definir si se usa mediana o media. |
| **Owner**   | Responsable del dato (persona/rol). |
| **Fuente**  | Sistema de registro (CRM, ERP, Helpdesk, Data Warehouse…). |
| **Fórmula** | Expresión exacta del KPI (ej.: tiempo_ticket = cierre - apertura; precisión = aciertos / total). |
| **Umbral**  | Criterio de éxito/alarma (ej.: mejora ≥10 % sostenida; latencia ≤2s P95; precisión ≥95 %). |

---

### ✳️ Plantilla rápida (copiar/pegar en cada caso)
```markdown
### KPI del agente [Nombre]
- Baseline: [valor] — [AAAA-MM-DD]
- Ventana: [30|60|90 días | N eventos]
- Owner: [persona/rol]
- Fuente: [sistema]
- Fórmula(s): 
  - [KPI_1 = ...]
  - [KPI_2 = ...]
- Umbrales de éxito:
  - [KPI_1 ≥ ... / ≤ ...]
  - [KPI_2 ≥ ... / ≤ ...]
- Notas: [supuestos, exclusiones]
---
Regla operativa: ningún despliegue pasa a “completo” sin KPI mínimo viable rellenado.
Si un KPI falla, abrir entrada en 15_Registro_Incidencias.md con Pasos y Acción y ajustar diseño/flujo.



