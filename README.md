# Hey, I'm Joseph McCoy

> Software Developer · Python, AWS & DevOps · AI Agent Systems · South Fulton, TN · Open to Remote & Memphis/Nashville/Paducah Area Roles

I spent 15 years running automated control room systems in manufacturing, solo overnight operations, no supervision, meticulous documentation, zero tolerance for downtime. Now I bring that same mindset to software, cloud infrastructure, and AI agent systems. I completed Digital Cloud Training's AWS Cloud & DevOps Bootcamp, I've built 30+ public projects, and I'm working toward a Bachelor of Science in Artificial Intelligence at the University of Advancing Technology (UAT), online, expected May 2028, with a 4.0 GPA.

I'm also a freelance software developer building a production travel app for a private client. That work covers the AWS side (ECS, ECR, Route 53), Terraform, Docker, PostgreSQL, GitHub Actions, and Python.

Python is my strongest language. I also work in Java, Terraform, and Docker, and I lean on AI-assisted engineering to build, review, and test faster without skipping the fundamentals.

---

## 🛠️ What I Work With

**Languages**
Python (Boto3 · FastAPI · Typer · Strawberry GraphQL) · Java · TypeScript · Bash · HCL · Go (learning)

**Cloud**
AWS ECS · ECR · Lambda · S3 · EC2 · RDS · VPC · IAM · Route 53 · CloudFront · API Gateway · SNS · SQS · Auto Scaling · Aurora Serverless · Secrets Manager · Kinesis · Firehose · Glue · Athena · SageMaker · CloudWatch · X-Ray · CloudTrail

**Infrastructure as Code**
Terraform · AWS CloudFormation · AWS SAM · Ansible

**Containers & Orchestration**
Docker · Kubernetes · K3s · Helm · k9s

**DevOps & CI/CD**
GitHub Actions · Git · AWS CodePipeline · AWS CodeDeploy · AWS CLI · Linux (Ubuntu / WSL2) · Nginx · Gunicorn · tmux

**AI / ML & Agent Systems**
Anthropic SDK · Claude Code · FastMCP / MCP Protocol · Amazon Bedrock · SageMaker · Amazon Rekognition · Ollama (local LLMs) · RAG Pipelines · Tool Calling · Agent Loops

**Databases**
PostgreSQL · pgvector · DynamoDB · SQLite

---

## Current Work

**Production travel app for a private client** (freelance, 2026 to present)
I'm the only developer on a production travel app for a private client. I handle the app and the infrastructure behind it: containerized services on AWS ECS with images stored in ECR, infrastructure defined in Terraform, Docker builds, a PostgreSQL database, CI/CD through GitHub Actions, and DNS on AWS Route 53. The code is private, so I'm happy to talk through the architecture in an interview.

---

## Featured Projects

### [fargate-forge](https://github.com/jmac052002/fargate-forge)
**CI/CD Platform on ECS Fargate**
CodePipeline builds and tests a containerized FastAPI app, CodeDeploy runs zero-downtime blue/green deployments to ECS Fargate, WAF protects the load balancer, and CloudWatch handles monitoring. All provisioned with Terraform.
`Terraform` `ECS Fargate` `CodePipeline` `CodeDeploy` `WAF` `Docker`

---

### [kalshi-edge-finder](https://github.com/jmac052002/kalshi-edge-finder)
**Prediction Market Data and Calibration Tools**
Python tools that pull market data from Kalshi's public API, store it in SQLite, check whether prices lined up with real outcomes, and compare prices against sportsbook odds. Includes tests, pre-commit checks, and GitHub Actions. It reads data only and never places orders.
`Python` `REST API` `SQLite` `pytest` `GitHub Actions`

---

### [dispatch](https://github.com/jmac052002/dispatch)
**AI DevOps Triage Assistant**
An AI assistant that takes in alerts, reasons over them with tool calling, and can pull logs or trigger actions like Lambda calls and ECS restarts. Built on the Anthropic SDK with FastAPI, Lambda, Terraform, and MCP.
`Anthropic SDK` `FastAPI` `Lambda` `Terraform` `MCP` `Python`

---

### [mlops-fraud-detection](https://github.com/jmac052002/mlops-fraud-detection)
**End-to-End MLOps Pipeline on AWS**
Full ML lifecycle on AWS: automatic training, evaluation with a performance gate, model deployment, and production monitoring, all defined in Infrastructure as Code.
`SageMaker` `Python` `Jupyter` `IaC` `Model Monitor`

---

### [recall](https://github.com/jmac052002/recall)
**Personal Memory Agent with Two Memory Layers**
A CLI memory agent powered by Claude that keeps context between sessions. It combines keyword search (SQLite full-text search) with meaning-based search (PostgreSQL + pgvector) so it can find both what was said and what it means.
`Python` `Claude` `SQLite` `PostgreSQL` `pgvector` `Docker`

---

