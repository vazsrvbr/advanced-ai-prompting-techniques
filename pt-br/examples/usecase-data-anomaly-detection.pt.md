# 📉 Caso de Uso: Investigação de Anomalias em Métricas

**Área**: Dados  
**Técnicas combinadas**: 🧠 Chain-of-Thought + 🎭 Role Prompting + 📉 Quantificação de Incerteza

---

## 🧩 Cenário

Um alerta foi disparado por causa de um pico de desistências na etapa de pagamento.  
A equipe precisa explorar explicações possíveis e gerar hipóteses rapidamente para orientar a investigação.

---

## 🎯 Objetivo do Prompt

Gerar uma análise inicial que:
- Liste possíveis causas para a anomalia
- Use o raciocínio de um analista de dados
- Atribua um nível de confiança a cada hipótese

---

## 🧠 Prompt

```
Você é um analista de dados responsável pelo funil de pagamento.

Alerta:
Pico de desistências na etapa de pagamento (+35% nas últimas 24h)

Etapa 1. Liste 3 causas possíveis para essa anomalia  
Etapa 2. Justifique cada uma e indique o nível de confiança (alto, médio, baixo)
```

> 🧪 Pronto para uso em ChatGPT, Claude, Gemini ou qualquer LLM com suporte a prompts estruturados.

---

## ✅ Por que funciona

- **Chain-of-Thought** estrutura o diagnóstico e facilita a exploração de hipóteses  
- **Role Prompting** simula o raciocínio de um analista de dados real  
- **Quantificação de Incerteza** ajuda a priorizar investigações