# WhatsFlow 💬⚡
> **Open-Source WhatsApp Web Automation Engine, Bulk Campaign Manager & REST API Gateway**

![License](https://img.shields.io/badge/license-MIT-emerald.svg)
![Node Version](https://img.shields.io/badge/node-%3E%3D20.0.0-blue.svg)
![Build](https://img.shields.io/badge/build-passing-brightgreen.svg)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-orange.svg)

**WhatsFlow** is a powerful, production-ready open-source platform designed to automate sending WhatsApp Web messages. It features a modern, ultra-sleek dark-mode Web Dashboard UI, real-time WebSocket session management, bulk campaign dispatcher with anti-ban random delays, reusable template store, and an extensible REST API for seamless integration into Python, PHP, Node.js, C#, or Go applications.

---

## ✨ Features

- 🇮🇳 **India-Only (+91) Safeguard Policy**: Built-in validation restricting outbound WhatsApp messages strictly to Indian phone numbers (+91 / 10-digit mobile format).
- 🔑 **API Key Generator & Manager**: Create, list, copy, and revoke persistent API secret keys (`wf_live_...`) on demand from the dashboard.
- 💬 **Live WhatsApp Web Chat UI**: Interactive real-time conversation panel for viewing active contacts, reading incoming WhatsApp messages live, and sending instant chat replies.
- ⏰ **Future Message Scheduler**: Schedule WhatsApp messages for future delivery with an automated background worker.
- 📱 **Real-time WhatsApp Web Session Manager**: Instant QR code scanning & session persistence using `whatsapp-web.js` LocalAuth.
- 💬 **Direct Message Dispatcher**: Send formatted text, images, media attachments, and document files.
- 🚀 **Bulk Campaign Engine**:
  - Broadcast campaigns via CSV or bulk list import.
  - Dynamic template variables interpolation (e.g. `{name}`, `{order_id}`).
  - Built-in anti-ban safeguards: randomized throttle delays.
  - Live progress monitor with pause, resume, and cancel capabilities.
- 📋 **Reusable Template Store**: Save, organize, and insert message templates.
- ⚡ **Developer REST API**: High-performance REST API endpoints.
- 📜 **System Audit Terminal**: Streaming event logs and delivery receipts.
- 🎨 **Modern Glassmorphic UI**: Sleek dark mode dashboard built with vanilla CSS & HTML5, responsive on mobile and desktop.

---

## 🛠️ Tech Stack

- **Backend**: Node.js, Express, Socket.IO, `whatsapp-web.js`, Puppeteer
- **Frontend**: HTML5, Vanilla Modern CSS (Glassmorphism & CSS Grid/Flexbox), Socket.IO Client, JavaScript ES6+
- **Database/Storage**: File-system based state persistence (`LocalAuth` session directory + JSON template store)

---

## 🚀 Quick Start

### 1. Prerequisites
Ensure you have **Node.js (v18+)** and **npm** installed on your system.

### 2. Installation
Clone the repository and install dependencies:

```bash
git clone https://github.com/your-username/whatsflow.git
cd whatsflow
npm install
```

### 3. Configuration
Create a `.env` file in the project root (or copy from `.env.example`):

```env
PORT=3000
API_KEY=replace_with_a_random_64_character_secret
SESSION_PATH=./data/session
HEADLESS=true
AUTO_INIT_WHATSAPP=true

DEFAULT_DELAY_MIN=3000
DEFAULT_DELAY_MAX=7000
```

### 4. Running the Server

Start in development mode (with auto-reload):
```bash
npm run dev
```

Or start in standard production mode:
```bash
npm start
```

Open your browser and navigate to:
👉 **`http://localhost:3000`**

---

## Render deployment

This repository includes a Docker-based Render Blueprint:

1. Push the repository to GitHub.
2. In Render, select **New > Blueprint** and connect the repository.
3. Apply `render.yaml`. Render generates an `API_KEY` automatically.
4. Wait for the Docker build to finish, then open the service URL.
5. Scan the QR code from the dashboard to authenticate WhatsApp.

The Blueprint mounts a persistent 1 GB disk at `/app/data`, which stores the WhatsApp session and application data. A persistent disk is normally required on paid Render services; verify disk support for your Render plan.

Set your API key locally for the Python SDK:

```bash
export WHATSFLOW_BASE_URL="https://your-service.onrender.com"
export WHATSFLOW_API_KEY="the-generated-api-key"
python whatsflow.py
```

Do not put API keys in source files or commit `.env`.

---

## ☁️ Always-on VPS deployment

Free application-hosting tiers commonly sleep or discard local files, so they are not suitable for a continuously connected WhatsApp Web session. For an always-on setup, use an always-free VPS if one is available to your account and region (for example, Oracle Cloud Free Tier; availability and free-tier terms can change).

This deployment uses Docker Compose, keeps WhatsApp authentication and app data in a persistent volume, and binds the dashboard to localhost rather than exposing it publicly. Use a private access layer such as Tailscale to reach it securely.

1. Create an Ubuntu VPS with enough memory to run Node.js and headless Chromium. Install Docker Engine and the Docker Compose plugin.
2. Clone this repository on the VPS and create the environment file:

   ```bash
   cp .env.example .env
   ```

3. Generate a strong API key and put it in `.env` as `API_KEY`:

   ```bash
   openssl rand -hex 32
   ```

   Keep `.env` private; do not commit it or share the generated key.
4. Build and start WhatsFlow:

   ```bash
   docker compose up -d --build
   docker compose logs -f whatsflow
   ```

5. Install and sign in to Tailscale on the VPS and the devices you will use. Use Tailscale Serve to securely publish `http://127.0.0.1:3000` to your tailnet, then open the HTTPS address it provides and connect WhatsApp by scanning the QR code.

The Compose file automatically restarts the container and stores WhatsApp session files, schedules, and app data in the `whatsflow-data` volume. Do not use `docker compose down -v` unless you intend to delete that data and pair WhatsApp again. Leave port `3000` closed in the VPS firewall; the dashboard is intended to be reached through the private access layer.

This requires creating and configuring the VPS account yourself. A provider's free tier is subject to its capacity, eligibility, and policy limits, so uninterrupted free service cannot be guaranteed.

---

## 📖 REST API Documentation

WhatsFlow exposes a RESTful API for external software integration.

### Authentication
If `API_KEY` is configured in your `.env`, pass the key in the request header:
```http
x-api-key: your_secret_api_key
```

### Endpoints Overview

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/v1/status` | Get current WhatsApp Web connection state |
| `POST` | `/api/v1/connect` | Trigger WhatsApp client initialization / QR generation |
| `POST` | `/api/v1/logout` | Disconnect current WhatsApp Web session |
| `POST` | `/api/v1/send-message` | Send message or file attachment to a phone number |
| `POST` | `/api/v1/bulk-send` | Create and execute a bulk message campaign |
| `GET` | `/api/v1/campaigns` | List all active and past campaigns |
| `POST` | `/api/v1/campaigns/:id/pause` | Pause an in-progress campaign |
| `POST` | `/api/v1/campaigns/:id/resume` | Resume a paused campaign |
| `GET` | `/api/v1/templates` | List all saved message templates |
| `POST` | `/api/v1/templates` | Save a new message template |
| `GET` | `/api/v1/logs` | Fetch real-time system audit logs |

---

### Code Examples

#### Send Message via cURL
```bash
curl -X POST http://localhost:3000/api/v1/send-message \
  -H "Content-Type: application/json" \
  -H "x-api-key: $API_KEY" \
  -d '{
    "to": "14155552671",
    "message": "Hello from WhatsFlow REST API!"
  }'
```

#### Send Message via Python
```python
import requests

url = "http://localhost:3000/api/v1/send-message"
headers = {
    "x-api-key": "your-generated-api-key",
    "Content-Type": "application/json"
}
payload = {
    "to": "14155552671",
    "message": "Hello from Python automation!"
}

response = requests.post(url, json=payload, headers=headers)
print(response.json())
```

#### Send Message via Node.js / Fetch
```javascript
const response = await fetch('http://localhost:3000/api/v1/send-message', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'x-api-key': 'your-generated-api-key'
  },
  body: JSON.stringify({
    to: '14155552671',
    message: 'Hello from Node.js!'
  })
});
const data = await response.json();
console.log(data);
```

---

## 📂 Project Structure

```
whatsflow/
├── src/
│   ├── server.js               # Express & Socket.io server entrypoint
│   ├── routes/
│   │   └── api.js              # REST API routing logic & authentication
│   ├── services/
│   │   ├── whatsappService.js  # whatsapp-web.js engine integration & QR handler
│   │   ├── campaignService.js  # Bulk message campaign worker & rate limiter
│   │   └── templateService.js  # Template management and persistence logic
│   └── public/                 # Web Dashboard SPA static frontend
│       ├── index.html          # Dashboard markup
│       ├── css/
│       │   └── styles.css      # Dark mode glassmorphism UI styling
│       └── js/
│           └── app.js          # Client-side Socket.io & REST UI controller
├── data/                       # Persistent sessions, logs, and template store
├── .env.example                # Example environment variables
├── package.json                # Project dependencies and script definitions
├── LICENSE                     # MIT License
└── README.md                   # Project documentation
```

---

## 🛡️ Best Practices & Anti-Ban Tips

1. **Avoid Aggressive Spooling**: Keep `DEFAULT_DELAY_MIN` at 3000ms+ and `DEFAULT_DELAY_MAX` at 7000ms+. Sending 100s of messages per minute from a fresh WhatsApp number risks spam flagging.
2. **Use Template Variables**: Varying message content using dynamic variables (`{name}`, `{order_id}`) makes bulk messages unique and less prone to automated spam detection.
3. **Warm Up New Numbers**: Gradually increase your daily message volume when using new phone numbers.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!
Feel free to check out the [Issues](https://github.com/your-username/whatsflow/issues) page.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](./LICENSE) for more details.
# website
