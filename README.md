Groq-powered Conversational AI Agent
------------------------------------
The repository contains the solution to a technical assignment in the category of building an advanced conversational AI agent with the Groq API. The project executes key LLM management principles,
including the maintenance of conversation history, extraction of structured data, and dynamic context management.

Project Components
------------------
Task 1 - Advanced Conversation Management:-
  This component implements a powerful AI conversation agent that generates coherent dialogue over extended periods of time. Features include: 
  Contextual Memory: A key user-provided concept or fact is cleverly remembered and then recalled by the agent across conversation turns, e.g., name, location, personal preferences. 
  Dynamic Summarization: Periodic summarizing of conversation history keeps context windows from overflowing; it also ensures efficiency, whereby focus is maintained on recent and important information.

Task 2-JSON Schema Classification & Information Extraction:-
  The component presents an example of an LLM function call for structured data extraction, where the agent can:
    *Structured Parsing: From unstructured conversational text, the agent can uniquely identify and extract five data points, namely name, email, phone, location, and age.
    *Data Validation: The extracted data are returned in a clean JSON format, which is a machine-readable output consistent with a predefined schema.

Getting Started
---------------
To run this project, set up your environment inside Google Colab.
Grab the Groq API Key: Go to the Groq Console and fetch your own API key.
Set Up Your Colab Secrets: Open the Colab notebook; add your API key to the secret manager. Name the secret GROQ_API_KEY.
Run the Notebook: Run all cells in the notebook. The codes will take you through an interactive demonstration for Task 1 and Task 2.
