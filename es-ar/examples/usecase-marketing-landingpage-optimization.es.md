# 📈 Caso de Uso: Optimización de Landing Page Basada en Comportamiento

**Área**: Marketing  
**Combinación de técnicas**: 🎯 Few-Shot Prompting + 🪞 Prompting Reflexivo + 📉 Cuantificación de Incertidumbre

---

## 🧩 Escenario

El equipo quiere mejorar el rendimiento de una landing page con mucho tráfico.  
Los datos muestran una alta tasa de rebote, pero los tests A/B no fueron concluyentes.  
Se analizaron sesiones y se segmentaron por comportamiento.

---

## 🎯 Objetivo del Prompt

Generar un plan de optimización que:
- Proponga cambios concretos en estructura y contenido
- Considere patrones de comportamiento del usuario
- Incluya nivel de confianza y justificación por cada sugerencia

---

## 🧠 Prompt

```
Sos especialista en conversión.

Resumen de sesión (Hotjar):
- Tiempo en página: 6s
- Scroll: 18%
- Clicks: ninguno
- Entrada: anuncio en YouTube
- Salida: volvió a Google

Paso 1. Proponé 3 cambios en diseño o copy para reducir rebote  
Paso 2. Justificá cada sugerencia  
Paso 3. Indicá el nivel de confianza (alto, medio, bajo)
```

> 🧪 Listo para usar en ChatGPT, Claude, Gemini o cualquier LLM que soporte prompts estructurados.

---

## ✅ Por qué funciona

- **Few-Shot Prompting** estructura la respuesta y mejora la claridad  
- El paso **reflexivo** mejora la solidez del razonamiento  
- La **cuantificación de incertidumbre** ayuda a priorizar pruebas con mayor criterio