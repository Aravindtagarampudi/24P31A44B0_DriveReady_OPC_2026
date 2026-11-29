# Day 6 – Workflows, Planning and LangGraph

## Sweet Crumbs – AI-Powered Bakery Assistant 🍰

### 📌 Overview

Day 6 of the One Person Company – AI Agents Workshop focused on workflows, planning and LangGraph.

As part of this task, I built a **Sweet Crumbs Router using LangGraph**. It identifies customer intent and routes messages to the appropriate node based on the customer's request.

### 🎯 Objectives

- Understand workflows and their importance in AI agents.
- Learn how LangGraph manages workflow execution.
- Create structured output using Pydantic.
- Classify customer messages into different intents.
- Build a graph using nodes and edges.
- Implement conditional routing.
- Visualize and test the workflow.

### 🛠️ Technologies Used

- Python
- Google Colab
- LangGraph
- LangChain
- Groq LLM
- Pydantic

### 🧠 Workflow Architecture

The Sweet Crumbs router contains three main paths:

1. **FAQ:** Handles customer questions about bakery prices, timings, delivery and policies.
2. **ORDER:** Helps customers with cake orders by collecting the required details.
3. **OTHER:** Handles greetings and unrelated messages with a general response.

### 🔄 Workflow

```text
          START
            |
            v
         CLASSIFY
            |
      Conditional Routing
       /      |      \
      /       |       \
    FAQ     ORDER     OTHER
     |        |         |
     v        v         v
    END      END       END
```

### ⚙️ Implementation

The project was implemented through the following steps:

1. Initialized the Groq LLM.
2. Imported the required libraries.
3. Created `BakeryState` using `TypedDict`.
4. Defined an `Intent` model using Pydantic and `Literal`.
5. Created the structured-output intent classifier.
6. Designed separate FAQ and ORDER prompts.
7. Created the `classify`, `answer_faq`, `take_order` and `other` nodes.
8. Implemented a routing function.
9. Built and compiled the LangGraph workflow.
10. Visualized the graph.
11. Tested the workflow using different customer messages.
12. Used streaming to observe the execution of each node.

### 🧪 Test Cases

| Customer Message | Expected Intent |
|---|---|
| Do you deliver cakes? | FAQ |
| I want to order two chocolate cakes. | ORDER |
| Good morning! | OTHER |

### 📚 Key Learnings

- A workflow consists of connected steps that execute in a defined sequence.
- Nodes represent individual functions or processing steps.
- Edges connect nodes and determine workflow movement.
- Conditional edges allow workflows to follow different paths.
- Structured output helps classify customer messages into predefined categories.
- LangGraph makes it easier to build, visualize and manage multi-step AI workflows.
- Streaming helps observe the execution of individual nodes.

### ⚠️ Current Limitations

- The current implementation uses LLM-generated responses for FAQ and order handling.
- It does not yet connect to a real bakery FAQ database.
- It does not save or confirm actual customer orders.
- Each message is handled independently without conversation memory.

### 🚀 Future Improvements

- Integrate bakery tools such as `search_faq`, `get_price`, `is_open` and `log_order`.
- Connect Google Sheets for order management.
- Add conversation memory.
- Implement owner approval before confirming orders.
- Improve the workflow with additional AI agents.

### ✅ Conclusion

Day 6 helped me understand how to build structured AI workflows using LangGraph. I successfully created a Sweet Crumbs router that classifies customer messages and directs them to the appropriate workflow branch.

This is another step toward developing a complete AI-powered bakery assistant as part of my One Person Company workshop project.

---

**Workshop:** One Person Company – AI Agents Workshop  
**Project:** Sweet Crumbs – AI-Powered Bakery Assistant  
**Day:** 6 – Workflows, Planning and LangGraph
