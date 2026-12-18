<a href="mailto:michael.osakoh@gmail.com?subject=Project%20enquiry">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
  <img alt="Lead software engineer. AI platforms that read documents and cite every value. Sole builder from data model to production on Django, React, AWS and Kubernetes. Based in Canada, remote. Open to roles and contracts." src="./assets/hero-light.svg" width="100%">
</picture>
</a>

<p align="center">
  <a href="mailto:michael.osakoh@gmail.com?subject=Project%20enquiry"><img alt="Email me about a project" src="https://img.shields.io/badge/Email%20me%20about%20a%20project-2A5A8C?style=for-the-badge&logo=maildotru&logoColor=white"></a>
  <a href="https://osakoh.github.io/"><img alt="View my portfolio" src="https://img.shields.io/badge/View-My%20portfolio-16324F?style=for-the-badge&logo=googlechrome&logoColor=white"></a>
  <img alt="Based in Canada, remote" src="https://img.shields.io/badge/Based%20in-Canada%2C%20remote-16324F?style=for-the-badge&logo=googleearth&logoColor=white">
  <img alt="Open to roles and contracts" src="https://img.shields.io/badge/Open%20to-Roles%20%26%20contracts-5B6169?style=for-the-badge">
</p>

**I'm Michael Osarodion, a lead software engineer.** I build AI platforms that read documents, cite the source of every value and leave the final call to a person. I build them alone from the data model to production and hand them over working and documented. I also built AWS security tooling for a security team.

## What I can do for your team

| Skill | What you get |
|---|---|
| AI and LLM engineering | RAG with cited answers, agents on LangGraph and MCP, document extraction and OCR, answer-quality tests in CI, a backup model provider and a spending cap |
| Backend and APIs | REST APIs in Django, FastAPI, Flask or Node.js, multi-tenant data kept apart, queues and workers on Celery and RabbitMQ, PostgreSQL tuned for speed |
| Frontend and mobile | React, Next.js and Angular apps in TypeScript, real-time screens, shared design-system components, React Native for mobile |
| Cloud and DevOps | AWS and Terraform, Docker and Kubernetes with Argo CD, CI/CD on GitHub Actions or GitLab, releases that roll back on their own, logs and metrics in one place |
| Security | Audit logs, role-based access, emergency shutdown controls, a person signing off anything the AI reads |
| Data | Pipelines on Snowflake, dbt, Airflow and Kafka, analysis in pandas |
| Leading and writing | I lead a build alone or inside a team, run meetings with security teams and clients, and write the design documents, runbooks and guides your team works from |

## Results

| Result | How |
|---|---|
| Invoice reading 3.6x faster | I rebuilt extraction: from over 90 seconds per invoice to under 25 |
| AI answers 40% cheaper | I measured search changes that also made answers more accurate |
| About $13 a month for 100,000 invoices | I worked out the hosting cost from measured use |
| PDF reading 28% faster | I benchmarked four readers on real documents, same accuracy |
| A live learning platform moved from Python 2 to 3 | I moved Django and Celery code bases with the full test suite running throughout |
| Certified | AWS Cloud Practitioner, CKAD (Kubernetes), SnowPro Core (Snowflake) |

## Selected work

### AI building safety compliance platform
I built a multi-tenant platform where each organization sees only its own buildings. It sorts uploaded safety documents by kind and reads them into fields. Every value shows its page, its quote and a High, Medium or Low confidence band, and a person confirms it before it counts. I was the sole engineer and handed it over with full documentation.<br>
<sub>Django · PostgreSQL · Celery · Next.js · Docker · <a href="https://www.twine.net/mokoh/c21aap0/multi-tenant-building-safety-platform-ai-extraction-with-human-review">Technical write-up</a></sub>

### AI invoice processing platform
It reads PDFs and phone photos from any supplier into the format a tax law change set for finance systems, with no template per supplier. It runs three checks on every invoice, sends doubtful ones to a person, and switches AI provider when one goes down.<br>
<sub>Django REST Framework · Celery · RabbitMQ · React · AWS · Terraform · <a href="https://www.twine.net/mokoh/c1yzia0/invoice-processing-api-reading-documents-into-finance-systems">Technical write-up</a></sub>

### Multi-tenant AI assistant for teams
People ask a question and get an answer from their team's documents, with the source quoted beside every claim. A quality gate in CI blocks any change that makes answers worse. An AI agent drafts document fixes and waits for a person to approve them. The database keeps each team's data apart, and each team has a monthly spending limit.<br>
<sub>FastAPI · PostgreSQL with pgvector · LangGraph · MCP · Next.js · TypeScript · <a href="https://www.twine.net/mokoh/c222cb0/rag-document-assistant-with-llm-agents-cited-answers-controlled-cost-nextjs-typescript-python">Technical write-up</a></sub>

### Compliance report platform for fire engineers
Engineers fill in one form and get the finished Word report back after review and approval by role. I rebuilt the template after their first demo, fixed a slowing dashboard (N+1 queries, missing indexes) and wrote the user guides.<br>
<sub>Django · PostgreSQL · Celery · python-docx · Terraform · <a href="https://www.twine.net/mokoh/c1yzib0/enterprise-document-management-and-compliance-platform">Technical write-up</a></sub>

