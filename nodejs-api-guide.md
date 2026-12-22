# How to Integrate AI APIs with Node.js

Node.js is a popular choice for building AI-powered applications. With an OpenAI-compatible API, developers can integrate supported AI models into their projects through a unified interface.

## 1. Install the OpenAI SDK

```bash
npm install openai
```

## 2. Configure Your API Client

Create a file named `index.mjs`:

```javascript
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: process.env.AI_API_KEY,
  baseURL: "https://ftnrouter.com/v1"
});
```

## 3. Send Your First AI Request

```javascript
const response = await client.chat.completions.create({
  model: "YOUR_MODEL_ID",
  messages: [
    {
      role: "user",
      content: "Explain artificial intelligence in simple terms."
    }
  ]
});

console.log(response.choices[0].message.content);
```

## 4. Run Your Application

```bash
node index.mjs
```

Set the `AI_API_KEY` environment variable and replace `YOUR_MODEL_ID` with a supported model ID before running the application.

## 5. Explore AI Application Scenarios

- AI chatbots and virtual assistants
- AI agents and workflow automation
- Intelligent customer support
- Content generation
- Data analysis applications

## Best Practices

- Keep API keys secure.
- Monitor token usage and API costs.
- Implement error handling and retry mechanisms.
- Choose the right model for your application.

For image and video generation models, use the corresponding supported API endpoints.

## Developer Resources

API Platform: https://heapi.link

Happy coding!
