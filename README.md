# Government Scheme Explainer

An AI web app that explains government schemes and notices in simple Marathi, Hindi or English, checks eligibility, and reads the answer aloud.

**Live demo:** https://scheme-explainer.onrender.com
(Free hosting: the first load can take about 50 seconds if the server was idle.)

> Independent student project. This is not an official government website.

## The problem
Many citizens, especially farmers and first-time applicants, find scheme notices hard to understand because they are written in complex English. As a result, people miss schemes they are eligible for.

## What it does
- **Explain:** paste a scheme or notice and get a simple summary in Marathi, Hindi or English (what it is, who is eligible, benefits, documents, how to apply).
- **Eligibility check:** the AI makes 4 yes/no questions from the scheme's own rules, then gives a decision with reasons.
- **Voice:** a Listen button reads the answer aloud using the browser's speech synthesis.
- **Grounded answers:** the AI is told to use only the pasted text and to say "Not mentioned in the text" otherwise.
- **Backup models:** if one Gemini model is busy or out of quota, the server tries the next one.

## Tech stack
- Node.js (plain HTTP server), HTML, CSS, JavaScript
- Google Gemini API (with fallback models)
- Browser Web Speech API (text to speech)
- Hosted on Render

## Run locally
1. Install Node.js 20 or newer.
2. Create a `.env` file with: `GEMINI_API_KEY=your_key`
3. Run: `node --env-file=.env server.js`
4. Open http://localhost:3000

## Limitations
- Works on text you paste (no PDF or photo upload yet).
- Marathi voice depends on the device; if it is missing, a Hindi voice is used.
- AI can make mistakes. Always confirm details on the official website.
- Free Gemini quota is limited, so answers may stop when the daily limit is reached.

## Credits
Built for the IDEA//FORGE online hackathon (Track 1: Civic Pulse). Uses the Gemini API. I used AI assistants (ChatGPT and Claude) to help write and debug the code.
