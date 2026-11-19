If you are curious about how FreeAPI works under the hood, here's a brief overview of its architecture. Of course, we are still working on this project, so this section just provides a high-level view of the current design.

The architecture is designed to be modular and extensible, allowing for easy integration of new features and services.

<p align="center">
  <img src="./ReadmeSrc/Gamma 0.1.2 Architecture.svg"
       width="580"
       alt="FreeAPI Architecture">
</p>

In this diagram, you can see how requests are parsed and sent to the browser for processing, and how response streams will be intercepted and transformed into an OpenAI-style format. This is friendly for your applications or workflows to consume. YUMMY!

<details>
<summary><strong>Follow a request through the system</strong></summary>

1. **Normalize input.** `NormalizeCompletions` or `NormalizeResponses` converts supported OpenAI-style payloads into an internal representation.
2. **Prepare the browser.** `Browser.py` locates and launches a Chromium-based browser with CDP enabled; the client attaches through Playwright.
3. **Interact with DeepSeek Chat.** `DeepSeekBrowserClient` manages page access, session switching, file uploads, and chat submissions while observing network responses.
4. **Decode streaming updates.** `SSEParser` frames events, while `DeepSeekStateDecoder` applies incremental updates to reconstruct the message state.
5. **Recover structured output.** `Normalize.py` transforms the resulting text and parsed tool calls into OpenAI-style message or response objects.

</details>

<br>

FreeAPI now also includes a direct HTTP-based client for DeepSeek's web endpoints. Instead of driving the chat page for every message, the client will submit authenticated requests directly to DeepSeek's backend. This approach is more efficient and powerful because we could get more information from the response, such as tool calls and search results. 

<p align="center">
  <img src="./ReadmeSrc/Gamma 0.2.0 Architecture.svg"
       width="580"
       alt="FreeAPI Architecture">
</p>

In this version, we have improved the functionality of the stream interpreter, allowing it to handle more complex scenarios, such as tool calls and search results. Of course, there are both advantages and disadvantages. The code length of the stream interpreter skyrocketed from 389 lines to 741 lines, causing us to faint on the spot as soon as we saw this interpreter. (This is definitely not a reason for laziness, meow!)

<details>
<summary><strong>Follow a request through the system </strong></summary>

1. **Acquire credentials.** `DeepSeekAuth.py` uses a Chromium session to capture the authenticated cookie, bearer token, and user agent; the credentials can be saved for subsequent runs.
2. **Start the terminal client.** `ChatTerminal.py` loads the credentials and initializes `DeepSeekWebClient.py`, which uses `aiohttp` for authenticated requests instead of automating the chat page.
3. **Prepare the conversation.** `DeepSeekWebClient.py` creates or selects a chat session and handles any required file uploads and processing-status checks.
4. **Submit the message.** The HTTP client obtains and processes the server-issued challenge when required, then sends the chat request to the DeepSeek web endpoint.
5. **Decode the stream.** `SSE.py` frames incoming SSE events, and `DeepSeekStreamParser.py` reconstructs incremental reasoning, response text, tool-status snapshots, metadata, and references.
6. **Present the result.** `ChatTerminal.py` displays updates and resolved citation details, optionally records diagnostic logs, and manages session cleanup when requested.

</details>
---
[← Back to Home](https://github.com/SKlight-Liang/FreeAPI/wiki/Architecture/Home) · [Explore Capabilities →](https://github.com/SKlight-Liang/FreeAPI/wiki/Architecture/Capabilities)