## Request Workflow

*Less browser interaction, more direct communication.*

The Request Workflow takes a different approach.

Instead of automating the chat page for every message, FreeAPI obtains authentication credentials through a browser-assisted login process and then uses authenticated HTTP requests to communicate with the web service.

This allows the client to access structured response information, including tool calls, search results, and other metadata.

### The journey

The journey of a request through the Request Workflow is as follows:

<p align="center">
  <img src="./Assets/RequestWorkflow.svg"
       width="580"
       alt="FreeAPI Architecture">
</p>

<details>
<summary><strong>Follow a request through the system </strong></summary>

1. **Acquire credentials.** `DeepSeekAuth.py` uses a Chromium session to capture the authenticated cookie, bearer token, and user agent; the credentials can be saved for subsequent runs.
2. **Start the terminal client.** `ChatTerminal.py` loads the credentials and initializes `DeepSeekWebClient.py`, which uses `aiohttp` for authenticated requests instead of automating the chat page.
3. **Prepare the conversation.** `DeepSeekWebClient.py` creates or selects a chat session and handles any required file uploads and processing-status checks.
4. **Submit the message.** The HTTP client obtains and processes the server-issued challenge when required, then sends the chat request to the DeepSeek web endpoint.
5. **Decode the stream.** `SSE.py` frames incoming SSE events, and `DeepSeekStreamParser.py` reconstructs incremental reasoning, response text, tool-status snapshots, metadata, and references.
6. **Present the result.** `ChatTerminal.py` displays updates and resolved citation details, optionally records diagnostic logs, and manages session cleanup when requested.

</details>


### Meet the components

| Component | Responsibility |
|---|---|
| `DeepSeekAuth.py` | Captures authentication credentials through a browser-assisted login process. |
| `ChatTerminal.py` | Provides the terminal interface and coordinates the HTTP workflow. |
| `DeepSeekWebClient.py` | Handles authenticated asynchronous HTTP requests and conversation operations using `aiohttp`. |
| `SSE.py` | Frames incoming Server-Sent Events. |
| `DeepSeekStreamParser.py` | Reconstructs incremental response states, tool information, metadata, and references. |

### What makes this workflow interesting?

The request workflow provides access to more structured information from the underlying web responses.

For example, the stream interpreter can process:

- Reasoning and response content.
- Tool-call information and status updates.
- Search results and reference metadata.
- Attachment-related information.
- Citation URLs and titles.

Of course, more information also means more complicated parsing logic. Our stream interpreter has grown considerably as support for these scenarios has expanded. Let's just say maintaining it has become an adventure of its own!

### A note on streaming

Streaming is not simply about forwarding chunks of text.

The underlying service may send incremental updates, partial message states, tool-call information, and metadata across multiple events. FreeAPI needs to interpret these updates and reconstruct a coherent response before presenting them through its own interface.

This is why the stream parser is one of the most important parts of the project. However, this also results in a much more complicated stream interpreter than you might expect, causing us to faint on the spot as soon as we saw this interpreter. (This is definitely not a reason for laziness, meow!)