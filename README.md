# Pause Check

A calm, accessible scam-safety website built for the PromptWars x Quad Bengaluru "Fraud Shield" challenge.

## Problem
Scams reach people through urgent calls and messages, including cloned voices of relatives. Frightened, rushed people (often older adults or first-time smartphone users) need help in the moment.

## Stage and focus
The **hook** stage, with a deep focus on the **family emergency / cloned voice** scam:
- Paste a message and get a plain-language result: high risk, potential risk, or no clear warning signs.
- A one-step-per-screen "I'm on a call right now" guide, with no timer.
- A family-emergency guide and a "family safe word" tip.
- Share buttons so the user can show a trusted person, because scams rely on secrecy.

## How it works
A rules engine in the browser plus a Gemini call made through a small serverless function (`api/analyse.js`). The API key and model name are Vercel environment variables (`GEMINI_API_KEY`, `GEMINI_MODEL`), never in the code. Pasted text is treated as untrusted data, the reply must be JSON and is validated, and the AI can only raise the risk, never lower the rules result. If the AI is unavailable the page falls back to rules and says so. The rules engine looks for signals (requests for OTP/PIN, urgency, secrecy, UPI/money requests, digital-arrest language, remote-access apps, fake KYC, courier and job scams, risky links). The score is the sum of weighted signals and is shown as an *estimated risk score*, not a probability. Serious signals set a minimum score, so a message asking for an OTP can never read as low risk. Links are only analysed as text and are never opened.

## Limitations (honest)
- AI and rules can both miss new scam wording or be wrong.
- Text is sent to Google's Gemini service; the privacy note on the page says so.
- Audio, image and video analysis are not implemented. The page says so.
- English only for now.
- Helpline details should be checked against official sites before relying on them.

## Roadmap
- Hindi and Kannada
- Screenshot reading

## Run it
Open `index.html` for the rules-only version. The AI call needs the Vercel function.

## Deploy (Vercel)
Import the repo on Vercel, add `GEMINI_API_KEY` and `GEMINI_MODEL` under Settings > Environment Variables, then redeploy.
