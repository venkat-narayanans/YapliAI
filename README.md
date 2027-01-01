<a href=".github/readme/model.stl">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset=".github/readme/hero-still.webp">
    <img src=".github/readme/hero.webp" width="100%" alt="A phone on a stand: a customer asks to book and red reply bubbles pop out with the answer, beside six numbered blocks">
  </picture>
</a>

<p align="center"><sub>Click the scene to open it as a 3D model you can turn and zoom.</sub></p>

# Yapli AI

**An AI employee on WhatsApp for local businesses, awake 24/7.** It captures leads, answers customers in under 5 seconds, books appointments, chases unpaid invoices, and wins back quiet customers.

Made for salons, clinics, consultants, auto repair shops and contractors. Runs on **n8n**, the **Meta WhatsApp Cloud API** and **Google Gemini**.

## Six blocks, six jobs

| | Job | When it runs |
|:---:|---|---|
| **1** | Answers every message, voice note and photo | The moment one arrives |
| **2** | Follows up with people who asked the price but didn't book | Hourly |
| **3** | Reminds tomorrow's customers | Daily, 6 pm |
| **4** | Chases unpaid invoices, politely and then firmly | Daily, 11 am |
| **5** | Brings back customers who haven't visited in 60 days | Mondays, noon |
| **6** | Sends the owner the day's numbers | Daily, 10 pm |

## Open it up

<details>
<summary><b>What's in the box</b></summary>
<br>

1. **6 Automated Business Workflows** running in n8n.
2. **Multi-Tenant Client Provisioner** (`provision_client.js`) that deploys a new client setup in under 10 seconds.
3. **Modern Web Platform & Owner Dashboard** (`web/index.html`) featuring an interactive WhatsApp simulator, ROI calculator, and real-time CRM controls.
4. **Production Deployment Suite** (`docker-compose.prod.yml`, Caddy SSL reverse proxy, and system architecture guides).

</details>

<details>
<summary><b>The six automations in detail</b></summary>
<br>

| Engine | Name | Trigger | Description |
| :---: | :--- | :--- | :--- |
| **01** | **WhatsApp AI Receptionist** | Inbound WhatsApp Webhook | Multi-language AI receptionist powered by Gemini 3.8 Flash. Transcribes voice notes, reads product photos, answers FAQs from Google Sheets, and saves qualified leads. |
| **02** | **Smart Follow-Up Engine** | Cron (Hourly) | Auto-nudges warm leads who asked for prices but didn't book. Adapts dynamically inside and outside WhatsApp's 24-hour window. |
| **03** | **No-Show Killer (Reminders)** | Daily (6:00 PM) | Dispatches interactive WhatsApp reminders for tomorrow's bookings with 1-tap `[Confirm]` and `[Reschedule]` buttons. |
| **04** | **Payment & Invoice Chaser** | Daily (11:00 AM) | 3-stage automated payment reminder sequence (Friendly → Firm → Final Notice) with instant payment links. |
| **05** | **Broadcast Revival (Win-Back)** | Weekly (Monday Noon) | Re-engages customers who haven't visited in 60+ days with personalized offers in rate-limited batches. |
| **06** | **Daily Owner Digest** | Daily (10:00 PM) | Sends the business owner a WhatsApp executive briefing with today's revenue, new leads, and tomorrow's calendar. |

</details>

<details>
<summary><b>Architecture</b></summary>
<br>

```
               [ WhatsApp Customer ]
                        │
                        ▼
           [ Meta WhatsApp Cloud API ]
                        │
                        ▼ (Public Webhook)
         [ n8n Workflow Automation Hub ]
          ├── WF1: AI Receptionist (Gemini 3.8 Flash)
          ├── WF2: Smart Follow-Up
          ├── WF3: Appointment Reminders
          ├── WF4: Payment Chaser
          ├── WF5: Customer Win-Back
          └── WF6: Nightly Owner Digest
                        │
       ┌────────────────┴────────────────┐
       ▼                                 ▼
[ Google Sheets CRM ]           [ Owner Operations Hub ]
(5-Tab Database)                (Web Platform: Port 3000)
```

</details>

<details>
<summary><b>Run it yourself</b></summary>
<br>

### 1. Prerequisites
- Node.js 18+
- Docker & Docker Compose (for local or cloud n8n deployment)
- Meta WhatsApp Cloud API Account
- Google Gemini API Key

### 2. Installation
```bash
# Clone the repository
git clone https://github.com/venkat-narayanans/YapliAI.git
cd YapliAI

# Install dependencies
npm install

# Configure environment
cp .env.prod.example .env
```

### 3. Start Local Web Platform & Dashboard
```bash
npm start
# Opens at: http://localhost:3000
```

### 4. Test Workflows
```bash
# Run unified test suite
npm test

# Test a specific workflow (1 to 6)
npm run test:1
```

### 5. Multi-Tenant Client Onboarding & Management

#### A. Interactive CLI Onboarding (5 Questions)
```bash
# Answer 5 prompts to register and deploy a client in 10s:
npm run onboard

# Dry-run validation without deploying to n8n:
npm run onboard:dry
```

#### B. Client Management CLI
```bash
# List all registered clients with status & tier:
npm run clients

# View business MRR and conversion stats:
npm run clients:stats

# View detailed config for a client:
node clients.js info glow_studio

# Pause or Resume all workflows for a client:
node clients.js deactivate glow_studio
node clients.js activate glow_studio
```

#### C. Web Agency Hub (Browser GUI)
Open `http://localhost:3000` and click **Agency Clients** in the top navigation bar to manage all clients, view live MRR, and provision new businesses directly from the browser!

#### D. Zero-Code Client Customizations via Google Sheet
Business owners customize their own AI without bugging you:
- **FAQs, Prices & Services**: Owner edits `Business Info` tab → Gemini reads it in real-time.
- **Tone, Language & Greeting**: Owner edits `AI Settings` tab → AI instantly switches persona (e.g. from English to Tamil, or Professional to Bubbly).

</details>

<details>
<summary><b>Project structure</b></summary>
<br>

```
YapliAI/
├── clients/                  # Client configuration profiles
│   └── sample_salon.json
├── docs/                     # Production guides & onboarding kits
│   ├── CLIENT_ONBOARDING_KIT.md
│   ├── PRODUCTION_DEPLOYMENT_GUIDE.md
│   └── WHATSAPP_TEMPLATES_SETUP.md
├── templates/                # Parameterized n8n workflow templates (1-6)
├── web/                      # Web platform & owner dashboard
│   └── index.html            # Marketing landing page + Owner CRM
├── Caddyfile                 # Caddy reverse proxy config with automatic SSL
├── docker-compose.prod.yml   # Production Docker compose (n8n + Postgres + Caddy)
├── n8n.js                    # Programmatic n8n client & CLI
├── package.json              # NPM scripts and configuration
├── provision_client.js       # Client onboarding CLI
├── server.js                 # Lightweight HTTP server
├── test.js                   # Unified workflow test harness
└── workflow[1-6].json        # Base workflow configurations
```

</details>

## License

MIT License. Built by the Yapli AI Team.
