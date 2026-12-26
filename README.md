# Student Assistant

A lightweight, single-file web app that lets students ask questions and receive AI-generated answers via an n8n webhook.

## ✨ Features

- 🎓 **Student-friendly UI** — Clean, modern interface with a graduation-themed icon
- ❓ **Ask & Answer** — Type your name and question, get an AI reply
- ⚡ **Smart Response Parsing** — Handles multiple response formats (answer, reply, text, message, etc.)
- 🛡️ **Error Handling** — Clear messages for timeouts, 404s, and network issues
- 📱 **Responsive** — Fluid layout that works on any screen size
- 🎨 **Self-contained** — Single HTML file with inline CSS and JS (no build step)

## 🛠️ Tech Stack

- **Frontend:** HTML, CSS, JavaScript (vanilla, all inline)
- **Backend:** n8n workflow (webhook) for AI-powered answers
- **Hosting:** Static — open `student-query.html` directly in any browser

## 🚀 Getting Started

1. Open `student-query.html` in your browser.
2. Enter your name and a question.
3. Click **Send question →**.
4. The app sends your data to the n8n webhook and displays the AI answer.

To use your own n8n instance, edit the `url` variable in the `<script>` section:

```js
const url = 'https://your-n8n-instance.com/webhook/student-query';
```

## 📁 Project Structure

```
student-query.html   # All-in-one file (HTML + CSS + JS)
```

## ⚠️ Notes

- This is a **client-side** static app — no build step or dependencies.
- Requires an active n8n webhook endpoint to function.
- "Test mode" badge indicates it uses a test webhook listener.

## 📄 License

Open source and available under the [MIT License](LICENSE).
