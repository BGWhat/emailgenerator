# B2B Sequence Advisor

An agent that recommends and ranks B2B outbound sequence strategies based on your desired outcome and prospect profile.

## File structure

- api/generate.js — Serverless function that calls Anthropic's API (your key lives here, server-side only)
- public/index.html — The frontend (form + results UI)
- vercel.json — Tells Vercel how to deploy this project
- package.json
- README.md

## Setup (one-time)

1. Push these files to your GitHub repo.
2. Connect the repo to Vercel: go to vercel.com, "Add New Project," select this repository, click "Deploy."
3. Add your API key: in your Vercel project, go to Settings, then Environment Variables, and add ANTHROPIC_API_KEY with your key from console.anthropic.com. Redeploy after adding it.
4. Visit your live URL, something like your-project.vercel.app.

## How to iterate

1. Edit a file
2. Commit changes
3. Push
4. Vercel redeploys automatically

### Adding a new input field

Edit public/index.html to add the field and collect its value, and api/generate.js to pass it to the model.

### Tuning recommendation quality

All reasoning logic lives in the systemPrompt variable in api/generate.js.