# ChartMind
ChartMind is a conversational business intelligence dashboard that turns natural-language questions into read-only SQLite queries and visualizations.
## Features
- Natural-language data analysis powered by Groq
- 15+ chart types including bar, line, pie, scatter, funnel, heatmap, and waterfall
- CSV upload and automatic table import
- Automatic dashboard creation for active datasets
- Query history and generated-chart management
- Included Nykaa digital marketing dataset
## Tech stack
- React, Vite, Tailwind CSS, Recharts
- Express
- SQLite with `better-sqlite3`
- Groq API
- Papa Parse
## Prerequisites
- Node.js 20 LTS
- A Groq API key
## Quick start
Configure and start the backend:
```bash
cd querydash/backend
npm install
cp .env.example .env
npm run seed
npm run dev
```
Set `GROQ_API_KEY` in `querydash/backend/.env`:
```dotenv
GROQ_API_KEY=your_groq_api_key_here
PORT=4143
GROQ_MODEL=llama-3.3-70b-versatile
GROQ_API_URL=https://api.groq.com/openai/v1/chat/completions
```
In a second terminal, start the frontend:
```bash
cd querydash/frontend
npm install
npm run dev
```
Open `http://localhost:5173`.
## Example queries
- "What is total revenue by campaign type?"
- "Show impressions and clicks over time"
- "Compare conversion rates by customer segment"
- "Show the distribution of engagement scores"
## API overview
| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/api/health` | Health check |
| GET | `/api/tables` | List tables and columns |
| POST | `/api/query` | Generate and execute a natural-language query |
| POST | `/api/upload-csv` | Upload and import a CSV |
| GET | `/api/auto-viz` | Generate charts for a table |
The query endpoint accepts only `SELECT` statements.
