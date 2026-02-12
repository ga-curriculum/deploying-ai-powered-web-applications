# DEPLOYING AI-POWERED WEB APPLICATIONS

**Session Time:** 120 minutes

---

## Table of Contents

1. From Localhost to Production
2. The Deployment Pipeline (CI/CD)
3. Managing Secrets in Production
4. Monitoring API Usage and Costs
5. Lab: Deploying an AI Web App to Render
6. Wrap-Up and Reflection
7. Resources

---

## Module Overview

In this module, learners deploy AI web applications to production, manage API keys securely, and monitor performance in live environments. Up until now, your application has lived on `localhost`, safe and isolated on your machine. We will now move it to the public web using cloud platforms, ensuring that while the app is public, your expensive API keys remain private.

---

## Learning Objectives

By the end of this module, participants will be able to:

1. **Deploy AI-integrated web applications** using a cloud provider (Render) and version control (GitHub).
2. **Configure production-grade security** by properly setting environment variables in the cloud dashboard, distinct from local `.env` files.
3. **Monitor real-time API performance and usage** to prevent cost overruns and detect traffic spikes.

---

## Session Breakdown

| Segment | Topic | Duration (minutes) |
| --- | --- | --- |
| 1 | From Localhost to Production | 20 |
| 2 | The Deployment Pipeline (CI/CD) | 20 |
| 3 | Managing Secrets in Production | 25 |
| 4 | Monitoring API Usage and Costs | 25 |
| 5 | Lab: Deploying an AI Web App | 30 |

---

## 1. From Localhost to Production

"It works on my machine" is a famous developer phrase. Moving to production introduces new challenges.

### Key Differences

| # | **Localhost** | **Production** |
| --- | --- | --- |
| **Url** | `http://localhost:3000` | `https://my-ai-app.onrender.com` |
| **Environment** | Your laptop's RAM and CPU | A Linux container in a data center |
| **Secrets** | Stored in a local `.env` file | **Cannot** use `.env` files (because they are `.gitignored`) |

---

## 2. The Deployment Pipeline (CI/CD)

Modern deployment connects your code repository (GitHub) directly to your hosting provider (Render). This creates a **Continuous Deployment** pipeline.

### The Flow

1. **Push:** You save changes and push them to GitHub.
2. **Trigger:** Render detects the new commit.
3. **Build:** Render downloads your code, runs `npm install`, and builds the app.
4. **Deploy:** If the build succeeds, the new version goes live.

```mermaid
graph LR
    Dev[Developer Laptop] -->|git push| GitHub[GitHub Repo];
    GitHub -->|Webhook Trigger| Render[Render Cloud];
    subgraph Render Pipeline
        Render -->|npm install| Build[Build Phase];
        Build -->|Start Server| Deploy[Live URL];
    end
    Deploy -->|Access| User[Public User];

```

---

## 3. Managing Secrets in Production

This is the most critical step for AI applications. Since we strictly added `.env` to our `.gitignore` file in Module 2, the production server has **no API keys** when it first downloads your code.

### The Consequence

If you deploy without configuring secrets, your app will crash or return `401 Unauthorized` errors from OpenAI, because `process.env.OPENAI_API_KEY` will be `undefined`.

### The Solution: Environment Variables Dashboard

Cloud providers have a dedicated "Environment" tab. You must manually copy your keys here.

* **Key:** `OPENAI_API_KEY`
* **Value:** `sk-proj-12345...` (The actual secret string)

---

## 4. Monitoring API Usage and Costs

Once your app is public, anyone can use it. If a bot starts spamming your chatbot, your OpenAI bill will explode.

### Monitoring Tools

1. **Render Dashboard:** Shows **Server Metrics** (CPU, RAM). If your server crashes due to traffic, you see it here.
2. **OpenAI Dashboard:** Shows **Token Usage**.
* *Usage Limits:* Always set a hard monthly cap (e.g., $10) in your OpenAI billing settings.
* *Rate Limits:* Your Node.js server should implement logic to limit how many requests a single IP address can make per minute.



---

## 5. Lab: Deploying an AI Web App

**Objective:** Deploy a working AI web app to Render and monitor API calls and latency.

### Step 1: Prepare for Deployment

1. Ensure your `package.json` has a `start` script (e.g., `"start": "node server.js"`).
2. Push your latest code to a public GitHub repository.

### Step 2: Configure Render

1. Log in to Render and click **New +** -> **Web Service**.
2. Connect your GitHub repository.
3. **Build Command:** `npm install`
4. **Start Command:** `npm start`

### Step 3: Add Secrets (CRITICAL)

1. Scroll down to the **Environment Variables** section.
2. Add Variable:
* Key: `OPENAI_API_KEY`
* Value: *[Paste your key from the OpenAI dashboard]*


3. Click **Create Web Service**.

### Step 4: Verification

1. Wait for the build to finish (Green "Live" badge).
2. Visit your new `.onrender.com` URL.
3. Test the AI feature.
4. **Postman Test:** Send a request to your *public* URL (`https://your-app.onrender.com/api/chat`) to verify the API is responding correctly over the internet.

---

## 6. Wrap-Up and Reflection

**Reflection Questions:**

1. Why did we not just upload the `.env` file to GitHub? (Security/Leaked Keys).
2. If your app suddenly stops working but the server is "Green/Live," where is the first place you should check? (Logs for logic errors or 401 API errors).

---

## 7. Resources

* [Render Documentation](https://www.google.com/search?q=https://render.com/docs)
* [OpenAI Usage Dashboard](https://www.google.com/search?q=https://platform.openai.com/usage)
* [GitHub Guides](https://www.google.com/search?q=https://guides.github.com/)