## Browser Workflow

*When the browser does the heavy lifting.*

The Browser Workflow uses Chromium and Playwright to interact with the web-based AI interface.

Rather than communicating directly with the service's HTTP endpoints, this approach lets the browser handle the interaction with the chat page.

### The journey

The journey of a request through the Browser Workflow is as follows:

<p align="center">
  <img src="./Assets/BrowserWorkflow.svg"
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

### Meet the components

| Component | Responsibility |
|---|---|
| `Normalize.py` | Converts incoming API payloads into the internal request representation and formats outgoing responses. |
| `Browser.py` | Locates and launches Chromium with CDP enabled. |
| `DeepSeekBrowserClient.py` | Attaches to the browser through Playwright and manages chat-page interactions. |
| `SSEParser` | Frames incoming streaming events. |
| `DeepSeekStateDecoder` | Applies incremental updates to reconstruct the message state. |

### Why keep a Browser Workflow?

Browser automation provides a relatively direct way to interact with the existing web interface.

It is useful when the workflow depends on browser-side behavior or when you want to observe how the web client operates. Undoubtedly, it is also the easiest way to expand support to new services, as it requires less knowledge of the underlying HTTP endpoints.