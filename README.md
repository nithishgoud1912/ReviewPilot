# ReviewPilot 🚀

ReviewPilot is a fully automated, AI-powered code review pipeline built on **n8n**. Every time you push code to GitHub, the pipeline reads the changes, performs deep AI analysis across multiple dimensions, runs deterministic safety checks, and emails you a beautifully styled HTML report—completely hands-free.

---

## 👁️ The Core Idea
No manual intervention required. By simply running a `git push` to your repository, ReviewPilot triggers, reviews your code quality, identifies potential bugs, audits security vulnerabilities, scans for hardcoded secrets, and delivers a premium email summary directly to your inbox.

```mermaid
graph TD
    A[GitHub Push Event] -->|Webhook| B[GitHub Webhook Node]
    B --> C[Extract Commit Info]
    C --> D[Fetch Diff via GitHub API]
    D --> E[Build Analysis Tasks]
    D --> H[Regex Secret Scanner (Parallel)]
    E --> F[HTTP Request to Groq (3x loop)]
    F --> G[Parse AI Results]
    G --> I[Combine For Email]
    H --> I
    I --> J[Gmail Node (Send HTML Email)]
    
    style A fill:#f9f,stroke:#333,stroke-width:2px
    style B fill:#bbf,stroke:#333,stroke-width:2px
    style F fill:#bfb,stroke:#333,stroke-width:2px
    style H fill:#fbb,stroke:#333,stroke-width:2px
    style J fill:#f96,stroke:#333,stroke-width:2px
```

---

## 🔄 End-to-End Data Flow

Here is exactly how the ReviewPilot pipeline processes your code pushes, step-by-step:

### 1. Trigger: GitHub Webhook ➔ n8n
A webhook configured on your GitHub repository (e.g., `nithishgoud1912/n8n-test`) fires whenever a new commit is pushed. It delivers a raw JSON payload containing commit metadata, pusher details, and repository state directly to n8n's **Webhook** node.

### 2. Extract Commit Info (Code Node)
Pulls crucial fields from the raw payload:
* Repository Name (`repoName`)
* Committer Name (`pusher`)
* Total Commit Count (`commitCount`)
* Summary of Commit Messages (`summaryText`)
* Changed Files (`filesChangedText` and `filesChangedCount`)

This acts as the pipeline's metadata foundation.

### 3. Fetching the Diff (HTTP Request Node)
Since the webhook payload only lists file names, this node makes an authenticated HTTP request to the GitHub API using a **Personal Access Token (PAT)**. It retrieves the exact file patches—the actual lines added or removed (`+`/`-`)—which are essential for code analysis and secret scanning.

### 4. Build Analysis Tasks (Code Node)
This is the restructured, highly scalable core of the system. Instead of configuring a separate n8n node for every analysis type, a single JavaScript node generates an array of task objects:
* **Quality**: Standard code styling, logic structure, and readability.
* **Bugs**: Identifies null pointer risks, edge cases, and performance regressions.
* **Security**: Evaluates input sanitization, auth validation, and API handling.

Each task includes its target JSON schema, custom guidelines, and a dynamically-assembled prompt with safe JS template literals (preventing JSON-escaping bugs). It also auto-detects the files' programming languages to make prompts language-aware.

### 5. HTTP Request ➔ Groq (AI Execution)
Calls `api.groq.com` using the fast, powerful **llama-3.3-70b-versatile** model. Because the task node output 3 distinct items (Quality, Bugs, Security), n8n automatically runs this HTTP node 3 times in a loop. Prompt parameters are safely stringified (`JSON.stringify(...).slice(1,-1)`) to guarantee valid JSON formatting.

### 6. Parse AI Results (Code Node)
Takes the 3 raw JSON responses returned from Groq, removes any markdown code fences (e.g., ```json ... ```) added by the LLM, parses the content back into clean JavaScript objects, and packages them into a single consolidated results object keyed by analysis type.

### 7. Regex Secret Scanner (Parallel Branch - Code Node)
In parallel to the LLM analysis, a regex-based scanner scans the raw diff patches for deterministic patterns. It acts as an absolute safety net to catch:
* Hardcoded API Keys & Tokens
* AWS Access Keys & Secrets
* Passwords & Private SSH Keys
This ensures immediate detection even if an LLM is experiencing an outage or misses a token.

