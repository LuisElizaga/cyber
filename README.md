# Cybersecurity Analyzer

A web application for analyzing Python code for security vulnerabilities using AI-powered analysis with OpenAI and Semgrep MCP server.

## Overview

Cybersecurity Analyzer is a full-stack application designed to identify and report security issues in Python code. It combines the power of OpenAI's language models with Semgrep's static analysis capabilities to provide comprehensive vulnerability detection and remediation recommendations.

## Key Features

- **AI-Powered Analysis**: Leverages OpenAI's latest models for intelligent code analysis
- **Semgrep Integration**: Uses Semgrep MCP server for static security scanning
- **Full-Stack Architecture**: Modern frontend with Next.js and robust FastAPI backend
- **Cloud-Ready**: Deployable to Azure Container Apps, Google Cloud Run, and local environments
- **Infrastructure as Code**: Terraform configuration for reproducible deployments

## Architecture

### Frontend
- **Framework**: Next.js (React) with TypeScript
- **Styling**: Tailwind CSS
- **Features**: Interactive code analysis interface with real-time results

### Backend
- **Framework**: FastAPI with Python 3.12
- **Analysis Engine**: OpenAI Agents SDK with Semgrep MCP server
- **Database**: SQLite for local configuration

## Getting Started

### Prerequisites
- Node.js 18+
- Python 3.12+
- OpenAI API Key
- Semgrep App Token

### Local Development

```bash
# Backend
cd backend
uv run server.py

# Frontend (in separate terminal)
cd frontend
npm run dev
```

### Docker Deployment

```bash
docker build -t cyber-analyzer .
docker run --rm -d --name cyber-analyzer -p 8000:8000 --env-file .env cyber-analyzer
```

## Environment Variables

Create a `.env` file in the project root:

```
OPENAI_API_KEY=your-api-key
SEMGREP_APP_TOKEN=your-semgrep-token
```

## Cloud Deployment

See the `terraform/` directory for Azure and GCP deployment configurations.

---

This project was originally created by Ed Donner as an educational tool for cloud deployment and security analysis.