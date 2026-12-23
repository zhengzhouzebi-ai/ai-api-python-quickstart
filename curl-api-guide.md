# How to Use cURL to Call an AI API

cURL is a lightweight command-line tool that allows developers to send HTTP requests and test AI APIs without installing a programming SDK.

This guide demonstrates how to send a request to an OpenAI-compatible chat completions endpoint.

## 1. Check Your cURL Installation

```bash
curl --version
```

## 2. Configure Your API Key

Set your API key as an environment variable.

```bash
export AI_API_KEY="YOUR_API_KEY"
```

Never expose your actual API key in public repositories.

## 3. Send Your First API Request

```bash
curl https://ftnrouter.com/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $AI_API_KEY" \
  -d '{
    "model": "YOUR_MODEL_ID",
    "messages": [
      {
        "role": "user",
        "content": "Explain AI APIs in simple terms."
      }
    ]
  }'
```

Replace `YOUR_MODEL_ID` with a supported chat model ID.

The examples above use Bash syntax.

## 4. Understand the API Response

A typical successful chat completion response contains:

- Model information
- Generated text
- Completion status
- Token usage, when provided

## 5. Common API Errors

| Status Code | Possible Cause |
|---|---|
| 400 | Invalid request parameters |
| 401 | Missing or invalid API key |
| 403 | Insufficient permissions |
| 429 | Rate limit or quota exceeded |
| 500 | Internal server error |

Check the API response and provider documentation to identify the exact cause.

## Best Practices

- Store API keys securely.
- Verify model IDs before sending requests.
- Monitor API usage and costs.
- Handle request failures appropriately.
- Use exponential backoff for retryable rate-limit errors.

## Developer Resources

- [Python Integration Guide](./README.md)
- [Node.js Integration Guide](./nodejs-api-guide.md)
- [AI API Platform](https://heapi.link?utm_source=github&utm_medium=referral)

Happy coding!
