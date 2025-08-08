# 📈 Caso de Uso: Secuencia de Activación de Usuarios

**Área**: Growth  
**Combinación de técnicas**: 🧱 Prompt Cascading + 🎭 Role Prompting + 🌀 Self-Consistency

---

## 🧩 Escenario

El equipo está rediseñando el onboarding y quiere probar una secuencia guiada de activación.  
El objetivo es diseñar un flujo de primera sesión que se adapte al comportamiento del usuario.

---

## 🎯 Objetivo del Prompt

Diseñar una secuencia que:
- Se adapte al perfil y canal de entrada del usuario
- Use el tono de un especialista humano en onboarding
- Compare variantes y elija la más efectiva

---

## 🧠 Prompt

```
Sos especialista senior en onboarding para un producto SaaS.

Perfil del usuario:
- Entró por una campaña para freelancers
- Creó cuenta pero no terminó la configuración
- No invitó colaboradores ni agregó forma de pago

Paso 1. Diseñá una secuencia de 3 pasos para este usuario  
Paso 2. Escribí el tono y CTA de cada paso  
Paso 3. Proponé 2 variantes por paso  
Paso 4. Elegí la mejor variante usando tu experiencia
```

> 🧪 Listo para usar en ChatGPT, Claude, Gemini o cualquier LLM que soporte prompts estructurados.

---

## ✅ Por qué funciona

- **Role Prompting** orienta tono y decisiones desde el rol experto  
- **Prompt Cascading** ordena la lógica del flujo  
- **Self-Consistency** ayuda a elegir entre alternativas de manera fundamentada