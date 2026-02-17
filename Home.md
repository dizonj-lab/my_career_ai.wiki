# Welcome to My Career AI Chatbot
## Foundational AI Agent — A Deliberate Starting Point

This project is a foundational implementation of an AI Agent built using minimal abstraction and very basic agent engineering principles.
Rather than relying heavily on AI orchestration frameworks, this system was intentionally constructed with:
* Direct OpenAI API integration
* Manual prompt control
* Explicit tool definitions
* Simple document grounding
* Custom function handling logic

The objective was not to build the most advanced agent on day one, but to move beyond theory and construct something purposeful and functional. 

This project focuses on understanding the mechanics of agent engineering deeply while establishing a working baseline that can evolve over time. It leverages an LLM constrained to a defined and controlled dataset (specifically curated career documents and CV PDFs) to ground responses in verified information. By intentionally limiting the agent’s knowledge scope, the system ensures contextually accurate, reliable, and professional outputs while reinforcing disciplined, data-driven AI design principles.

## How it works?
The AI Career Agent is publicly deployed on Hugging Face Spaces:

Live Demo: https://huggingface.co/spaces/dizonj/My_Career_AI

This deployment demonstrates:
* End-to-end integration (UI → LLM → Tool layer)
* Cloud-hosted inference
* Runtime document grounding
* Production-ready environment configuration
* Real-world accessibility for testing and collaboration

## What it does?
The bot acts as a digital alter ego, answering questions about my career, experience, and professional journey. Powered by an LLM, it grounds its responses in predefined career documents (my CV PDFs and summary) to ensure contextual accuracy. It provides an interactive way for visitors to explore my background, skills, and work history in a dynamic and conversational format.

## Technology Stack?

This project is built using a lightweight yet production-aware AI stack, emphasizing foundational agent engineering, explicit control, and governance-conscious design over heavy framework dependency.

* OpenAI API – Core LLM for reasoning and response generation
* Prompt Engineering & Context Injection – Structured system prompts, identity framing, runtime date injection, and controlled document grounding to ensure deterministic and context-aware outputs
* Function Calling (Tool Layer) – Structured workflow execution for engagement logging and unknown-question capture
* Python – Primary orchestration and execution layer
* Gradio – Web-based conversational interface
* pypdf – Multi-document PDF ingestion for CV grounding
* dotenv – Secure environment configuration management
* Pathlib – Cross-environment file handling
* pytz / datetime – Temporal awareness injection
* Pushover API – Real-time notification and telemetry alerts
* Hugging Face Spaces – Public cloud deployment

The stack reflects deliberate design choices to prioritize clarity, observability, and architectural discipline while establishing a strong foundation for future advanced agent systems.

## Solution Design

The solution design in C4 using Mermaid.
> [C4 Context Diagram](../blob/main/docs/c4_level1-context.md)

> [C4 Container Diagram](../blob/main/docs/c4_level2-container.md)

> [C4 Components Diagram](../blob/main/docs/c4_level3-components.md)

> [Sequence Diagram](../blob/main/docs/sequence_diagrams.md)

## Lessons and Opportunities
This project lays the groundwork for future enhancements, including:
1. Agentic AI with RAG-based grounding for structured knowledge retrieval
1. Guardrails design using constrained rule-based datasets
1. MCP-style extensibility by expanding agent capabilities through structured tools and dynamic prompt injection

## Kudos!
This project is inspired by [Ed Donner](../../blob/main/docs/c4_level1-context.md) Foundational AI Agent Engineering approach, particularly the principle of grounding an AI agent to a defined and controlled set of data. This project is also the practical application of the Agentic RAG concepts in my NUS Graduate Certificate course in Intelligent Reasoning systems. 