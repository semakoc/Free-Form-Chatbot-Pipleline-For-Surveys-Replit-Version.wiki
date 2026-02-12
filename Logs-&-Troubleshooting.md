### 📊Viewing and Downloading Logs

No database setup is required. All conversations are automatically appended to `chatlog.csv` inside the file tree on Replit.

**To Access Data:**
* Open the file directly inside the Replit editor.
* Download the file for analysis in R, Python, Excel, or Stata.

### ⚠️Troubleshooting
If clicking **Run** does nothing or the app fails to start, check the following:
Check your `.replit` file. It must contain this exact line:
```toml
run = "python3 backend.py"
```
