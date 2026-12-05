# Gemini AI Chatbot with a Liquid Glass UI

A fast, responsive AI chatbot built with plain **HTML, CSS and JavaScript**, powered by **Google Gemini**. Replies stream in word by word, and you can send photos, videos and files. The interface uses a liquid glass (frosted glass) design. Your API key stays private on a small Cloudflare Worker, so the live demo is safe to share.

## Live Demo

**[Open the live demo](https://thivindu2005.github.io/Gemini-integrated-AI-Chat-Bot/)**

## Screenshots

| Chat | Attachments |
|---|---|
| ![Chat screenshot](screenshots/chat-demo.png) | ![Attachments screenshot](screenshots/attachments-demo.png) |

### Demo GIF

![Demo GIF](screenshots/demo.gif)

## Features

- **Liquid glass interface:** a blurred, translucent chat card, bubbles and input bar floating over soft animated colour blobs
- **Streaming replies:** text appears as Gemini writes it instead of after a long wait
- **Attachments:** send photos, videos, audio, PDFs and text files with the paperclip button or by dragging them onto the chat
- **Fast uploads:** large photos are shrunk in the browser before they are sent
- **Reliable:** retries when Gemini is busy, then switches to a backup model automatically
- **Conversation memory:** the last 19 messages are sent with each request
- **Secure by design:** the API key is stored as a Cloudflare secret, never in the browser or in this repo
- **Responsive:** works on desktop and mobile, and respects reduced-motion settings
- Typing indicator, timestamps, read ticks and a clear chat button

## Tech Stack

- HTML5
- CSS3 (`backdrop-filter`, CSS variables, animations)
- JavaScript (ES6+, `fetch` streaming, `async/await`, `FileReader`, Canvas)
- Google Gemini API
- Cloudflare Workers (API proxy)
- GitHub Pages (hosting)

## How It Works

```
Browser  ->  Cloudflare Worker  ->  Gemini API
(this app)   (adds the secret key)   (generates the reply)
     <-----------  streamed answer  <-----------
```

The browser never sees your API key. It sends the conversation to your Worker, the Worker adds the key and forwards the request to Google, and the answer streams back.

## Project Structure

```
Gemini-integrated-AI-Chat-Bot/
├── index.html
├── css/
│   └── style.css
├── js/
│   ├── config.js        (settings, no secrets)
│   └── script.js        (chat logic)
├── worker/
│   └── worker.js        (Cloudflare Worker proxy)
├── screenshots/         (images used in this README)
├── .gitignore
└── README.md
```

## Getting Started

### Prerequisites

- A modern browser (Chrome, Edge, Firefox or Safari)
- A free Google account, to create a Gemini API key at https://aistudio.google.com/apikey
- A free Cloudflare account at https://dash.cloudflare.com
- [VS Code](https://code.visualstudio.com/) with the **Live Server** extension (or any local web server)

### 1. Get the code

Clone the repository:

```bash
git clone https://github.com/thivindu2005/Gemini-integrated-AI-Chat-Bot.git
cd Gemini-integrated-AI-Chat-Bot
```

Or click **Code -> Download ZIP** on GitHub, then unzip it.

### 2. Create your Gemini API key

1. Go to https://aistudio.google.com/apikey
2. Click **Create API key** and copy it. Keep it private.

### 3. Deploy the Cloudflare Worker

1. In Cloudflare, open **Workers & Pages -> Create -> Create Worker**, name it (for example `gemini-proxy`) and click **Deploy**.
2. Click **Edit code**, delete the sample code and paste in the contents of `worker/worker.js`. Click **Deploy**.
3. Open the Worker's **Settings -> Variables and Secrets -> Add**, choose type **Secret**, name it exactly `GEMINI_API_KEY`, paste your key as the value and deploy.
4. Copy your Worker address. It looks like `https://gemini-proxy.your-subdomain.workers.dev`.

The Worker only accepts requests from websites listed in `ALLOWED_ORIGINS` at the top of `worker/worker.js`. Add your own site there, for example `https://your-username.github.io`. The default list already allows VS Code Live Server (`http://127.0.0.1:5500` and `http://localhost:5500`).

### 4. Connect the app to your Worker

Open `js/config.js` and replace the placeholder with your Worker address (no `/` at the end):

```js
const GEMINI_PROXY_URL = "https://gemini-proxy.your-subdomain.workers.dev";
```

### 5. Run it

- In VS Code, right-click `index.html` and choose **Open with Live Server**, or
- Run a simple local server in the project folder:

  ```bash
  python -m http.server 5500
  ```

  then open http://localhost:5500

> Opening `index.html` by double-clicking it (a `file://` address) will not work with the Worker, because the Worker only accepts requests from the allowed websites above.

### Quick test without a Worker (local only)

To try the app without deploying a Worker, open `js/config.js`, set `GEMINI_PROXY_URL` to an empty string and add your key:

```js
const GEMINI_PROXY_URL = "";
const GEMINI_API_KEY = "your-key-here";
```

**Never commit or deploy a file that contains your real key.** Anyone who opens a published page can read it.

## Deploy to GitHub Pages

1. Push the project to GitHub.
2. Open **Settings -> Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then click **Save**.
4. After a minute or two your site is live at `https://your-username.github.io/your-repo-name/`.
5. Make sure `https://your-username.github.io` is listed in `ALLOWED_ORIGINS` in your Worker.

## Configuration

All settings live in `js/config.js`:

| Setting | What it does |
|---|---|
| `GEMINI_PROXY_URL` | The address of your Cloudflare Worker |
| `GEMINI_MODEL` | The main model that answers (default `gemini-3.5-flash-lite`) |
| `GEMINI_FALLBACK_MODEL` | Backup model used when the main one is busy or retired. Use `""` for no backup |
| `GEMINI_THINKING_LEVEL` | How much Gemini thinks before replying: `"minimal"`, `"low"`, `"medium"`, `"high"` or `""`. Less thinking is faster |

Model names change over time. If you see a "no longer available" message, copy a current model name from Google AI Studio. If you change the models, also update `ALLOWED_MODELS` in `worker/worker.js`.

## Attachments

- **Supported:** images, video, audio, PDF and text files
- **Not supported:** Word, Excel and PowerPoint files (export them to PDF first)
- **Limit:** 14 MB of attachments per message
- After Gemini answers, the file data is replaced by a short note in the saved history so later requests stay small. Attach the file again if you want Gemini to look at it again.

## Security Notes

- The API key is stored as a Cloudflare secret and is never sent to the browser or committed to Git.
- The Worker only accepts requests from allowed websites and only allows the listed models.
- This is not a complete defence. Someone who knows your Worker address could still call it outside a browser. Set a usage quota on your Google API key and check its usage now and then.

## Troubleshooting

| Problem | Fix |
|---|---|
| No greeting and a 404 for `config.js` in the console | Make sure `js/config.js` is committed and pushed, then hard refresh with Ctrl + Shift + R |
| "Set GEMINI_PROXY_URL in js/config.js first" | Replace the placeholder in `js/config.js` with your Worker address |
| "This website is not allowed to use the proxy" | Add your site's address to `ALLOWED_ORIGINS` in the Worker and redeploy it |
| "High demand" or "very busy" message | Google's servers are overloaded. The app retries and switches to the backup model automatically. Wait a minute and try again |
| "No longer available" message | Update the model names in `js/config.js` and `worker/worker.js` |
| Still seeing old behaviour after an update | Hard refresh with Ctrl + Shift + R |

Open the browser console (F12) to see a `[Gemini]` line with the status and timing of each request.

## Author

**Thivindu Thenuja**  
GitHub: [@thivindu2005](https://github.com/thivindu2005)
