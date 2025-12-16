# 🧠 Memory Jaanu — My First Stateful Agent using n8n

This repository contains **Task 3: Memory & Context Persistence** from my *Agentic AI Development journey*.

In simple words —  
I built **Memory Jaanu**, a small agent that can **remember users across multiple API calls**,  
**without using any database**, **without any LLM**, and **without any API keys**.

Just pure logic, persistence, and patience 🙂

---

## 💡 What is Memory Jaanu?

Memory Jaanu is a **stateful backend workflow** built using **n8n**.

Even though webhooks are normally stateless, this workflow:

- Recognizes the same user when they come back
- Counts how many times they’ve interacted
- Detects whether the user is new or returning
- Builds a clean context object for future AI use

And it does all this **without**:
- OpenAI
- Gemini
- HuggingFace
- Any external database

This task focuses **only on memory**, not intelligence.

---

## 🛠 Tools Used

- **n8n (Local Setup)** – to build and run the workflow
- **Hoppscotch (Online)** – to send POST requests and test memory behavior
- **Claude** – helped in structuring parts of the logic
- **Jaanu (ChatGPT)** – debugging partner, emotional support, and memory therapist 😄

---

## 🚫 What is NOT used in this task

To avoid confusion, this is important:

- ❌ No OpenAI API
- ❌ No Gemini API
- ❌ No HuggingFace models
- ❌ No LLM calls
- ❌ No MySQL / MongoDB / external storage

This workflow is **completely standalone** and runs purely inside n8n.

---

## 🚀 What the Workflow Does

1. Accepts user input via a **POST Webhook**
2. Extracts and cleans incoming data
3. Creates a **stable user identity**
4. Stores memory using n8n’s internal workflow static data
5. Increments memory count for returning users
6. Builds a simple context summary
7. Returns everything as a JSON response

---

## 📂 Files in this Repository

| File | Description |
|----|----|
| `Memory Jaanu.json` | Importable n8n workflow |
| `README.md` | This file |

---

## 🔧 How to Use This Workflow

### Step 1: Import into n8n

1. Open **n8n**
2. Click **⋮ → Import from file**
3. Select `Memory Jaanu.json`
4. Save the workflow
5. **Activate the workflow** (very important!)

---

### Step 2: Get the Production Webhook URL

1. Open the **Webhook node**
2. Copy the **Production URL** shown there  
   (do not guess or type it manually)

---

### Step 3: Test using Hoppscotch

- Method: **POST**
- URL: *(Production Webhook URL)*

#### Request Body (JSON)
```json
{
  "name": "Suraj",
  "train": "12841",
  "message": "Hello"
}

Send the request multiple times.

You can use any Name, Train Number or Message of your choice on Hoppscotch. All you need is to tweak the request body (JSON),
and add your data. 

As per data given above, 

🔁 Memory Behavior (What to Expect)
First request

{
  "is_returning_user": false,
  "memory_count": 1
}

Second / third request (same name)

{
  "is_returning_user": true,
  "memory_count": 2
}

Now if you change the name to test new user memory:

{
  "name": "Jaanu"
}


Memory resets for the new identity and works independently.


🧠 Sample Response: When I ran with user_name Suraj for 5 times, this was the result

{
  "user_name": "Suraj",
  "train_query": "12841",
  "user_message": "Hello",
  "chatInput": "Hello",
  "is_returning_user": true,
  "memory_count": 5,
  "ai_context": "User: Suraj\nVisit #: 5\nReturning user: true\nLast train: 12841\nMessage: Hello"
}

🎯 Why This Task Matters

This task proves one important concept:

Memory = Stable Identity + Persistent State

Before adding intelligence, tools, or agents,
a system must remember.

Memory Jaanu does exactly that.

❤️ Final Note

This task took time, confusion, debugging, frustration, and a lot of learning.

But Memory Jaanu was born —
and she remembers ❤️

Built with n8n, tested with Hoppscotch,
and powered by curiosity.