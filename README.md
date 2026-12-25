# 🌤️ Weather Agent

A conversational weather assistant built with **LangChain/LangGraph** and **Google Gemini**.
The agent understands natural-language questions in Turkish, calls a live weather API through
**tool calling**, and answers with current conditions and a 3-day forecast.

## ✨ Features
- Natural-language weather questions (e.g. *"Yarın İstanbul'da hava nasıl?"*)
- Live data from the free [Open-Meteo](https://open-meteo.com/) API (no API key needed)
- Current temperature, weather condition and wind speed, plus a 3-day forecast
  (min/max temperature, precipitation probability)
- Conversation memory: follow-up questions keep their context
- Guardrails defined in the system prompt

## 🛠️ Tech Stack
| Component | Tool |
|---|---|
| Language | Python |
| Agent framework | LangChain `create_agent` (built on LangGraph) |
| LLM | Google Gemini (`gemini-flash-lite-latest`) |
| Weather data | Open-Meteo Geocoding & Forecast APIs |
| Memory | LangGraph `InMemorySaver` |
| Environment | Google Colab |

## ⚙️ How It Works
```mermaid
flowchart LR
    A[User question] --> B[Gemini agent]
    B -->|needs weather data| C[hava_durumu_getir tool]
    C --> D[Open-Meteo Geocoding<br/>city → coordinates]
    D --> E[Open-Meteo Forecast<br/>current + 3 days]
    E --> B
    B --> F[Short answer in Turkish]
```

1. The user asks a question in natural language.
2. The LLM decides whether it needs weather data and extracts the city name.
3. The `hava_durumu_getir` tool converts the city to coordinates and fetches the forecast.
4. The LLM turns the raw data into a short, friendly answer.

## 🛡️ Guardrails
- Answers **only weather-related** questions
- **Never guesses** weather data; it always uses the tool
- Asks for the city if the user doesn't mention one
- Answers in Turkish, in at most 3 sentences
- Low temperature (`0.2`) for consistent tool selection
- Returns a clear message if the city cannot be found

## 🚀 How to Run
1. Open `weather_agent.ipynb` in [Google Colab](https://colab.research.google.com/).
2. Get a free Gemini API key from [Google AI Studio](https://aistudio.google.com/).
3. In Colab, open the 🔑 **Secrets** panel and add your key as `GEMINI_KEY`.
4. Run all cells (**Runtime → Run all**).

> ⚠️ Never paste your API key directly into the notebook.

## 💬 Example
**User:** Yarın İstanbul'da hava nasıl?

**Agent:** _(add a real answer from your run here)_

## 🔭 Future Improvements
- Evaluation set to measure tool-calling accuracy
- Serve the agent as an API with FastAPI and Docker
- Add a second tool (e.g. air quality or weather alerts)
