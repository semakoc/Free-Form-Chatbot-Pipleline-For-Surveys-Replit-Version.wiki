## Step 3: Embedding in Qualtrics
### 🧩 Embedding in Qualtrics

You can embed the chatbot in a Qualtrics survey using an iframe. Qualtrics will display the chatbot, while the chatbot itself runs on Replit.

To connect survey metadata (like participant ID and response ID) to your chat logs, Qualtrics passes values into the chatbot through the iframe URL.

### Step 3.1: Put the stimuli text in a question
The chatbot can also receive a stimuli through the URL parameter `stimuli`.
1. Add a question that contains the stimuli content (many people use Descriptive Text).
2. This “stimuli question” should appear before the chatbot question, so participants see the stimuli first.

Important: Qualtrics will assign that stimuli question an internal ID like QID116. You will use that ID in the iframe code.

### Step 3.2: Find the stimuli question ID (the “QID”)
You need the Qualtrics Question ID for the question that contains the stimuli text.
Common ways to find it:
* In the survey editor, click the stimuli question and look for its question ID (often visible in the question settings or the browser address bar URL).
* Use Qualtrics’ preview link and inspect the page source for QID### (more technical).

Once you find it, you will replace QID116 in the example code with your stimuli question’s actual ID.

### Step 3.3: Create the Qualtrics fields (particpant_id and response_id)
Qualtrics needs values to send into the chatbot. The simplest way is to use Embedded Data.

1. In Qualtrics, open your survey.
2. Go to Survey Flow.
3. Click Add a New Element Here → choose Embedded Data.
4. Add these fields (exact names recommended):
   * `participant_id` = For the purposes of the survey, leave blank
   * `response_id` = ResponseId (reserved variable set by Qualtrics).
   * `stimuli` = Piped responses from the your stimuli question

If you are using an external recruitment service (i.e., Prolific), each participant's unique identifier (i.e., their PID) will be sent to Qualtrics using a URL query string. (If you look in an url and see this pattern -- ?term=value -- that is a URL query string). For the purposes of the demo, leave this blank. In your own research, you will want to change `participant_id` to match the query string set by your recruitment platform (i.e., Prolific uses PROLIFIC_PID). Make sure to match the capitalization, as case matters with Python. You must change the following line of code in frontend.html to match the new URL query string (i.e., following the example with Prolific, you would change the string in the get method to: urlParams.get("PROLIFIC_ID")).

<img width="1204" height="56" alt="image" src="https://github.com/user-attachments/assets/3e9b9b40-1a33-499b-8629-d9359955b08a"/>

5. Click Apply Flow.

Notes:
   * If you do not have a participant ID source, you can still run the chatbot using only response_id.
   * The field names matter because the chatbot expects these parameter names.

### Step 3.4: Get your Replit URL (what the iframe points to)
Your iframe must point to the public web URL of your running Replit app.
1. Open your Replit project.
2. Click **Run**.
3. Veiw the running chatbot in the "Preveiw" tab on Replit, found on the top toolbar. Find the “open in new tab” option (or copy the URL from the webview) in the top right corner.
4. The URL will look like: `https://your-repl-name.username.repl.co`
You will paste this URL into the iframe src.

Important: The iframe points to the Replit app URL, not to filenames like `frontend.html` or `backend.py`.

### Step 3.5: Add the iframe question in Qualtrics
1. Add a Descriptive Text question where you want the chatbot to appear.
2. Click the text box → Rich Content Editor.
3. Switch to HTML View (the <> icon).
4. Paste the iframe code below.

```html
<iframe
  src="[insert URL]?participant_id=${e://Field/participant_id}&response_id=${e://Field/ResponseID}&stimuli=${q://[INSERT QID]/ChoiceGroup/SelectedChoices}"
  width="100%"
  height="700"
  style="border:1px solid #ccc; border-radius:8px;">
</iframe>
```

### Step 3.6: Configuration
* Replace URL: Change your-repl-name.username.repl.co with your actual Replit webview URL.
* Replace QID: Change QID116 to the specific Qualtrics Question ID that holds the stimuli text.

***