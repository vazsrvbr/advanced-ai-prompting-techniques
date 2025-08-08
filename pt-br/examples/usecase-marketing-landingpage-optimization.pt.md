# 📈 Caso de Uso: Otimização de Landing Page com Base em Comportamento

**Área**: Marketing  
**Técnicas combinadas**: 🎯 Few-Shot Prompting + 🪞 Prompting Reflexivo + 📉 Quantificação de Incerteza

---

## 🧩 Cenário

A equipe quer melhorar o desempenho de uma landing page com alto volume de tráfego.  
Os dados mostram alta taxa de rejeição, mas os testes A/B não foram conclusivos.  
Sessões foram analisadas e segmentadas com base em comportamento.

---

## 🎯 Objetivo do Prompt

Gerar um plano de otimização que:
- Sugira mudanças concretas na estrutura e no conteúdo
- Considere padrões de comportamento do usuário
- Apresente nível de confiança e justificativa para cada sugestão

---

## 🧠 Prompt

```
Você é especialista em conversão.

Resumo de sessão (Hotjar):
- Tempo na página: 6s
- Scroll: 18%
- Cliques: nenhum
- Origem: anúncio no YouTube
- Saída: retorno ao Google

Etapa 1. Sugira 3 mudanças de layout ou texto para reduzir a taxa de rejeição  
Etapa 2. Justifique cada sugestão  
Etapa 3. Indique o nível de confiança (alto, médio, baixo)
```

> 🧪 Pronto para uso em ChatGPT, Claude, Gemini ou qualquer LLM com suporte a prompts estruturados.

---

## ✅ Por que funciona

- O uso de **Few-Shot Prompting** orienta a estrutura e expectativa da saída  
- O componente **reflexivo** força o modelo a justificar e criticar suas sugestões  
- A **quantificação de incerteza** ajuda a priorizar e revisar com mais critério