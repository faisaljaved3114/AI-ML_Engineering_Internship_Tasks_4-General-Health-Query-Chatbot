# 🏥 AI Health Chatbot using Mistral-7B-Instruct

## 📌 Task Objective

The objective of this project is to develop a **safe and responsible AI-powered health chatbot** using a large language model (LLM).  

The chatbot is designed to:

- Provide **general health information** in simple, user-friendly language  
- Avoid medical diagnoses or prescriptions  
- Detect emergency-related queries and respond with safety warnings  
- Include medical disclaimers to ensure responsible usage  
- Demonstrate practical implementation of **LLMs in healthcare assistance**

This project serves as a prototype for AI-driven conversational systems in the healthcare domain, emphasizing safety, ethical AI usage, and prompt engineering.

---

## 📊 Dataset Used

This project does **not use a custom fine-tuned dataset**.

Instead, it relies on:

- The pre-trained knowledge embedded in the **Mistral-7B-Instruct-v0.3** model  
- Instruction tuning performed by the model creators  
- Prompt engineering techniques to guide safe responses  

The model was trained on a large mixture of licensed data, publicly available data, and human-generated instruction data (as per Hugging Face model documentation).

No additional medical dataset was used or stored locally.

---

## 🤖 Models Applied

### Primary Model
- **Model Name:** `mistralai/Mistral-7B-Instruct-v0.3`
- **Type:** Instruction-tuned Large Language Model (LLM)
- **Framework:** Hugging Face Transformers
- **Architecture:** Transformer-based causal language model

### Supporting Technologies
- PyTorch
- Hugging Face `transformers`
- `accelerate` for device optimization
- `sentencepiece` tokenizer

### Safety Mechanisms Implemented
- Keyword-based emergency detection filter
- Prompt-based behavior control
- Response length control
- Sampling parameters tuning (temperature, top-p)
- Mandatory medical disclaimer instruction

---

## 🔍 Key Results and Findings

### ✅ Performance Observations

- The chatbot generates **clear and human-like responses** to general health questions.
- Prompt engineering significantly improves safety and response tone.
- Emergency keyword filtering successfully prevents unsafe medical advice.
- Temperature tuning (0.7) provides balanced creativity and factual tone.

### ⚠️ Limitations Identified

- The model may occasionally produce overly generic advice.
- Without external verification (RAG), responses rely solely on pre-trained knowledge.
- Keyword-based emergency detection is simple and can be improved with NLP-based classification.

### 📈 Overall Findings

- Large language models can effectively support **health information assistance** when guided by safety constraints.
- Prompt engineering plays a crucial role in controlling medical risk.
- AI systems in healthcare must include disclaimers and guardrails.
- For production-level deployment, additional safety layers (RAG, medical knowledge base, rule-based systems) are recommended.

---

## 🎯 Conclusion

This project demonstrates how an instruction-tuned large language model can be adapted into a responsible health chatbot prototype.  

It highlights the importance of:
- Ethical AI deployment
- Safety filtering
- Prompt design
- Responsible health communication

The system serves as a foundation for further development into a web-based or production-ready AI healthcare assistant.

---

## ⚠️ Disclaimer

This chatbot is for educational and research purposes only.  
It does not replace professional medical consultation.
