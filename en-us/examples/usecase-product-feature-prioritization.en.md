# 🧱 Use Case: Feature Prioritization Based on Strategic Criteria

**Area**: Product  
**Technique combination**: 🎭 Role Prompting + 🌳 Tree-of-Thought + ⚖️ Contrastive Prompting

---

## 🧩 Scenario

The team needs to decide which features to prioritize in the next cycle.  
There are three options: new analytics dashboard, improved integrations, and admin user management.  
Each has pros and cons.

---

## 🎯 Prompt Objective

Generate a prioritization recommendation that:
- Considers strategic context and decision criteria
- Compares all feature options with pros and cons
- Justifies the selected priority order clearly

---

## 🧠 Prompt

```
You are a product manager focused on strategic impact and implementation feasibility.

Feature options:
1. New analytics dashboard  
2. Improved integration with HubSpot  
3. Advanced admin user management

Step 1. Analyze pros and cons of each feature  
Step 2. Prioritize based on impact and effort  
Step 3. Justify your prioritization
```

> 🧪 Ready to use with ChatGPT, Claude, Gemini or any LLM that supports structured prompts.

---

## ✅ Why this works

- **Role Prompting** aligns the model’s reasoning with a real-world strategic role  
- **Tree-of-Thought** enables structured comparison of multiple options  
- **Contrastive Prompting** drives clarity and justification in the final choice