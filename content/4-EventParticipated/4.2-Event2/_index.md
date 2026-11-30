---
title: "Event 2"
date: 2026-01-01
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---


# Event 2
Event report: “AWS Cloud and AI Day Hanoi 2026 (HCMC Watch Party)”

| Item | Details |
| --- | --- |
| Event name | AWS Cloud and AI Day Hanoi 2026 |
| Time | 07:30 – 17:00 (UTC+7), Tuesday, September 29, 2026 |
| Location | AWS Vietnam Office, 26th Floor Bitexco, Ho Chi Minh City (watch party) |
| Format | Free one-day in-person event in Hanoi; the keynote and selected sessions were streamed to a watch party in Ho Chi Minh City |
| Role | Attendee (followed the live streams at the HCMC watch party) |
| Event page | aws.amazon.com/vi/events/cloud-day-hanoi |

### Context

Cloud and AI Day is one of Vietnam's major annual AWS events. It took place during the third week of the internship, shortly after the Buildrathon Kickoff. While the kickoff focused on building a single AI agent, this event provided a broader perspective on how enterprises in Vietnam deploy AI in production and the challenges they face. Interns in Ho Chi Minh City joined the watch party at the AWS office to follow the main sessions together.

### Event Objectives

- Explore how Cloud and AI help transform ideas into real products.
- Introduce Agentic AI applications in software development, legacy modernization, and cloud security.
- Learn from real-world enterprise case studies in Vietnam.
- Strengthen connections within Vietnam's builder community.

### Keynote Speakers

- **H.E. Jennifer Wicks** – U.S. Ambassador to Vietnam.
- **Dr. Werner Vogels** – CTO, Amazon.com.
- **Eric Yeo** – Country General Manager, Malaysia, Vietnam, Indochina, AWS.
- **Mai Le** – Director of Product Management, Katalon.
- **Dr. Jens Lottner** – CEO, Techcombank.

### Sessions Followed at the HCMC Watch Party

| **Time** | **Session** |
|:---|:---|
| 09:00 | Keynote: "Why not make every idea possible?" |
| 11:00 | Building Software Like Never Before with Agentic AI |
| 14:00 | Building an AI-Ready Data Foundation and Migration at Scale with AWS Transform |

### Key Technical Highlights

#### 1. Keynote: Making Every Idea Possible

The keynote highlighted how Cloud and AI enable builders to turn ideas into practical products. Techcombank and Katalon shared their experiences in applying these technologies to improve products and business operations.

The main message was that technology is no longer the biggest obstacle. The real challenge is identifying the right problems and developing reliable solutions. Agentic AI was a central theme throughout the event.

#### 2. Building Software with Agentic AI

This session explained how AI-assisted software development is evolving from simple **code completion** to autonomous agents capable of:

- Breaking requirements into smaller tasks.
- Generating code for individual tasks.
- Creating and running unit tests.
- Analyzing errors and improving code until tests pass.

As a result, developers are gradually shifting from writing code manually to acting as **architects and reviewers**. Their responsibilities include defining requirements, setting boundaries, and validating generated code for correctness, security, and efficiency.

#### 3. Building an AI-Ready Data Foundation

One of the key messages from the afternoon session was that **AI model performance depends heavily on data quality**. Before implementing AI, organizations need reliable data pipelines for ingestion, cleaning, cataloguing, and access management.

Services such as Amazon S3, AWS Glue, and Amazon OpenSearch Service were introduced as important components of this infrastructure. Even a powerful model cannot produce trustworthy results when working with outdated, inconsistent, or unauthorized data.

#### 4. Migration at Scale with AWS Transform

The final session demonstrated how AWS Transform uses AI agents to support code transformation, database schema conversion, and modernization of legacy monolithic systems.

This showed that Agentic AI is not limited to developing new applications but can also automate complex and time-consuming tasks involved in migrating existing systems to the cloud.

### Key Takeaways

- **AI is already being used in production in Vietnam.** Banks and technology companies are integrating AI into real products and business operations.
- **Reliable AI requires three foundations:** quality cloud-based data, clear security and identity controls, and observability to monitor system behavior.
- **Cloud and AI knowledge should develop together.** Understanding models alone or infrastructure alone is no longer sufficient.
- **The developer's role is evolving.** Writing code becomes easier, while system design, problem-solving, and code validation become increasingly important.

### Application to the ContractGuard Project

- **Data-first approach:** The AI-ready data foundation concept closely relates to ContractGuard's legal data pipeline. Amazon EventBridge Scheduler triggers legal document collection from vanban.chinhphu.vn. Original documents are stored in S3, while each Article, together with its version and validity dates, is maintained in Supabase and Qdrant. This allows RAG to prioritize legally effective provisions. Without reliable data, all three agents could produce incorrect legal references regardless of prompt quality.

- **Security boundaries:** The AI worker operates in a private subnet without a public IP or inbound access. It connects to AWS services through VPC Endpoints and accesses the Internet through an allowlist proxy. Communication between the two AWS accounts is restricted to S3 and SQS using cross-account IAM permissions.

- **Observability:** Each AI processing stage sends traces to Langfuse, while API logs are collected in CloudWatch Logs. This helps the team investigate failures and understand system behavior.

- **Managed services:** Services such as S3, SQS, DynamoDB on-demand, and ECS Fargate reduce server management efforts, allowing the team to focus more on AI development.

- **Responsible use of AI assistants:** AI tools support boilerplate code generation and documentation, while important decisions involving architecture, IAM policies, and costs are still manually reviewed.

### Assessment of the Event

The event provided an opportunity to follow major AWS sessions together with other interns at the AWS office. Although the presentations were livestreamed, the atmosphere remained engaging, with participants discussing key ideas during breaks.

The technical topics were closely connected to the team's daily labs, including S3, IAM, CloudWatch, queues, and containers, making them easier to understand. Hearing Amazon's CTO and the CEO of a major Vietnamese bank discuss challenges similar to those encountered in a student project also helped connect the team's work with real enterprise applications.

### Check-in photo


![Check-in photo at the event](/images/4-EventParticipated/event2-checkin.jpg)