### [aws-observability-mcp-tools](https://github.com/jmac052002/aws-observability-mcp-tools)
**FastMCP Server for AWS Observability**
A read-only Model Context Protocol server that gives AI agents structured access to AWS identity, Lambda inventory, recent CloudWatch logs, and load balancer target health. Built with FastMCP and boto3.
`FastMCP` `MCP` `STS` `Lambda` `CloudWatch Logs` `Python`

---

### [rag-chatbot](https://github.com/jmac052002/rag-chatbot)
**RAG Chatbot with Amazon Titan & FAISS**
Retrieval-Augmented Generation pipeline using Amazon Titan Embeddings, FAISS vector search, and S3 for document storage.
`Titan Embeddings` `FAISS` `S3` `Python`

---

### [bedrock-model-compare](https://github.com/jmac052002/bedrock-model-compare)
**Bedrock AI Model Comparison API**
Serverless GraphQL API that compares AI model responses side by side using Amazon Bedrock, Lambda, and DynamoDB.
`GraphQL` `Strawberry` `Lambda` `DynamoDB` `Amazon Bedrock`

---

### [aws-agent-loop](https://github.com/jmac052002/aws-agent-loop)
**Minimal Agent Loop Implementation**
A small, readable AI agent loop with real tool use, built to understand how agentic systems work from the ground up before moving on to bigger projects.
`Anthropic SDK` `Tool Calling` `Python`

---

### [aws-team-project](https://github.com/jmac052002/aws-team-project)
**Multi-Region Active-Active Infrastructure Team Collaboration**
Vue.js application with AWS API Gateway built with bootcamp classmates. My part: Aurora Serverless with Secrets Manager credentials across two AWS regions with automated failover.
`Aurora Serverless` `Secrets Manager` `Multi-Region` `API Gateway`

---

### [devbrain](https://github.com/jmac052002/devbrain)
**Personal Knowledge CLI**
A Typer-based command-line knowledge base backed by SQLite, built for capturing technical notes, commands, and references fast from the terminal.
`Python` `Typer` `SQLite`

---

### [aws-image-pipeline-s3-sns-sqs-lambda](https://github.com/jmac052002/aws-image-pipeline-s3-sns-sqs-lambda)
**Event-Driven Image Processing Pipeline**
Decoupled pipeline using S3 triggers, SNS fan-out, SQS message queuing, and Lambda processing, a common async workload pattern.
`S3` `SNS` `SQS` `Lambda` `Python`

---

### [tf-mini-3tier](https://github.com/jmac052002/tf-mini-3tier)
**Terraform 3-Tier Application**
3-tier AWS architecture (web, app, data) provisioned entirely with Terraform: VPC, subnets, ALB, EC2 Auto Scaling groups, and security groups.
`Terraform` `EC2` `VPC` `ALB` `Auto Scaling` `HCL`

---

### [ansible-local-setup](https://github.com/jmac052002/ansible-local-setup)
**Ansible Automation Stack**
Automated Flask web application deployment using Ansible playbooks, with Gunicorn as the WSGI server and Nginx as the reverse proxy.
`Ansible` `Flask` `Gunicorn` `Nginx` `Jinja`

---

### [tech-job-tracker-k8s](https://github.com/jmac052002/tech-job-tracker-k8s)
**Job Tracker App on Kubernetes**
FastAPI job application tracking service containerized with Docker and deployed on Kubernetes, covering pod management, service exposure, and deployment config.
`FastAPI` `Docker` `Kubernetes` `Python`

---

## 🎓 Education & Training

| Program | Institution | Status |
|---|---|---|
| B.S. in Artificial Intelligence | University of Advancing Technology (UAT), online | 🟢 In Progress, Expected May 2028, 4.0 GPA |
| AWS Cloud & DevOps Bootcamp | Digital Cloud Training | ✅ Completed 2026 |
| Business Administration (about 60 credit hours, transferred to UAT) | University of Phoenix Online | Coursework Completed |
| Google IT Support Fundamentals | Coursera | ✅ Complete |

---

## Open Source Contributions

- **[crossplane-contrib/crossview](https://github.com/crossplane-contrib/crossview)**: PR #219 merged. Changed the release workflow to replace automatic push triggers with a controlled `workflow_dispatch` input.
- **EnvSync K3s**: PR #16 submitted.

---

## A Little About Me

```
Former: Control room operator running fully automated feed mill systems
        solo overnight for 15 years, zero supervision, meticulous documentation

Now:    Building software, cloud infrastructure, and AI agent systems with
        the same discipline and attention to uptime that kept production
        running every night, while working full time and raising two kids

Based:  South Fulton, TN (Tennessee/Kentucky border)

Target: Remote software, cloud, and DevOps roles, or Memphis/Nashville/
        Paducah area in person

Email:  jmac052002@gmail.com
```

---

## Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-joseph--mccoy-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/joseph-mccoy-68a5591b3/)
[![Email](https://img.shields.io/badge/Email-jmac052002%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white)](mailto:jmac052002@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-jmac052002-181717?style=flat&logo=github)](https://github.com/jmac052002)

---

*"Same discipline. Different stack."*
