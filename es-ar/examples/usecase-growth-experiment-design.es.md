# 🧪 Caso de Uso: Diseño de un Experimento de Crecimiento

**Área**: Growth  
**Combinación de técnicas**: 🧠 Chain-of-Thought + ⚖️ Prompting Contrastivo + ⏳ Prompting Sensible al Tiempo

---

## 🧩 Escenario

El equipo quiere validar una hipótesis: reducir pasos en el checkout podría mejorar la conversión.  
Pero hay dudas sobre cómo estructurar un experimento que sea de bajo riesgo y alto aprendizaje.

---

## 🎯 Objetivo del Prompt

Diseñar un experimento de crecimiento que:
- Tenga un razonamiento lógico paso a paso
- Proponga 2 o más formatos de experimento
- Compare los caminos posibles y recomiende uno
- Considere tiempos, impacto y riesgos

---

## 🧠 Prompt

```
Sos PM de crecimiento.

Hipótesis:
Reducir la cantidad de pasos en el checkout mejora la conversión.

Paso 1. Argumentá paso a paso por qué esta hipótesis tiene sentido  
Paso 2. Proponé 2 formatos de experimento (A/B, holdout, etc.)  
Paso 3. Compará ventajas y desventajas de cada uno  
Paso 4. Elegí el mejor y justificá  
Paso 5. Estimá tiempos e impacto esperado
```

> 🧪 Listo para usar en ChatGPT, Claude, Gemini o cualquier LLM que soporte prompts estructurados.

---

## ✅ Por qué funciona

- El uso de **Chain-of-Thought** estructura el razonamiento de la hipótesis  
- El **Prompting Contrastivo** permite evaluar con criterio  
- El enfoque **temporal** hace el experimento más aplicable y realista