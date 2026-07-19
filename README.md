# MySafar

MySafar is a multi-agent AI travel planner. You type in a travel request — something like "Plan a 7-day Japan trip from Dhaka under 2 lakhs" — and a pipeline of AI agents figures out the flights, finds hotels, drafts an itinerary, and hands you a complete travel plan.

## The multi-agent system

Instead of one model doing everything, MySafar splits the job across four agents, each with a specific role:

**Flight Agent** — Takes your query, figures out the origin and destination airports, and pulls live flight data from AviationStack.

**Hotel Agent** — Searches the web using Tavily to find relevant hotel options at your destination.

**Itinerary Agent** — Reads the flight and hotel results and generates a practical day-by-day itinerary using Groq's LLaMA model.

**Final Agent** — Takes everything and formats it into a clean, structured response — trip summary, flight info, hotel suggestions, itinerary, and an estimated budget.

The agents run in sequence using LangGraph. Each one passes its output to the next through a shared state object.

## Tools and services

- **LangGraph** — for building and running the multi-agent graph
- **Groq (llama-3.3-70b-versatile)** — the LLM powering the itinerary and final response agents
- **AviationStack** — live flight data
- **Tavily** — web search for hotel results
- **PostgreSQL** — stores conversation memory so the agent remembers context across messages in the same session
- **FastAPI** — serves the backend API
- **Docker** — for containerized deployment

## Running it

You need API keys for Groq, AviationStack, and Tavily, and a PostgreSQL database URL.

```bash
pip install -r requirements.txt
python app.py
```

With Docker:

```bash
docker build -t mysafar .
docker run -p 8000:8000 --env-file .env mysafar
```

## License

MIT