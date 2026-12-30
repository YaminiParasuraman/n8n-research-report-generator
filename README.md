# Automated Multi-Source Research Report Generator using n8n

## Project Overview
An automated research report generation workflow built using n8n that collects information from multiple sources, processes the results, generates structured PDF reports, and delivers them through email.

## Workflow Architecture
The workflow integrates three research sources:

- **Crossref API:** Academic publication discovery.
- **Tavily API:** Web research and information retrieval.
- **arXiv API:** Scientific research paper discovery.

The collected information is processed using JavaScript and transformed into an HTML research report, converted into PDF, and automatically delivered through Gmail.

## Key Features
- Multi-source research automation.
- Parallel API integrations.
- Automated data processing.
- Dynamic HTML report generation.
- HTML-to-PDF conversion.
- Automated Gmail delivery.

## Technologies Used
- n8n
- JavaScript
- Crossref API
- Tavily API
- arXiv API
- HTML
- Gmail Integration

## How to Use
1. Import the JSON workflow into your n8n instance.
2. Configure the required API credentials.
3. Configure Gmail authentication.
4. Execute the workflow using the form trigger.
5. Receive the generated research report through email.

**Note:** API credentials must be configured separately in n8n. They are not included in this repository.
