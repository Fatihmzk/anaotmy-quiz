# Anatomy Flashcard Quiz — Gemini AI Checker

A small static HTML quiz with one Vercel serverless endpoint. The browser never receives the Gemini API key.

## Project structure

```text
anatomy-ai-quiz/
├── index.html
├── api/
│   └── check-answer.js
└── README.md
```

## 1. Create a Gemini API key

1. Open https://aistudio.google.com/apikey
2. Create an API key.
3. Keep it private. Do not paste it into `index.html` or commit it to GitHub.

## 2. Deploy to Vercel

1. Put these files in a GitHub repository, keeping the `api` folder at the project root.
2. Import the repository into Vercel.
3. In Vercel, open **Project → Settings → Environment Variables**.
4. Add:

   - Name: `GEMINI_API_KEY`
   - Value: your Gemini API key

5. Optional: add `GEMINI_MODEL` with a model ID available to your Google AI Studio project. The default is `gemini-3.5-flash-lite`.
6. Redeploy after adding environment variables.

The static site is served from `index.html`; Vercel automatically exposes `api/check-answer.js` at `/api/check-answer`. No framework or npm dependencies are required.

## 3. Test

Open the deployed website and try:
- Term: `Perineal`
- Answer: `anus and genitalia`

The answer should be evaluated by Gemini based on anatomical meaning, not exact phrase matching.

## Notes

- Clear accepted matches and common anatomical synonyms are checked locally. Uncertain answers use `/api/check-answer`; the server calls Gemini with a five-second timeout and returns structured JSON. The browser caches evaluated question-answer pairs and shares pending requests.
- The API checker runs when hosted on Vercel. Opening `index.html` directly as a `file://` page does not provide `/api/check-answer`.
- If the API is unavailable or not configured, the quiz reports `AI Unavailable — Local Fallback` and leaves uncertain answers uncredited.
- Gemini API usage may be subject to free-tier quotas, rate limits, and pricing. Check your Google AI Studio project limits.
- For a public deployment, consider adding rate limiting if the endpoint will be used by many people.
