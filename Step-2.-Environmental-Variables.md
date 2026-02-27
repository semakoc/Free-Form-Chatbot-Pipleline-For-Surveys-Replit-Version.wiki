## Step 2: Environmental Variables
### 🔑 Environment Variables (Required)

For the workshop only you can use the OpenAI API Key 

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


This project requires an OpenAI API key to run. The API key allows the chatbot to send messages to the OpenAI model.

### How to Get an OpenAI API Key
1. Go to the OpenAI API keys page:
https://platform.openai.com/settings/organization/api-keys
2. Sign in using an OpenAI account or create one using your Google account.
3. Create a new API key and copy it.
Important:
This API key is not the same as your ChatGPT login. Having access to ChatGPT does not automatically give you an API key.
Note:
No credit card is required to create an API key for basic usage, but you may get a 429 error code for exceeding current data. 

### Adding the API key in Replit
1. Go to the Replit sidebar (left side of the workspace).
2. Click **Tools** (if needed) and select **Secrets** (Lock icon).
3. Add the following secrets:

| Key | Value |
| :--- | :--- |
| `OPENAI_API_KEY` | **(Required)** Paste your OpenAI API key here. |
| `OPENAI_MODEL` | **(Optional)** `gpt-4o-mini` (Defaults to this if omitted). |

> **Security Note:** These values are injected securely at runtime and are never exposed in the code or committed to GitHub.
