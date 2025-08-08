# 📉 Use Case: Investigating Anomalies in Metrics

**Area**: Data  
**Technique combination**: 🧠 Chain-of-Thought + 🎭 Role Prompting + 📉 Uncertainty Quantification

---

## 🧩 Scenario

An alert triggered due to a spike in dropouts during the payment step.  
The team needs to explore possible explanations and generate quick hypotheses to guide the investigation.

---

## 🎯 Prompt Objective

Generate an initial investigation report that:
- Explores plausible causes for the anomaly
- Assumes the mindset of a data analyst
- Assigns a confidence level to each hypothesis

---

## 🧠 Prompt

```
You are a data analyst monitoring the payment funnel.

Alert:
Spike in dropouts during the payment step (+35% in the last 24h)

Step 1. List 3 possible causes for this anomaly  
Step 2. Justify each one and assign a confidence level (high, medium, low)
```

> 🧪 Ready to use with ChatGPT, Claude, Gemini or any LLM that supports structured prompts.

---

## ✅ Why this works

- **Chain-of-Thought** supports structured hypothesis exploration  
- **Role Prompting** grounds the output in analytical reasoning  
- **Uncertainty Quantification** helps focus efforts based on likelihood