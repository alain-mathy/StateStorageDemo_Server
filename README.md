🚀 Server Demo — Overview

This demo shows how the package StateStorage behaves when a page is rendered on the server inside a Blazor Auto application.

Even though the global configuration uses:
csharp

builder.Services.AddStateStorage(options => options.UseAuto());

Auto mode detects that the page is rendered server-side, and therefore selects the Server backend automatically.

In Server backend:

    Storage = Memory (per user session)

    No JavaScript is required

    No cookies are used

    No localStorage is used

    No static web assets are loaded

Everything happens on the server, in memory.

📂 Page included

🔹 /profile — Auto (Server-rendered)

This page is rendered on the server and therefore uses:
   | Property | Value |
| --- | --- |
| Rendering | Server-side |
| Backend | **Server** |
| Storage | **Memory** |
| JS required | No |
| Persistence | Per user session |

Each user has an isolated memory store.

⚙️ How Server Backend Works

When rendered on the server, StateStorage uses MemoryStateStorage, which:

    stores values in server memory

    isolates data per user session

    does not persist across server restarts

    does not write anything to the browser

This backend is ideal for:

    SSR pages

    Blazor Server

    Auto pages rendered on the server

    Scenarios where JS is unavailable or disabled

🧪 How to Test

✔ 1. Navigate to:

    /profile

✔ 2. Perform the operations

    Save → stores the value in server memory

    Load → retrieves the value

    Exists → checks if the key exists

    Remove → deletes the key

✔ 3. Expected behavior

    The value persists as long as the session is active

    The value disappears if:

        the server restarts

        the session expires

        the browser session is fully closed (depending on server config)

✔ 4. Browser storage check

You should see nothing in:

    Cookies

    localStorage

    sessionStorage

This is normal.
Server backend stores everything on the server, not in the browser.

🧩 What This Demo Proves

    Auto mode correctly detects server-side rendering

    Server backend works without JavaScript

    Data is isolated per user session

    The API is identical to other modes

    No static web assets are required

    No browser storage is used

📌 Notes

    Server backend is ideal for SSR and Blazor Server scenarios.

    It does not persist across server restarts.

    It does not share data between users.

    It is the backend automatically selected by Auto mode when rendering on the server.