### Emergency kill switch for an analytics platform
One message cuts the platform off the network, and one message restores every rule it removed. It runs in dry-run mode until someone switches that off. I wrote the design documents and the test-run report the security team holds.<br>
<sub>AWS Lambda · SNS · DynamoDB · Terraform</sub>

### Zero-downtime releases with automatic rollback
Blue-green releases with canary traffic shifting roll a failed release back on their own. I built every environment from the same shared Terraform modules, with no manual step from merge to production.<br>
<sub>ECS · CodeDeploy · ECR · EventBridge · GitHub Actions</sub>

### Secure cloud desktops, GPU included
I set up one audited security log for every desktop and led a weekly meeting with the security team. We split a bulky desktop image into a lean base you patch once, and I built and deployed the Nvidia GPU desktop.<br>
<sub>Kubernetes · Argo CD · Istio · Fluentd · Prometheus · Grafana</sub>

### Central government data platform and a financial advisors' platform
Staff configure datasets in a step-by-step form that saves as they go, and approved changes reach other systems automatically. For financial advisors, I built Angular micro-frontends with design-system components that work in any framework.<br>
<sub>Flask · FastAPI · Angular · TypeScript · Stencil · Node.js</sub>

### Real-time collaboration, AR and streaming
A task board shows every change in every open browser at once, and two people editing one task never overwrite each other. An AR app checks your furniture fits a rental before you move (pre-release). A developer networking platform pulls in each person's GitHub repositories.<br>
<sub>TypeScript · Hono · React · PostgreSQL · React Native · MongoDB · <a href="https://www.twine.net/mokoh/c1z7jo0/developer-networking-platform">Networking platform write-up</a></sub>

<sub>I keep client names and code private, and I'll walk you through any of these on a call.</sub>

## What a client said

<p align="center"><img src="./assets/recommendation.png" alt="A written recommendation from a client" width="720"></p>

## How a typical platform fits together

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/architecture-dark.svg">
  <img alt="C4 container diagram. Your customer uses the web app built in Next.js and React. It talks to a Django REST API holding the rules and permissions. The API reads and writes a PostgreSQL database that keeps each customer apart, and queues heavy work in Redis or RabbitMQ. Celery workers pick the work up, ask an external AI provider to read documents, with a backup ready, and save the results back to the database." src="./assets/architecture-light.svg" width="100%">
</picture>

Your customer never waits on slow work. The API answers at once, workers do the heavy reading in the background, and a second AI provider takes over if the first goes down.

<details>
<summary><b>For developers checking my thinking</b></summary>

<br>

| What I chose | What you get |
|---|---|
| Keep what the AI read apart from what a person typed | The next automatic read never wipes out a hand correction |
| Let fixed rules decide, and let AI only read | The same document always gets the same answer, and anyone can see why |
| Pattern matching for easy fields, a full-page read for the rest | Reading time fell from over 90 seconds to under 25 |
| Hosting costs from real usage | You know the cost of your busiest day before you sign up |
| Upgrade in small steps, risky parts first | The business keeps running, and every break shows up at once |
| Save long forms one step at a time | People who get interrupted never lose what they typed |

</details>

## Working with me

I join a team as a senior or lead engineer, or take a build from a blank page to production alone. I ask the awkward questions first and ship something you can try every week. Every rule gets a test, and your team gets the guides to run it without me.

## Tools I use every day

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=py%2Cdjango%2Cfastapi%2Cflask%2Cnodejs%2Creact%2Cnextjs%2Cts%2Ctailwind%2Cangular&theme=dark">
    <img alt="Python, Django, FastAPI, Flask, Node.js, React, Next.js, TypeScript, Tailwind CSS, Angular" src="https://skillicons.dev/icons?i=py,django,fastapi,flask,nodejs,react,nextjs,ts,tailwind,angular&theme=light">
  </picture>
  <br>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=postgres%2Cmysql%2Cmongodb%2Credis%2Crabbitmq%2Caws%2Cdocker%2Ckubernetes%2Cterraform%2Cgithubactions%2Clinux&theme=dark">
    <img alt="PostgreSQL, MySQL, MongoDB, Redis, RabbitMQ, AWS, Docker, Kubernetes, Terraform, GitHub Actions, Linux" src="https://skillicons.dev/icons?i=postgres,mysql,mongodb,redis,rabbitmq,aws,docker,kubernetes,terraform,githubactions,linux&theme=light">
  </picture>
</p>

<p align="center"><sub>Plus Celery, LangGraph, MCP, pgvector, OCR and AI models from several providers, with a backup ready if one goes down.</sub></p>

## Get in touch

Send two lines: what's slowing you down, and when you need it fixed. I'll reply with a straight answer.

<a href="mailto:michael.osakoh@gmail.com?subject=Project%20enquiry"><img alt="Email me about a project" src="https://img.shields.io/badge/Email%20me-michael.osakoh%40gmail.com-2A5A8C?style=for-the-badge&logo=maildotru&logoColor=white"></a>

<p align="center"><sub>© 2026 Lumemic Labs. All rights reserved. This page is not open source. Its words, images and diagrams may not be copied or reused without written permission. See <a href="./LICENSE">LICENSE</a>.</sub></p>
