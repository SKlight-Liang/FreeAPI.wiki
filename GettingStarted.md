# Getting Started

### From zero to your first conversation.

Ready to give FreeAPI a try? Let's get you up and running!

This guide walks you through the installation process, authentication, and your first conversation with FreeAPI.

Don't worry if you're not familiar with all the technical details. Just follow the steps, and you'll be chatting in no time!

---

## Before You Begin

A few things you'll need before getting started:

| Requirement | Description |
|---|---|
| **Python 3.12+** | Required to run FreeAPI. |
| **Git** | Used to clone the repository. |
| **Google Chrome** | Required for browser-based interactions and authentication. |

Make sure these tools are installed and available in your system's PATH.

---

## Installation

Let's get the project onto your machine!

### Clone the Repository

Open your terminal and run:

```bash
git clone https://github.com/SKlight-Liang/FreeAPI.git
cd FreeAPI
```

### Create a Virtual Environment

We highly recommend using a virtual environment to keep dependencies isolated from other Python projects.

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows (PowerShell)**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### Install FreeAPI

Once your virtual environment is activated, install FreeAPI:

```bash
pip install -e .
```

That's it! Python will take care of installing the required dependencies.

The `-e` option installs FreeAPI in editable mode. This is particularly useful if you want to explore or modify the source code while working with the project.

---

## Browser Workflow

### Launch FreeAPI

Start the browser-based client:

```bash
FreeAPI-ChatB -i -d -p 9222
```

FreeAPI will launch its browser-based workflow and connect to the AI service.

### Understanding the Arguments

| Argument | Description |
|---|---|
| `-i` | Enable interactive mode for multi-round conversations. |
| `-d` | Delete the chat session after completion. |
| `-p PORT` | Specify the Chromium CDP debugging port. Default: `9222`. |

If you encounter a port conflict, try another available port:

```bash
FreeAPI-ChatB -i -d -p 9223
```

### You're Ready!

Once the browser is connected and the chat interface is ready, you can start interacting with the AI.

---

## Request Workflow

Want to interact with the AI service without opening a browser window for every conversation?

The Request Workflow is for you! There is just one additional step before your first conversation: authentication.

### 1. Obtain Authentication Credentials

Run the authentication command:

```bash
FreeAPI-Auth -p 9222
```

FreeAPI will launch a browser-assisted authentication process. Follow the instructions and complete the login process in the browser.

Once authentication is successful, FreeAPI will capture the required credentials and save them locally for subsequent requests.

The authentication process also uses Chromium-based browser automation. If port `9222` is already occupied, you can specify another port using `-p PORT`.

If your credentials expire or become invalid, you just need to repeat the authentication process to refresh them.

### 2. Start the Terminal Client

Once authentication is complete, launch the terminal client:

```bash
FreeAPI-Chat -i -d -t -s
```

Congratulations! You're now running FreeAPI through the Direct HTTP Workflow, without opening a browser window for each chat interaction.

### Understanding the Arguments

| Argument | Description |
|---|---|
| `-i` | Enable interactive mode for multi-round conversations. |
| `-d` | Delete the chat session after completion. |
| `-t` | Display tool calls and their execution information. |
| `-s` | Display additional search information, including search results. |

Feel free to experiment with these optional flags to see what's happening behind the scenes!

For example, you can launch a simpler session:

```bash
FreeAPI-Chat -i
```

Or enable additional diagnostics:

```bash
FreeAPI-Chat -i -t -s
```

---

## Troubleshooting Quick Checks

Running into trouble? Before opening an issue, here are a few things worth checking.

| Problem | What to Check |
|---|---|
| Python command not found | Make sure Python 3.12+ is installed and available in PATH. |
| Installation fails | Check your Python version and virtual environment. |
| Chrome cannot be launched | Make sure Google Chrome is installed. |
| Port already in use | Try another CDP port using `-p PORT`. |
| Authentication fails | Repeat the authentication process and check your login status. |
| Credentials are invalid | Re-authenticate using `FreeAPI-Auth`. |

Still having trouble? Visit our [FAQ](FAQ) guide or open an issue on GitHub.

---

## A Few Friendly Reminders

FreeAPI is an independent integration project, not an official client of the underlying AI service.

Please use it responsibly:

- Respect the terms of service and usage policies of the platforms you interact with.
- Avoid excessive automated requests.
- Never share your authentication credentials, cookies, or tokens.
- Consider official APIs for production or commercial applications.

For more information, see the project's [README](https://github.com/SKlight-Liang/FreeAPI#readme).

---

**That's all for now!**

You're officially ready to explore FreeAPI.

Happy hacking, and have fun building! :sparkles: