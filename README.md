# Getting Started with AI APIs: A Simple Python Integration Guide

Integrating AI models into your application doesn't have to be complicated. With an OpenAI-compatible API, developers can access supported language models through a consistent interface.

## 1. Install the SDK

```bash
pip install openai
```

## 2. Configure Your API Client

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["AI_API_KEY"],
    base_url="https://ftnrouter.com/v1"
)
```

## 3. Send Your First Request

```python
response = client.chat.completions.create(
    model="YOUR_MODEL_ID",
    messages=[
        {
            "role": "user",
            "content": "Explain AI APIs in simple terms."
        }
    ]
)

print(response.choices[0].message.content)
```

## 4. Explore More AI Applications

- AI-powered chatbots
- AI agents and automation
- Content generation
- Data analysis
- Intelligent business workflows

For image and video generation models, such as Seedance and Wan, refer to their corresponding API documentation and supported endpoints.

## Best Practices

- Store API keys in environment variables.
- Monitor token usage and API costs.
- Handle rate limits and request failures.
- Select models based on your application requirements.

Replace `YOUR_MODEL_ID` with a supported model ID before running the example.

Happy coding!
