# :telescope: Take a Glance at FreeAPI!

### Bringing web-based AI services closer to your favorite applications.

Ever wished you could interact with web-based AI services through a familiar API interface?

Or perhaps you just wanted to experiment with AI services, integrate them into your own applications, or explore how their underlying web interfaces work?

**That's exactly what FreeAPI is here for!**

FreeAPI is an independent integration project that bridges web-based AI services and local applications. It provides familiar OpenAI-style interfaces while handling the underlying communication, authentication, streaming, and response reconstruction behind the scenes.

Whether you're building something new, experimenting with AI workflows, or simply curious about how everything works, FreeAPI gives you a place to start.

---

## What Makes FreeAPI Interesting?

FreeAPI isn't just a thin wrapper around a web interface. There's quite a bit happening behind the scenes!

<div style="border: 2px solid #D0BFFF; border-radius: 10px; overflow: hidden;">
  <div style="display: flex;">
    <div style="width: 7px; background-color: #D0BFFF; flex-shrink: 0;"></div>
    <div style="padding: 12px 16px; flex: 1;">
      <strong style="font-size: 18px;">Two Ways to Connect</strong>
      <p style="margin: 6px 0 0;">
        Not everyone wants to interact with an AI service in the same way. FreeAPI provides two execution workflows:

- **Browser Workflow** — Let Chromium and Playwright handle interactions with the web-based AI interface.
- **Direct HTTP Workflow** — Communicate through authenticated HTTP requests without automating the chat page for every message.
      </p>
    </div>
  </div>
</div>

<br>

<div style="border: 2px solid #D0BFFF; border-radius: 10px; overflow: hidden;">
  <div style="display: flex;">
    <div style="width: 7px; background-color: #D0BFFF; flex-shrink: 0;"></div>
    <div style="padding: 12px 16px; flex: 1;">
      <strong style="font-size: 18px;">Streaming & Reconstructed</strong>
      <p style="margin: 6px 0 0;">
        AI responses don't always arrive as neat, complete messages. FreeAPI processes Server-Sent Events (SSE), reconstructing incremental updates into coherent responses. This includes reasoning content, response text, tool information, and other available metadata.
      </p>
    </div>
  </div>
</div>

<br>

<div style="border: 2px solid #D0BFFF; border-radius: 10px; overflow: hidden;">
  <div style="display: flex;">
    <div style="width: 7px; background-color: #D0BFFF; flex-shrink: 0;"></div>
    <div style="padding: 12px 16px; flex: 1;">
      <strong style="font-size: 18px;">More Than Just Text</strong>
      <p style="margin: 6px 0 0;">
        Modern AI services can do much more than generate text. FreeAPI provides mechanisms to interpret additional information exposed by the underlying service, including tool calls, search results, references, and attachment-related data.
      </p>
    </div>
  </div>
</div>

<br>

<div style="border: 2px solid #D0BFFF; border-radius: 10px; overflow: hidden;">
  <div style="display: flex;">
    <div style="width: 7px; background-color: #D0BFFF; flex-shrink: 0;"></div>
    <div style="padding: 12px 16px; flex: 1;">
      <strong style="font-size: 18px;">A Familiar API Experience</strong>
      <p style="margin: 6px 0 0;">
        FreeAPI aims to make web-based AI services easier to integrate into existing applications through OpenAI-style request and response structures. Less time adapting your application to a completely different interface, more time experimenting with what you can build.
      </p>
    </div>
  </div>
</div>

## A Peek Behind the Scenes

So, how does everything fit together?

At a high level, FreeAPI acts as a bridge between your application and the underlying AI service.

Your application sends a request. FreeAPI normalizes it, selects an execution workflow, communicates with the service, interprets the incoming stream, and reconstructs the final response.

<p align="center">
  <img src="./Assets/Overview.svg"
       width="580"
       alt="FreeAPI Architecture">
</p>

This is only a simplified overview. There are several interesting components working together to make this happen.

Want to know more? We've got you covered.

---

## Explore the Wiki

There's more to FreeAPI than what fits on this page. Pick a topic and start exploring!

Under constuction ......

---

## Join the Journey!

FreeAPI is an independent project, and there's always room for improvement.

Although we've put considerable effort into testing, we can't guarantee that everything will work perfectly in every environment. If you encounter a bug, unexpected behavior, or something that could be improved, please let us know!

Bug reports, suggestions, and contributions are always welcome.

And if you find the project useful, a star on GitHub would mean a lot to us! :star2:

---

**Thanks for stopping by, and happy exploring!**

*Built with curiosity, maintained with persistence, and occasionally debugged with a little bit of despair.*