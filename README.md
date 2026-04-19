
Novovu Workshop Core 

Welcome to the central repository for the Novovu Workshop system. This project handles the core logic, resource management, and integration services required to power the workshop ecosystem.

 System Design & Philosophy

This project adheres to a systematic approach to software development. We believe that clear documentation and structured design are the foundation of a stable system.

SDLC Compliance: Every feature goes through analysis, design (flowcharts), implementation, and verification.

Structured Coding: We use strict TypeScript interfaces and Object-Oriented principles to ensure the codebase remains maintainable and review-friendly.

Documentation-First: No feature is implemented without a corresponding technical layout in the /docs directory.

 Getting Started
Prerequisites

Node.js: v18.x or higher

Package Manager: NPM or Yarn

Environment: A .env file based on the provided .env.example

Installation

Clone the repository:

code
Bash
download
content_copy
expand_less
git clone https://github.com/your-username/novovu-workshop-core.git
cd novovu-workshop-core

Install dependencies:

code
Bash
download
content_copy
expand_less
npm install

Build the project:

code
Bash
download
content_copy
expand_less
npm run build
 Verification Plan (Quality Assurance)

To ensure the "great quality of code" required by Novovu standards, we implement a two-tier verification strategy:

1. Unit Testing

Tests individual components and business logic in isolation.

code
Bash
download
content_copy
expand_less
npm run test:unit
2. Integration Testing

Ensures that the workshop components interact correctly with mock database services and APIs.

code
Bash
download
content_copy
expand_less
npm run test:integration
 Engineering Onboarding

As part of our commitment to preparing technical training documents, new engineers should follow this workflow:

Review the Architecture: Read the /docs/architecture.md to understand the system layouts.

Coding Standards: Follow the Airbnb JavaScript Style Guide adapted for TypeScript.

Documentation Workflow:

Identify the use case.

Create a flowchart (using Mermaid.js or Lucidchart).

Submit the design for review before coding begins.

 Troubleshooting & Support

To assist in active troubleshooting and debugging current live systems, we have implemented:

Centralized Logging: All errors are captured with a unique Trace ID.

Health Checks: Use GET /api/v1/health to verify system stability.

Debug Mode: Set LOG_LEVEL=debug in your environment variables for granular system insights.

 Collaboration

We work closely with analysts and designers. If you find a discrepancy between the technical design and the user feedback, please open a Technical Design Issue in the repository for peer review.

Developed for Novovu Workshop.
Systematic. Structured. Stable.