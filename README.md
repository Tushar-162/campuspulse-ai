<img width="476" height="509" alt="image" src="https://github.com/user-attachments/assets/7878417b-e727-4ef7-95d8-b608d533de40" /># campuspulse-ai
AI-powered campus notice and deadline management platform built using AWS serverless architecture for AWS CodeQuest 2026.


# CampusPulse AI

### Never Miss What Matters.

AWS CodeQuest 2026 | KIIT University
Track 2: Notice Radar

## Problem Statement

Students miss important deadlines, examination updates,
room changes and event announcements because information
is scattered across multiple platforms.

## Our Solution

CampusPulse AI is an intelligent campus notice management
platform that converts unstructured notices into actionable
information using AWS serverless architecture.

## Planned Features

- AI-powered notice analysis
- Automatic deadline and venue extraction
- Personalized student dashboard
- Intelligent notice change detection
- Smart deadline countdowns
- Automated reminders
- Human verification and approval
- Notice acknowledgement tracking

## Proposed Technology Stack

Frontend:
- React.js
- Vite
- Tailwind CSS

AWS Backend:
- Amazon Bedrock
- AWS Lambda
- Amazon API Gateway
- Amazon DynamoDB
- Amazon S3
- Amazon EventBridge Scheduler
- Amazon SNS
- AWS Amplify

## Proposed Architecture

```mermaid
flowchart TD
    A[Student / Admin] --> B[AWS Amplify]
    B --> C[API Gateway]
    C --> D[AWS Lambda]
    D --> E[Amazon Bedrock]
    D --> F[DynamoDB]
    D --> G[Amazon S3]
    D --> H[EventBridge Scheduler]
    H --> I[Reminder Lambda]
    I --> J[Amazon SNS]
```

## Security

- Human approval before publishing AI-generated notices
- Fictional sample data for demonstration
- No credentials or environment secrets in GitHub

## Project Status

Under active development for AWS CodeQuest 2026.
