# 📊 Caso de Uso: Generación Automática de Consultas SQL a partir de Preguntas

**Área**: Datos  
**Combinación de técnicas**: 🧩 Meta-Prompting + 🎯 Few-Shot Prompting + 🧠 Chain-of-Thought

---

## 🧩 Escenario

El equipo de datos recibe pedidos frecuentes que podrían resolverse con SQL,  
pero los usuarios no siempre saben cómo plantear bien la consulta.

---

## 🎯 Objetivo del Prompt

Ayudar a generar consultas SQL que:
- Interpreten correctamente el pedido del usuario
- Estructuren el razonamiento de forma clara
- Produzcan una consulta final validada y limpia

---

## 🧠 Prompt

```
Sos analista senior de datos. Tu tarea es convertir pedidos en lenguaje natural en queries SQL optimizadas.

Pedido del usuario:
"Necesito ver los ingresos totales por categoría de producto en los últimos 90 días."

Paso 1. Reformulá el pedido en lenguaje técnico  
Paso 2. Construí la consulta paso a paso  
Paso 3. Mostrá sólo la query final validada
```

> 🧪 Listo para usar en ChatGPT, Claude, Gemini o cualquier LLM que soporte prompts estructurados.

---

## ✅ Por qué funciona

- **Meta-Prompting** establece una estructura clara y estandarizada  
- **Few-Shot Prompting** facilita la reutilización del formato  
- **Chain-of-Thought** mejora la lógica y precisión de la consulta