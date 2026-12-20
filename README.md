1. Computer Specs for 8+ Parallel Bots
i dont see this in my code so send me the new updated one with the new updte in it

Recommended Minimum Specs:

CPU: 6-Core Processor or higher (e.g., Intel i7 / AMD Ryzen 7). Each bot thread uses significant CPU cycles during page loading and form filling.
RAM: 16GB is the absolute minimum; 32GB is recommended.
Why? Each Firefox instance consumes ~300MB–500MB of RAM. 8 bots = ~4GB just for browsers, plus OS overhead and Python memory.
Storage: SSD (Solid State Drive) is critical. HDDs will cause bottlenecks when reading/writing logs and temporary profile data.
Internet Connection: Stable broadband with low latency. If you are hitting many different domains, ensure your IP isn't rate-limited.
Optimization Tip:
If you experience slowdowns, reduce the time.sleep(random.uniform(3, 7)) in the code to shorter intervals (e.g., random.uniform(1, 3)) to speed up throughput, but be aware this might increase "Connection issue" warnings if the target server gets overwhelmed.

2. The New README.md (For Public Repo)
Here is the complete README.md content. Save this as README.md in your public folder.

markdown

Download

Copy
# 🚀 FFD NEXORA PRO V1 - Auto Signup Botpppp

**Automated Desktop Application for Bulk Form Submissions**

FFD Nexora Pro V1 is a powerful, multi-threaded desktop application designed to automate form fill-ins and submissions. Built with Python and Selenium, this tool allows you to run multiple signup bots simultaneously across different URLs, processing large CSV datasets with human-like timing delays.

## ✨ Key Features

*   **Multi-Link Support:** Run multiple bot instances in parallel, each targeting a different URL (e.g., different referral links).
*   **CSV Automation:** Upload a CSV file containing user data (First Name, Last Name, Email) to process hundreds of signups automatically.
*   **Human-Like Behavior:** Uses randomized delays between actions to avoid detection by anti-bot systems.
*   **Independent Control:** Each tab has its own Start, Pause, Stop, and Resume controls. You don't have to stop one bot to pause another.
*   **Live Logging:** Real-time terminal output shows exactly what is happening, including success/failure status and live statistics.
*   **Zoomable Interface:** Use `Ctrl + Mouse Wheel` to zoom in or out of the log console for better readability.
*   **Standalone EXE:** No Python installation required on the user's machine. Just download and run.

---

## 📦 Installation & Usage

### Prerequisites
*   **Windows OS** (Tested on Windows 10/11).
*   **Firefox Browser** installed on your system (Selenium uses Firefox by default).
*   **Stable Internet Connection.**

### How to Run
1.  Download the `NexoraProFFD_v3.exe` from this repository.
2.  Double-click the executable to launch the application.
3.  The app requires no installation; it runs as a standalone program.

### Preparing Your Data (CSV)
You need a `.csv` file containing the data to fill into the forms. The script expects specific column headers:
*   `first_name`
*   `last_name`
*   `email`

*Example CSV structure:*
```csv
first_name,last_name,email
John,Doe,john.doe@example.com
Jane,Doe,jane.doe@example.com
Running the Bot
Open the application.
Go to the Dashboard tab to manage your links.
Click "➕ Add New Link" to add your target URLs.
Select a link from the list and click "▶ Open & Run Selected".
In the new tab, click "📂 CSV" to load your prepared CSV file.
Click "▶ Start" to begin the automation.
Controlling the Bot
Pause: Freezes the current loop without losing progress. You can resume later.
Stop: Halts the bot immediately and closes the browser window associated with that tab.
Parallel Processing: You can open multiple tabs for different links and start them all at once. Each runs in its own thread.
⚙️ Technical Details
GUI Framework: tkinter (Standard Python GUI library).
Automation Engine: Selenium WebDriver controlling Mozilla Firefox.
Threading: Uses Python's threading module to allow concurrent execution of multiple bots without freezing the main interface.
Data Storage: Uses a local JSON file (bot_data/links.json) to persist link configurations.
Smart Delays
The bot includes a "Smart Delay" mechanism. After every submission, it waits a random amount of time between 3 and 7 seconds. This mimics human behavior and reduces the likelihood of IP bans or CAPTCHAs.

Error Handling
Connection Issues: If a network error occurs, the bot logs a warning and attempts to recover gracefully.
Element Not Found: If the form fields (fullname, email) are not found within 15 seconds, the submission for that row is marked as failed.
📂 Project Structure (Source Code)
See the private repository for the full source code including nexora_pro_appV2.py and NexoraProFFD_v3.spec.

❓ FAQ / Troubleshooting
Q: Why did my signup fail?
A: Check the log. Common reasons include:

The email was already registered on the target site.
The form field IDs changed (e.g., if the website updates its HTML structure).
Network timeout.
Q: Can I use Chrome instead of Firefox?
A: Currently, the code is hardcoded for Firefox (webdriver.Firefox). Switching to Chrome would require modifying the import lines and service definitions in the source code.

Q: How do I install this?
A: No installation needed! Just run the .exe file. It contains everything it needs.

📞 Support & Contact
For issues, feature requests, or support:

Website: https://ffdepartment.co.uk/ci_blog/index.php
Email: charlottecarson529@gmail.com
Telegram: @NexoraSupport
First Learn before you remove the 'L'.