### 8. Combine For Email (Code Node)
Gathers the results from the **Extract Commit Info**, **Parse AI Results**, and **Regex Scanner** nodes using explicit name-based lookups (replacing legacy merge nodes that became too complex to maintain). 
It compiles them into a premium, styled responsive HTML template featuring:
* A colorful top header banner.
* Dynamic severity badges (**HIGH** 🔴, **MEDIUM** 🟠, **LOW** 🟢).
* Dedicated card sections for Commits, File Diff lists, and individual Code Quality, Bugs, AI Security, and Regex findings.

### 9. Gmail Node
Transmits the final HTML report immediately as an email. It uses HTML-enabled delivery and a dynamic, descriptive subject line featuring the repository name and commit summaries.

---

## 🛠️ Local Setup Guide

Follow these steps to run ReviewPilot locally using Docker and tunnel webhooks from GitHub.

### Prerequisites
* [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running.
* [ngrok](https://ngrok.com/) installed (to expose your local n8n instance to the internet).

### Step 1: Prepare the Environment
1. Clone this repository locally.
2. Copy the `.env.example` file to `.env`:
   ```bash
   cp .env.example .env
   ```
3. Open `.env` and fill in the parameters:
   * `GITHUB_TOKEN`: Your GitHub Personal Access Token (PAT). Create one in [GitHub Developer Settings](https://github.com/settings/tokens) with `repo` scopes.

### Step 2: Spin up n8n with Docker Compose
Start n8n in detached mode:
```bash
docker compose up -d
```
n8n will be running at `http://localhost:5678`. The editor binds to localhost by default. A local tunnel or host-level reverse proxy can still forward traffic to this address; only change `N8N_BIND_ADDRESS` if your deployment explicitly requires it.

### Step 3: Set up ngrok Tunneling
GitHub requires a public HTTPS URL to deliver webhooks. Start an ngrok tunnel pointing to n8n's local port:
```bash
ngrok http 5678
```
1. Copy the forwarding HTTPS URL generated by ngrok (e.g., `https://xxxx.ngrok-free.dev`).
2. Add/update the `WEBHOOK_URL` environment variable inside your local `.env` with this ngrok URL.
3. Restart the containers to load the updated environment variables:
   ```bash
   docker compose down && docker compose up -d
   ```

### Step 4: Import the Workflow
1. Open `http://localhost:5678` in your browser.
2. Go to **Workflows** -> **Import from file** (top-right menu).
3. Select and import the [ReviewPilot.json](ReviewPilot.json) file.

### Step 5: Configure Credentials in n8n
Inside the n8n dashboard, set up the credentials:
1. **Gmail Node (`Send a message`)**: Authenticate via Gmail OAuth2.
2. **HTTP Request Node (Groq API Call)**: Add **Header Auth**:
   * **Name**: `Authorization`
   * **Value**: `Bearer YOUR_GROQ_API_KEY` (Get yours at the [Groq Console](https://console.groq.com/keys)).

---

## ⚓ Setting up the GitHub Webhook

To connect your GitHub repository for automated code reviews:
1. Go to your target GitHub repository -> **Settings** -> **Webhooks** -> **Add webhook**.
2. **Payload URL**: Enter your public webhook URL.
   * For active testing (manual execution in n8n): `https://xxxx.ngrok-free.dev/webhook-test/github-push`
   * For production (active workflow): `https://xxxx.ngrok-free.dev/webhook/github-push`
3. **Content type**: `application/json`
4. **Which events**: Select **Just the push event**.
5. Click **Add webhook**.

---

## 🚀 Production Hosting & Deployment

To keep ReviewPilot running 24/7 without a local ngrok tunnel, deploy n8n to a permanent host:

### Option A: Virtual Private Server (VPS)
1. Point your domain (e.g. `n8n.yourdomain.com`) to your VPS IP.
2. Install Docker & Docker Compose on the VPS.
3. Git clone this project on the VPS.
4. Set up an SSL reverse proxy (e.g., Caddy or Nginx with Let's Encrypt).
5. Set `WEBHOOK_URL` in `.env` to `https://n8n.yourdomain.com`.
6. Spin up n8n: `docker compose up -d`.

### Option B: Cloud Containers (Railway / Render)
* **Railway**: Create an app, link your GitHub repository, define your environment variables (using the keys in `.env.example`), and deploy. Railway will handle port-forwarding and SSL automatically.
* **Render**: Deploy as a Web Service. Attach a persistent disk volume to `/home/node/.n8n` to preserve your workflow database.
