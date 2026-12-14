# QueryDash
# ChartMind
Conversational AI Business Intelligence dashboard generator.
ChartMind (QueryDash) is a conversational business intelligence dashboard for exploring tabular data. Ask questions in plain English, and the app converts them into safe, read-only SQLite queries and selects an appropriate chart.
## Setup Instructions
## Features
- Generate chart dashboards from natural-language questions
- Upload CSV files and query them in the browser
- Visualize results as bars, lines, pies, tables, and 15+ other chart types
- Filter unrelated questions before running data analysis
- Preserve query history and restore generated dashboards
- Includes a preloaded Nykaa digital marketing dataset
## Tech stack
- React 18, Vite, Tailwind CSS, Recharts
- Express, SQLite via `better-sqlite3`
- Groq API for SQL and chart generation
- Papa Parse and Multer for CSV uploads
## Prerequisites
- Node.js 20 LTS
- A [Groq API key](https://console.groq.com/)
## Getting started
### 1. Configure the backend
```bash
# 1. Backend
cd backend
cd querydash/backend
npm install
cp .env.example .env  # Add your ANTHROPIC_API_KEY
node seed.js           # Creates and seeds the database
npm run dev            # Starts backend on :3001
cp .env.example .env
```
# 2. Frontend (new terminal)
cd frontend
npm install
npm run dev            # Starts frontend on :5173
Set `GROQ_API_KEY` in `.env`:
# 3. Open http://localhost:5173
```dotenv
GROQ_API_KEY=your_groq_api_key_here
PORT=4143
GROQ_MODEL=llama-3.3-70b-versatile
GROQ_API_URL=https://api.groq.com/openai/v1/chat/completions
```
`GROQ_MODEL` and `GROQ_API_URL` are optional.
See full requirements in the project documentation.
### 2. Seed the database
```bash
npm run seed
```
This creates `querydash.db` from `../data/Nykaa Digital Marketing.csv`.
### 3. Start the backend
```bash
npm run dev
```
The API runs at `http://localhost:4143`.
### 4. Start the frontend
In a second terminal:
```bash
cd querydash/frontend
npm install
npm run dev
```
Open `http://localhost:5173`.
## Usage
Use the chat input to ask about the active dataset, for example:
- "What is total revenue by campaign type?"
- "Show impressions and clicks over time"
- "Compare conversion rates by customer segment"
- "Show the distribution of engagement scores"
You can also upload a CSV. Uploaded tables are available alongside the seeded marketing data.
## API
| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/api/health` | Health check |
| GET | `/api/tables` | List tables and columns |
| POST | `/api/query` | Generate and execute a natural-language query |
| POST | `/api/upload-csv` | Upload and import a CSV table |
| GET | `/api/auto-viz` | Generate charts automatically for a table |
The query endpoint accepts only `SELECT` statements. It does not execute write or schema-changing SQL.
