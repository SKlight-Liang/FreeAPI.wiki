# Architecture — Meet the Brain

> <br>
> Ever wondered what happens behind the scenes when you send a request to FreeAPI?
>
> Well, there's quite a journey involved. Let's take a look!
> <br>
> 

FreeAPI acts as a bridge between browser-based AI services and local applications. It accepts OpenAI-style requests, communicates with the underlying web service, and reconstructs the results into structured responses that your applications can consume.

The project currently provides **two different execution workflows**:

- **Browser Workflow** — Interact with the AI service through a Chromium browser.
- **Direct HTTP Workflow** — Communicate with the service's web endpoints using authenticated HTTP requests.

Both workflows aim to provide a familiar API-style experience, but they take different routes to get there.

---

## The Big Picture

At a high level, FreeAPI consists of several cooperating components:

<p align="center">
  <img src="./Assets/Architecture.svg"
       width="580"
       alt="FreeAPI Architecture">
</p>

*The diagram illustrates the high-level architecture. Individual components and processing details may evolve as the project develops.*

### What's happening here?

1. **Request normalization** — Incoming requests are converted into an internal representation.
2. **Workflow selection** — FreeAPI uses either browser automation or direct HTTP communication.
3. **Service interaction** — The selected client handles authentication, conversation management, and message submission.
4. **Stream interpretation** — Incoming events are decoded and reconstructed into meaningful message states.
5. **Response normalization** — The results are transformed into structured API-style responses.

You can take a closer look at each workflow in the subsequent sections. 

---

## Design Philosophy

A few ideas guide the architecture:

**Modularity** — Each component has a relatively focused responsibility, making it easier to maintain and extend the project.

**Separation of concerns** — Request normalization, service communication, stream interpretation, and response formatting are handled by different components.

**Extensibility** — New workflows and capabilities can be introduced without redesigning the entire system.

**Transparency** — Diagnostic logs and optional debugging output help developers understand what's happening behind the scenes.

---

## What's Next?

FreeAPI is still evolving. The architecture may change as we introduce new workflows, improve the stream interpreter, and expand compatibility.

If you're interested in contributing, exploring the source code is probably the best place to start.

Happy exploring!