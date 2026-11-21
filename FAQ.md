# Frequently Asked Questions

### Questions? We've got answers.

Welcome to the FreeAPI FAQ!

Whether you're just getting started, running into an unexpected issue, or simply curious about how things work, you're in the right place.

We've collected some commonly asked questions here to help you get the most out of FreeAPI.

Can't find what you're looking for? Don't hesitate to ask! We're always happy to hear from you.

---

## General

### What is FreeAPI?

FreeAPI is an independent integration project that bridges web-based AI services and local applications through familiar OpenAI-style interfaces.

It provides different communication workflows, handles streaming responses, and helps developers integrate supported services into their own projects.

For a more detailed introduction, check out the [Home](Home) page.

### Is FreeAPI an official client of the underlying AI service?

No. FreeAPI is an independent, community-driven project and is not officially affiliated with or endorsed by the underlying service providers.

---

## Usage & Configuration

### Do I need to log in before using FreeAPI?

Yes. The relevant authentication credentials must be obtained before using workflows that require an authenticated session.

For the Request Workflow, FreeAPI provides a browser-assisted authentication process. Refer to the [Getting Started](GettingStarted) guide for more information on how to obtain and manage credentials.

### Why does my authentication suddenly stop working?

Authentication credentials and sessions may expire or become invalid.

If this happens, try completing the authentication process again and restarting your client.

If the problem persists, please open an issue and include the relevant error logs.

---

## Streaming & Features

### Why does the streaming response sometimes look incomplete or unusual?

Streaming responses are delivered incrementally. A single incoming event does not necessarily represent a complete message.

FreeAPI needs to interpret these updates and reconstruct the corresponding response state. If you encounter missing content, unexpected ordering, or incomplete responses, please report the issue with relevant logs.

### Does FreeAPI support tool calls and search results?

FreeAPI includes mechanisms for interpreting tool-related events, search information, references, and associated metadata.

The exact information available depends on the selected workflow and the underlying service response.

### Can I upload files?

FreeAPI includes file-related handling and upload capabilities through its supported workflows.

The available file types and behavior may depend on the selected workflow and the underlying service.

---

## Troubleshooting

### Something isn't working. What should I do?

Don't panic! Debugging is part of the adventure.

Before reporting an issue, please check:

1. Whether your authentication credentials are still valid.
2. Whether your configuration and startup command are correct.

If none of these helps, please report the issue through our [GitHub Issues](https://github.com/SKlight-Liang/FreeAPI/issues).

### What information should I include in a bug report?

The more useful information you provide, the easier it is for us to investigate.

Please include:

- **Problem Description:** What happened, and what did you expect to happen?
- **Startup Command:** The exact command used to launch FreeAPI.
- **Inputs:** Your relevant request parameters and inputs.
- **Environment:** Your operating system and relevant software versions.
- **Error Information:** Screenshots, copied terminal output, or relevant logs.

Please remember to remove passwords, authentication tokens, cookies, and other sensitive information before sharing logs.

---

## Still Have Questions?

Didn't find your answer here?

**We'd love to hear from you!**

If you have questions, suggestions, or ideas for improvement, feel free to open a discussion or submit an issue on GitHub.

You don't need to be an expert to ask a question. Whether it's a small configuration detail, an unexpected behavior, or a suggestion for a new feature, every question is worth discussing.

We'll do our best to investigate and provide an answer. When a question is useful to other users, we'll also add it to this FAQ so everyone can benefit.

[Ask a Question / Report an Issue →](https://github.com/SKlight-Liang/FreeAPI/issues)

---

**One last thing:**

This FAQ is a living document, and it grows with the community.

The more questions you ask, the better it gets. Thanks for being part of FreeAPI! :sparkles: