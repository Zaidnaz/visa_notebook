✈️ Visa Logic Agent

Kaggle AI Agents Intensive - Capstone Project

An intelligent multi-agent system that acts as your personal immigration lawyer, finding official visa rules and calculating safe application deadlines.

📖 Table of Contents

The Problem

The Solution

Architecture

Key Features

Installation & Usage

Example Scenario

The Team

🧐 The Problem

International travel planning is broken. Finding accurate visa requirements involves navigating:

Outdated embassy websites.

Confusing government jargon.

Conflicting travel blogs.

A single mistake in understanding processing times or document requirements can result in denied boarding and ruined trips.

💡 The Solution

The Visa Logic Agent is not just a chatbot. It is a deterministic workflow that uses multiple specialized AI agents to:

Search live sources for the most recent policies (no training data hallucinations).

Extract specific rules (processing time, visa type) into structured JSON.

Calculate precise "Apply By" deadlines using logic tools.

🏗️ Architecture

This project uses a Sequential Multi-Agent Pattern.

graph TD
    User[User Input] -->|Citizenship, Destination, Date| Researcher
    
    subgraph "Visa Logic Swarm"
        Researcher(🕵️ Researcher Agent) -->|Search Query| ToolSearch[DuckDuckGo Search]
        ToolSearch -->|Raw HTML/Text| Specialist(🧠 Specialist Agent)
        Specialist -->|Structured JSON| TimelineTool[📅 Date Logic Tool]
        TimelineTool -->|Calculated Deadline| Concierge(🛎️ Concierge Agent)
    end
    
    Concierge -->|Final Itinerary & Warnings| FinalOutput[Final Report]


The Agents

🕵️ Researcher Agent: Formulates optimal search queries to bypass travel blogs and find official government sources.

🧠 Specialist Agent: The "Logic Brain." It reads messy search results and extracts key metadata (Visa Type, Processing Days) into strict JSON format.

🛎️ Concierge Agent: The "Face." It takes the calculated data and writes a friendly, helpful email to the user with clear warnings.

🔑 Key Features

This project demonstrates the following core concepts from the AI Agents Intensive:

✅ Multi-Agent Orchestration: Decomposing a complex task (legal research) into smaller, manageable steps handled by specialized personas.

✅ Tool Use (Function Calling): * DuckDuckGo Search: For retrieving real-time world knowledge.

Date Calculator: A Python-based tool for deterministic date math (preventing LLM math errors).

✅ Context Engineering: Using structured dictionaries (Session Memory) to pass user details (Citizenship/Destination) accurately between agents.

⚙️ Installation & Usage

Prerequisites

Python 3.9+

A Google Gemini API Key (Get it here)

1. Clone the Repository

git clone [https://github.com/yourusername/visa-logic-agent.git](https://github.com/yourusername/visa-logic-agent.git)
cd visa-logic-agent


2. Install Dependencies

pip install -r requirements.txt


3. Set API Key

Export your key as an environment variable:

# Windows
set GOOGLE_API_KEY=your_key_here

# Mac/Linux
export GOOGLE_API_KEY=your_key_here


4. Run the Agent

python visa_logic_agent.py


🧪 Example Scenario

User Input:

Citizenship: Indian

Destination: Brazil

Trip Date: 2025-12-25

Agent Workflow (Logs):

Researcher searches: "Official Brazil visa requirements for Indian citizens 2025"

Tool finds: "Brazil grants visa-free entry to Indians for tourism..."

Specialist extracts: {"visa_type": "Visa Free", "processing_days": 0}

Concierge reports:

Hello! Great news for your trip to Brazil! 🇧🇷

As an Indian citizen, you do not need a visa for tourism purposes. This saves you paperwork and processing fees!

Status: Visa Free

Deadline: N/A (Just ensure your passport has 6 months validity!)

Have a safe flight on Dec 25th! ✈️

👥 The Team

Created for the Kaggle AI Agents Intensive 2025.

Team Member

Email

Shashwat Kumar

shaswatkumar45@gmail.com

Vedant Bathwal

vedant.bathwal52@gmail.com

Mahamad Zaid

mahamad9243@gmail.com

Note: This project is a prototype. Always verify travel documents with official embassies before booking.