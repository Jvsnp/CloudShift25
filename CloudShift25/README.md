# CloudShift

AI-powered AWS migration planning tool that transforms application analysis and cloud strategy generation.

## Overview

CloudShift analyzes your existing applications and automatically generates AWS migration strategies. Upload your code, get AI-powered recommendations, cost estimates, and step-by-step migration plans.

## Features

- **Intelligent Code Analysis**: Automated dependency mapping and architecture assessment
- **AI-Powered Recommendations**: Smart migration strategies tailored to your applications
- **Cost Optimization**: AWS resource recommendations with pricing estimates
- **Migration Planning**: Step-by-step migration roadmaps
- **Export Reports**: Downloadable migration plans and assessments

## Tech Stack

- **Frontend**: Next.js + Tailwind CSS
- **Backend**: Python FastAPI
- **Database**: Supabase PostgreSQL
- **AI**: OpenAI API / Ollama
- **Deployment**: Vercel (Frontend) + Railway (Backend)

## Getting Started

### Prerequisites
- Node.js 18+
- Python 3.9+
- Git

### Installation

1. Clone the repository
```bash
git clone <repository-url>
cd CloudShift
```

2. Setup Frontend
```bash
cd frontend
npm install
npm run dev
```

3. Setup Backend
```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
```

## Project Structure

```
CloudShift/
├── frontend/          # Next.js application
├── backend/           # FastAPI application
├── docs/             # Documentation
└── README.md
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## License

MIT License