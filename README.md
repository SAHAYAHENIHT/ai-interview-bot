# PrepWise: AI Interview Practice

A web app for practising job interviews by voice. You choose a role and tech stack, talk to an AI interviewer, and get written feedback with scores.

Built with **Next.js 15, TypeScript, Firebase, Vapi and Gemini**. I built it while following the JavaScript Mastery PrepWise tutorial.

**Live site:** https://ai-interview-bot-five.vercel.app

## How it works

1. Firebase Authentication signs the user in, and the server keeps a session cookie.
2. Gemini writes interview questions for the chosen role, level and tech stack.
3. Vapi runs the voice conversation.
4. Gemini reads the transcript and scores the answers. Firestore stores the result.

## Run it

You need Node.js 18.18 or newer, a Firebase project, a Vapi account and a Gemini API key.

```bash
git clone https://github.com/SAHAYAHENIHT/ai-interview-bot.git
cd ai-interview-bot
npm install
npm run dev
```

Create `.env.local` first:

```env
FIREBASE_PROJECT_ID=
FIREBASE_CLIENT_EMAIL=
FIREBASE_PRIVATE_KEY=
NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_VAPI_WEB_TOKEN=
NEXT_PUBLIC_VAPI_WORKFLOW_ID=
GOOGLE_GENERATIVE_AI_API_KEY=
```
