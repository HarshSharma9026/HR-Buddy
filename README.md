# HR Policy Bot — Capstone Project

**Harsh Vardhan Sharma | Roll No: 23052573 | Agentic AI 2026**

## Setup

1. Install dependencies:
   ```
   pip install -r requirements.txt
   ```

2. Add your Groq API key:
   ```
   cp .env.example .env
   # Edit .env and paste your GROQ_API_KEY
   ```

3. Run the Streamlit UI:
   ```
   streamlit run capstone_streamlit.py
   ```

4. Or run the notebook:
   ```
   jupyter notebook day13_capstone.ipynb
   ```

## File Structure

```
hr_policy_bot/
├── agent.py                  # LangGraph agent (8 nodes)
├── capstone_streamlit.py     # Streamlit UI
├── day13_capstone.ipynb      # Capstone notebook
├── user_memory.py            # Profile persistence
├── knowledge_base/
│   └── hr_docs.py            # 12 HR policy documents
├── profiles/                 # Auto-created: employee profiles
├── requirements.txt
└── .env                      # Add your GROQ_API_KEY here
```
