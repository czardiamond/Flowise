# SETUP_NOTES.md — Running Flowise (Diamond's plain-English notes)

These notes go with my fork of Flowise. They cover the fastest way to get
Flowise running on your own machine, in plain English. The software's core
is free and open source under the Apache License 2.0 (see `LICENSE.md` in
this repo). Only the optional enterprise folder (SSO and enterprise login
features) is under a separate commercial licence — nothing in these notes
uses it.

## What Flowise is, in one sentence

Flowise lets you build AI chatbots and agents by dragging boxes on a
canvas and connecting them — instead of writing code, and instead of
paying a monthly fee to a hosted chatbot platform.

## What you need

- A computer that stays on while your chatbot is in use (your laptop is
  fine to start)
- Node.js 18 or newer
- An API key for the AI model you want your chatbot to use (for example
  Google Gemini, which has a free tier). Flowise itself is free; the model
  provider may charge for heavy use.

## Fastest test run (no Docker)

```sh
npx flowise start
```

That downloads Flowise and starts it. When it finishes, open:

```
http://localhost:3000
```

## First run — your account

The first screen asks you to create an account (name, email, password).
This account only exists on your own installation — it is not a Flowise
cloud account. After that you land on your chatflows dashboard.

## Your first chatbot in about five minutes

1. Click **Add New** and choose **Chatflow**.
2. From the left panel, add a **ChatGoogleGenerativeAI** node (or the chat
   model of your choice) and an **LLM Chain** node.
3. Create a credential with your model provider's API key and attach it to
   the model node.
4. In the LLM Chain's prompt, tell the bot who it is — for example:
   "You are the customer assistant for my shop. Answer questions about our
   products, prices and delivery, in a friendly tone."
5. Connect the model node to the chain, click **Save**, then open the chat
   bubble in the top-right corner of the canvas and talk to your bot.

## Good to know

- Your chatflows, credentials and chat history are stored locally in a
  small database file on your own machine (SQLite by default).
- API keys you save are stored encrypted in that local database. They
  never leave your machine except to talk to the model provider you chose.
- When you are ready to let customers reach the bot, Flowise can embed it
  on a website as a chat bubble, or expose it through an API — that is the
  part most businesses ask me to set up for them.

## Honest costs

- Flowise itself: free (Apache-2.0 core).
- The AI model behind your bot: priced by the provider you pick. A free
  tier is enough to test and to run a small shop bot.
- Your time, or mine if you would rather I set it up for you.
