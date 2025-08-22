# Guardrail Agents Example 🚦🤖

This project demonstrates how to use **OpenAI Agents SDK** with **input guardrails** to control student requests for class timings.  

The setup includes:
- **Teacher Agent** → Decides if a request is a change request.  
- **ClassTimings Agent** → Ensures students cannot change class timings.  
- **Guardrail Function** → Blocks requests where class timings are being changed.  

---

## 🛠 Features
- Implements **Agents SDK** (`Agent`, `Runner`, `trace`).  
- Uses **Guardrails** to prevent students from bypassing rules.  
- Structured with **Pydantic models** for input/output validation.  
- Rich logging for better visibility in the terminal.  

---

## 📂 Project Structure
