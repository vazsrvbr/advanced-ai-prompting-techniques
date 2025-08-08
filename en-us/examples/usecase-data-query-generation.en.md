# 📊 Use Case: Automatic SQL Query Generation Based on Questions

**Area**: Data  
**Technique combination**: 🧩 Meta-Prompting + 🎯 Few-Shot Prompting + 🧠 Chain-of-Thought

---

## 🧩 Scenario

The data team receives frequent requests that could be solved with SQL,  
but users don’t always know how to ask or format their queries properly.

---

## 🎯 Prompt Objective

Generate SQL queries by:
- Correctly interpreting the user's request
- Structuring a clear reasoning flow
- Producing a clean and optimized final query

---

## 🧠 Prompt

```
You are a senior data analyst. Your job is to convert natural language questions into optimized SQL queries.

User request:
"I need to see total revenue per product category for the last 90 days."

Step 1. Rephrase the request into a technical description  
Step 2. Build the SQL step by step  
Step 3. Output only the final validated query
```

> 🧪 Ready to use with ChatGPT, Claude, Gemini or any LLM that supports structured prompts.

---

## ✅ Why this works

- **Meta-Prompting** standardizes how reasoning and formatting are applied  
- **Few-Shot Prompting** offers a reusable and repeatable structure  
- **Chain-of-Thought** improves logic clarity and query accuracy