---
title: "Sharing and Feedback"
date: 2026-01-01
weight: 7
chapter: false
pre: " <b> 7. </b> "
---
The three-month internship at AWS Vietnam in the First Cloud AI Journey program (14/09/2026 – 14/12/2026) was a highly valuable stage of academic and professional development. This section summarizes the main impressions, what worked well, what could be improved, and suggestions for future cohorts.

### Impressions of the FCAJ internship program

#### 1. Working Environment

The working environment at Bitexco provided a professional atmosphere that supported both individual learning and teamwork. The office was well-equipped, comfortable and offered a suitable space for concentrating on technical tasks. However, the most valuable aspect was the opportunity to work directly with AWS services through dedicated accounts and hands-on credits. Unlike university exercises, where cloud concepts are often demonstrated through theoretical examples, the internship allowed me to experiment with actual AWS resources. For instance, configuring an incorrect IAM permission could immediately prevent a service from accessing another resource. Understanding and resolving these issues helped me gain practical experience and develop a clearer understanding of how cloud systems operate.

#### 2. Mentors and Organizers

Throughout the internship, the mentors encouraged independent thinking rather than providing immediate solutions. Whenever technical difficulties occurred, they guided us to investigate the issue by examining error messages, identifying the responsible IAM roles and reviewing system logs. This gradually helped me develop a more systematic troubleshooting approach. I learned to investigate problems based on evidence instead of making unnecessary configuration changes. In addition, the organizers maintained a structured learning environment through scheduled activities, progress reviews and community sessions. Their support helped participants stay focused and maintain steady progress throughout the program.

#### 3. Relevance to Academic Studies

The internship provided a broader perspective on how Artificial Intelligence is applied in real-world systems. Previously, my understanding of AI was mainly associated with developing models, preparing datasets and evaluating model performance using Python notebooks. However, working on ContractGuard demonstrated that deploying an AI solution involves much more than building an accurate model.

The project required multiple components to work together, including secure document uploads, text extraction, clause segmentation, message queuing, AI agent execution, risk evaluation and database storage. The results also needed to be delivered to users through the web application while maintaining data security and system reliability. This experience helped me connect concepts from AI and data-related coursework with cloud computing and software engineering. It also showed me why infrastructure and system integration are essential parts of developing practical AI applications.

#### 4. Knowledge and Skills Acquired

During the internship, I gained experience in several technical and professional areas:

- **Cloud and technical knowledge:** Practiced configuring AWS IAM permissions, VPC networks, private subnets, VPC Endpoints, S3 storage, SQS queues and dead-letter queues. I also became familiar with DynamoDB conditional writes, ECS Fargate, CloudFront, Secrets Manager, Systems Manager Session Manager and CloudWatch Logs.
- **System architecture:** Improved my ability to understand cloud architecture and evaluate technical decisions using the AWS Well-Architected Framework, particularly in terms of security, reliability, performance and operational efficiency.
- **Cost management:** Learned to consider infrastructure expenses when designing and running cloud resources. This included using available free-tier services, estimating resource costs and avoiding unnecessary charges by shutting down demonstration environments when they were not in use.
- **Collaboration:** Developed teamwork skills by coordinating with other members to define and maintain consistent communication interfaces between the frontend, backend and AI components.
- **Technical documentation:** Practiced preparing structured workshop materials in both English and Vietnamese, with clear instructions to help other participants reproduce the implementation.

#### 5. Teamwork and Community Activities

Working with the team provided an opportunity to experience a collaborative and supportive working culture. Members were encouraged to contribute ideas, discuss alternative solutions and share technical knowledge. When unexpected problems occurred, the team concentrated on understanding and resolving the technical issues instead of assigning responsibility.

Beyond project work, participating in Buildrathon Kickoff, the Cloud and AI Day watch party and Cloud Mastery 1 allowed me to interact with people from different technical backgrounds. These activities offered additional exposure to industry practices, emerging technologies and professional experiences. They also complemented the internship by connecting the technical knowledge gained during project development with broader cloud and AI applications.

#### 6. Policies and Benefits

The internship program provided several resources that supported practical learning and professional development. Participants had access to the office, AWS Skill Builder learning materials, cloud credits and complimentary participation in selected technology events. These opportunities reduced the barriers to experimenting with cloud technologies and allowed interns to explore AWS services through actual implementation. Having access to these resources made the learning experience more practical and encouraged continuous self-study beyond the assigned project tasks.

### Satisfaction level

Choose one level (replace `☐` with `✅`):

| Very satisfied | Satisfied | Neutral | Not satisfied |
| --- | --- | --- | --- |
| ✅ | ☐ | ☐ | ☐ |

One of the most memorable achievements during the internship was successfully processing the first contract through the complete ContractGuard pipeline. The document was submitted through the web application, retrieved from the message queue, and processed by three AI agents before the final results were delivered, including extracted clauses, risk findings, supporting quotations, legal references and risk scores. All of these operations were handled using the AWS infrastructure built by the team. After spending several weeks developing and integrating individual components, seeing the entire system work together successfully was a rewarding experience and made the challenges along the way worthwhile.

### Areas for improvement

The following recommendations are based on challenges encountered throughout the project and could help improve the learning experience for future internship participants:

- **Introduce AI-related practical sessions earlier.** The initial weeks appropriately prioritize fundamental AWS services, particularly networking and computing resources such as VPC and EC2. However, adding a hands-on session around weeks 3–4 on integrating an AI service with Lambda or a container-based environment would allow AI-oriented teams to begin experimenting with their main project components earlier.

- **Provide advance guidance on AWS service quotas.** Some newly created AWS accounts have limited default quotas, and requesting higher limits may require several days. Introducing this limitation at the beginning of the program, along with alternative services or temporary solutions, would help teams plan their implementation more effectively and avoid unnecessary delays.

- **Establish regular technical support sessions.** Organizing a weekly online meeting lasting approximately 45–60 minutes would give participants an opportunity to discuss technical difficulties and receive guidance from mentors. Common topics could include IAM permission issues, CORS configuration and network connectivity problems. This would be particularly beneficial for teams experiencing similar challenges.

- **Encourage technical knowledge exchange between teams.** A mid-program sharing session could be organized for teams to introduce their project architectures, explain important design decisions and discuss implementation challenges. This would create opportunities for participants to learn from different approaches and gain broader perspectives beyond their own projects.

### Would you recommend the program to friends? Why?

**Yes, strongly**. The program combines real AWS practice, a complete team project from design to deployment, mentors who teach how to think, and a strong community. It is rare for students to find all of this in one place. FCAJ has already been recommended to junior students.

### Next step

After the internship, AWS Skill Builder will be used to prepare for the AWS Certified Cloud Practitioner and AWS Certified AI Practitioner certifications, and work will continue on the parts of ContractGuard that are not yet highly available. Sincere thanks go to the FCAJ organizers, the AWS Vietnam mentors, the ContractGuard team and the university for this opportunity.