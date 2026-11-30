---
title: "Event 1"
date: 2026-01-01
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---


# Event 1
Event report: “Buildrathon Kickoff: Code the Future with CMC Global”

| Item | Details |
| --- | --- |
| Event name | Buildrathon Kickoff: Code the Future with CMC Global |
| Time | 09:00 – 12:00, Saturday, September 26, 2026 |
| Location | 26th Floor, Bitexco Financial Tower, 45 Ngo Duc Ke, Ben Nghe Ward, District 1, Ho Chi Minh City (AWS Vietnam Office) |
| Organizers | First Cloud AI Journey (FCAJ) Community and CMC Global |
| Role | Attendee |

### Speakers and Guests

- **Mr. Huynh Hoang Long** – Event host and administrator of the FCAJ Community.
- **Cloud and AI specialists from CMC Global** – Senior solution architects and technical leaders.
- **Technical mentors** – Supported participants during the hands-on challenge.

### Context

The kickoff event took place at the end of the second week of the internship, when the ContractGuard team had completed reviewing the project requirements and was preparing to design its three-agent workflow: classification, risk scoring, and recommendation.

Although the team was already familiar with calling language models through code, questions remained about what makes an AI agent different from a traditional prompt and how businesses deploy agents in production. The event addressed these topics through technical sessions, a career talk show, and a hands-on challenge. It also officially launched the Buildrathon.

### Event Objectives

- Understand AWS infrastructure for Generative AI and Agentic AI.
- Learn how to build a basic AI Agent prototype.
- Gain career insights from CMC Global professionals.
- Connect with other students and form teams for the Buildrathon.

### Key Sessions

#### 1. Generative AI and AI Agents in Real Business Scenarios

The first session introduced the infrastructure behind AI applications, including computing, storage, networking, and identity management. Speakers emphasized that building an AI solution requires more than just a language model.

They also explained the difference between a single-prompt LLM and an AI agent. While a traditional prompt generates an answer and stops, an agent can plan multiple steps, select tools or APIs, process their results, and continue working toward a specific goal.

CMC Global shared real-world business applications where agents automate operational tasks. An important principle was that agents must operate within clear boundaries, with restricted data access, authorized APIs, and human or rule-based validation before taking important actions.

#### 2. Talk Show: Building a Career in the Cloud and Generative AI Era

The talk show focused on career development in the technology industry. One key message was that AI amplifies existing abilities: engineers with strong foundations can use AI to work more efficiently, while those lacking fundamental knowledge may simply produce incorrect results faster.

The speakers highlighted several qualities expected from interns and fresh graduates at CMC Global:

- **Proactiveness:** Taking initiative and asking questions.
- **Technical foundations:** Understanding cloud computing, data, and programming fundamentals.
- **Adaptability:** Continuously learning as technologies evolve.
- **Practical experience:** Building real projects and explaining their implementation clearly.

The recommended learning roadmap started with networking, Linux, and programming, followed by cloud services, data, and eventually building AI systems for production environments.

#### 3. Hands-on Challenge: Building an AI Agent

Participants developed a basic AI Agent on AWS through three main activities:

1. **Prompt Engineering:** Defining the agent's role, tasks, instructions, and limitations.
2. **RAG with a Knowledge Base:** Connecting documents to the agent so it can generate answers based on actual information rather than guessing.
3. **Action Groups:** Integrating APIs that allow the agent to determine when and how to perform specific actions.

Technical mentors helped participants troubleshoot issues during implementation. Most problems involved permissions, unclear API parameters, and knowledge base synchronization rather than the language model itself.

#### 4. Ice-breaking and Networking

The event concluded with networking activities, bringing together students from different universities, CMC Global engineers, and FCAJ community members. Participants exchanged ideas and formed teams for the upcoming Buildrathon stages.

### Key Takeaways

- **AI is an amplifier of human capabilities.** Understanding cloud infrastructure and technical fundamentals remains essential alongside AI knowledge.
- **Career development goes beyond salary.** Practical experience, networking, and exposure to real-world systems are equally valuable.
- **A production AI agent requires several components:** a foundation model, knowledge base, tools or APIs, and guardrails.
- **Prompt Engineering and RAG improve reliability.** AI outputs should be grounded in evidence and validated rather than blindly trusted.

### Application to the ContractGuard Project

Several concepts from the event were directly relevant to ContractGuard's development:

- **Specialized agents:** The project separates responsibilities into three agents: clause classification, risk evaluation, and recommendation generation. This makes each component easier to test and maintain.
- **Consistent prompt structure:** All agents follow a common format covering role, instructions, context, and constraints in both Vietnamese and English.
- **Output validation:** ContractGuard verifies that quotations generated by agents exactly match the original contract clauses. Invalid findings are discarded, and risk scores are calculated using version-controlled code rather than the LLM.
- **Controlled tool access:** Agents 2 and 3 access the legal knowledge base through a read-only MCP gateway, ensuring that agents can only use authorized resources.
- **Continuous learning:** FCAJ hands-on labs help the team strengthen its AWS and infrastructure knowledge before each project milestone.

### Assessment of the Event

Overall, the event provided valuable insights into how businesses apply Generative AI and AI agents in practical environments. The presentations from CMC Global specialists and Mr. Huynh Hoang Long helped connect theoretical concepts with real-world applications.

The hands-on challenge was the most valuable part, as participants learned to build an agent while solving practical issues related to permissions, API integration, and knowledge bases. The event also created opportunities to connect with other students interested in Cloud Computing and AI.

Most importantly, it gave the ContractGuard team a clearer understanding of agentic AI architecture and practical considerations for developing a more reliable system.

### Check-in photo


![Check-in photo at the event](/images/4-EventParticipated/event1-checkin.jpg)


