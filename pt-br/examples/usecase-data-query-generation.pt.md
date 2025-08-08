# 📊 Caso de Uso: Geração de SQL a partir de Requisição em Linguagem Natural

**Área**: Dados  
**Técnicas combinadas**: 🧩 Meta-Prompting + 🎯 Few-Shot Prompting + 🧠 Chain-of-Thought

---

## 🧩 Cenário

A equipe de dados recebe muitas solicitações que poderiam ser resolvidas com SQL,  
mas os usuários nem sempre sabem como escrever ou estruturar bem o pedido.

---

## 🎯 Objetivo do Prompt

Ajudar na criação de queries SQL que:
- Interpretem corretamente a intenção do usuário
- Gerem instruções claras e estruturadas
- Apresentem a construção do código com raciocínio lógico

---

## 🧠 Prompt

```
Você é analista sênior de dados. Sua tarefa é transformar perguntas em consultas SQL otimizadas.

Requisição:
"Quero ver a receita total por categoria de produto nos últimos 90 dias."

Etapa 1. Reescreva o pedido como uma descrição técnica  
Etapa 2. Construa a query passo a passo  
Etapa 3. Mostre apenas o código final validado

> 🧪 Pronto para uso em ChatGPT, Claude, Gemini ou qualquer LLM com suporte a prompts estruturados.

---

## ✅ Por que funciona

- **Meta-Prompting** define uma estrutura padrão de raciocínio técnico  
- **Few-Shot Prompting** facilita reaproveitamento e adaptação  
- **Chain-of-Thought** melhora a clareza e a lógica da query