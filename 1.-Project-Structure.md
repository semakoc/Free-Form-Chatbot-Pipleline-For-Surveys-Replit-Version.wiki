## 📂 Project Structure
**Most users only need to interact with backend.py and frontend.html. The other files support setup and logging.**

### Project Overview

The implementation demonstrates a chatbot data pipeline originally developed for *Moral Reasoning with AI Chatbots in Naturalistic Conversation: Choices, Perceptions, and Value Alignment*,  presented in the poster session an Feburary 28, 2026 at the SPSP 2026 Annual Convention in Chicago, IL. Project-specific settings were removed to make the example more accessible and broadly applicable.

In this project, participants completed a three-part online survey in which their responses in the **Part One** determined a `stimuli` variable that was incorporated into the contextual prompt for a subsequent human–AI interaction. In **Part Two**, Participants engaged with an AI chatbot in a naturalistic, free-form conversation, triggered automatically, through the survey platform interface. In **Part Three**, participants answered post-chat questions to conclude the study.

Survey metadata, including `participant_id` and `response_id`, were recorded as part of the chat log and saved to a `chatlog.csv` file, ensuring that each conversation could be reliably linked to the corresponding participant’s survey responses.

**Columns Logged in Chatlog.csv:**
`timestamp` | `model` | `participant_id` | `response_id` | `stimuli` | `system_prompt`| |`user_input` | `bot_reply`

### Project files:

`backend.py`
- What it does: Runs the chatbot logic and communicates with the OpenAI API.
- Used where: Uploaded to Replit.
- Notes: This is the main file that Replit runs when you click “Run.”

`frontend.html`
- What it does: Displays the chat interface that participants interact with.
- Used where: Uploaded to Replit and embedded into Qualtrics using an iframe.
- Notes: This file controls the layout and appearance of the chatbot.

`chatlog.csv`
- What it does: Stores all chatbot conversations.
- Used where: Automatically generated in Replit.
- Notes: You do not upload this file. It appears after the chatbot runs.

`requirements.txt`
- What it does: Lists the Python packages required to run the chatbot.
- Used where: Uploaded to Replit.
- Notes: Replit automatically installs these packages when the project runs.

`.replit`
- What it does: Tells Replit how to start the app.
- Used where: Uploaded to Replit.
- Notes: This file specifies which Python file to run.

`Example_Survey.qsf`
- What it does: Example Quatrics file can be imported directly
- Used where: illustration on the final product
- Notes: The web app connection to the data pipeline may be down at the time you see it 

### 🛠 Tech Stack

| Component | Technology |
| :--- | :--- |
| **Frontend** | HTML, CSS, JavaScript (`frontend.html`) |
| **Backend** | Python + Flask (`backend.py`) |
| **Model** | OpenAI `gpt-4o-mini` |

RepLit
| **Storage** | Local CSV logging (inside Replit) |

| **Hosting** | Replit (Free tier supported) |

AWS
| **Storage** | S3 |

| **Hosting** | EC2 |
