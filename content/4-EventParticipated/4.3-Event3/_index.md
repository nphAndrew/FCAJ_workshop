---
title: "Event 3"
date: 2026-01-01
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---


# Event 3
Event report: “FCAJ x FPTU: Cloud Mastery 1”

| Item | Details |
| --- | --- |
| Event name | FCAJ x FPTU: Cloud Mastery 1 |
| Time | 09:00 – 12:00, Saturday, November 14, 2026 |
| Location | 26th Floor, Bitexco Financial Tower, No. 2 Hai Trieu, Ben Nghe Ward, District 1, Ho Chi Minh City (AWS Vietnam Office) |
| Organizers | First Cloud AI Journey (FCAJ) and FPT University (FPTU) |
| Registration | Through the FPTU Student Portal; seats were limited and registration closed once full |
| Role | Attendee / FPTU student and intern |

### Context

Cloud Mastery 1 took place during the ninth week of the internship. At this stage, ContractGuard had moved beyond the design phase: the worker was processing jobs from SQS, the legal pipeline was storing Articles in Supabase and Qdrant, and the team was integrating real jobs from the web application's queues.

The main questions were no longer about how individual AWS services worked, but whether the current architecture followed real enterprise practices. The morning Q&A session with AWS specialists provided an opportunity to discuss these concerns directly.

### Event Objectives

- Provide FPTU students with opportunities to connect and network.
- Introduce enterprise cloud architecture and production AI systems.
- Offer career guidance for students interested in Cloud and AI.
- Strengthen community engagement through a quiz and introduce AWS Student Community Day Vietnam 2026.

### Highlights

#### 1. Registration and Organization

The event was organized specifically for FPTU students, with registration through the Student Portal and a limited number of seats at the AWS office. Registration filled up quickly, reflecting the growing interest in Cloud Computing and AI among students.

#### 2. Atmosphere at the AWS Vietnam Office

The event attracted many students, creating an active environment for networking. The open space made it easy to connect with participants from different teams and internship cohorts. Many were also developing similar projects, making discussions during breaks particularly valuable.

#### 3. Interactive Q&A Session

The Q&A was the main part of the event and continued longer than originally scheduled. Students raised questions about:

- **Careers and interviews:** Building a CV, presenting team projects, and preparing for technical interviews.
- **Internship strategies:** Choosing between specializing in one area and developing broader technical knowledge.
- **System architecture:** Selecting between Serverless and Containers, as well as deploying AI models in production.

AWS specialists answered using practical examples from real projects. One important point was that there is rarely a universally correct architecture. Every decision involves trade-offs between cost, complexity, reliability, and development speed. Engineers should be able to explain the reasons behind their technical choices.

#### 4. Minigame Quiz

The event concluded with an online quiz based on practical scenarios. One question focused on distinguishing an **enterprise AI application** from an **academic AI prototype**, summarizing one of the key themes discussed throughout the event.

#### 5. Introduction to AWS Student Community Day Vietnam 2026

The organizers also introduced AWS Student Community Day Vietnam 2026, an upcoming cloud-focused workshop designed for students.

### Key Takeaways

- **Enterprise AI differs from academic AI.** Academic projects often focus on achieving high accuracy on fixed datasets, while enterprise AI must solve real business problems using constantly changing data. It also needs to be secure, scalable, reliable, cost-effective, and explainable.
- **Architecture involves trade-offs.** Understanding and explaining why a particular design was selected is just as important as implementing it.
- **Community interaction provides practical insights.** Discussions with AWS specialists and other students reveal expectations and challenges that may not be considered during independent learning.
- **Asking questions accelerates learning.** Documentation explains how services work, but practical discussions help clarify when to use them and what problems may occur.

### Application to the ContractGuard Project

The distinction between enterprise and academic AI became a useful checklist for reviewing ContractGuard:

- **Handling real-world inputs:** Contracts can arrive as PDF, DOCX, or phone images. The input-processing service validates files, extracts text, and performs Vietnamese OCR before sending content to the agents.
- **Reliable failure handling:** SQS moves messages to a dead-letter queue after three failed receives. Failed jobs are reported to users with an error code, and users can cancel ongoing analyses.
- **Handling duplicate messages:** Since SQS may deliver the same message more than once, workers use DynamoDB leases, conditional writes, and idempotency keys to prevent duplicate processing and conflicting results.
- **Explainable results:** Each finding includes an exact quotation and a legal reference, while risk scores are calculated using version-controlled code. This allows users to understand why a clause is considered risky.
- **Security and privacy:** Since contracts contain sensitive information, telemetry excludes contract content, and IAM permissions are separated by bucket prefix, queue, and table.
- **Cost management:** The AWS demonstration environment runs mainly during showcases, while daily staging activities are performed elsewhere to reduce AWS credit consumption.

AWS Student Community Day Vietnam 2026 was also identified as a potential next step for continuing technical learning after the internship.

### Assessment of the Event

Among the three events, Cloud Mastery 1 provided the most valuable opportunity to ask technical questions because the team already had a working project to discuss. The open discussions with AWS specialists helped validate several architectural decisions while highlighting areas that needed further improvement, particularly ContractGuard components still running on a single machine within one Availability Zone.

Overall, the event gave the team a practical list of improvements and a clearer understanding of how to evaluate and present the project from an enterprise perspective.

### Check-in photo


![Check-in photo at the event](/images/4-EventParticipated/event3-checkin.jpg)


