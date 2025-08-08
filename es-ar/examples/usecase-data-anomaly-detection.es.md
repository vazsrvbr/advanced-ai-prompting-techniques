# 📉 Caso de Uso: Investigación de Anomalías en Métricas

**Área**: Datos  
**Combinación de técnicas**: 🧠 Chain-of-Thought + 🎭 Role Prompting + 📉 Cuantificación de Incertidumbre

---

## 🧩 Escenario

Se disparó una alerta por un pico de abandonos durante el paso de pago.  
El equipo necesita explorar causas posibles y generar hipótesis rápidamente para guiar la investigación.

---

## 🎯 Objetivo del Prompt

Generar un reporte inicial que:
- Proponga causas plausibles para la anomalía
- Adopte la mentalidad de un analista de datos
- Asigne un nivel de confianza a cada hipótesis

---

## 🧠 Prompt

```
Sos analista de datos y monitoreás el funnel de pagos.

Alerta:
Pico de abandonos en el paso de pago (+35% en las últimas 24h)

Paso 1. Listá 3 posibles causas de esta anomalía  
Paso 2. Justificá cada una e indicá el nivel de confianza (alto, medio, bajo)
```

> 🧪 Listo para usar en ChatGPT, Claude, Gemini o cualquier LLM que soporte prompts estructurados.

---

## ✅ Por qué funciona

- **Chain-of-Thought** estructura la exploración de hipótesis  
- **Role Prompting** simula el análisis desde una perspectiva profesional  
- **Cuantificación de Incertidumbre** permite priorizar según probabilidad