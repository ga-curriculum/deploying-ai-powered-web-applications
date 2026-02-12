
# Instructor Guide: Deploying AI-Powered Web Applications

## Module Overview

In this module, learners deploy AI web applications to production, manage API keys securely, and monitor performance in live environments. This is the "Capstone" of the infrastructure side of the course. It moves students from a theoretical local environment to a real-world scenario where security mistakes have financial consequences.

## Learning Objectives

By the end of this session, students will be able to:

* **Deploy AI-integrated web applications** and verify their functionality on the public web.
* **Monitor real-time API performance** and understand how to debug production issues using server logs.
* **Manage secure credentials** in a cloud environment, differentiating between build-time and run-time variables.

## Session Pacing Guide (120 Minutes total)

| Duration | Segment | Instructor Action |
| --- | --- | --- |
| **20 min** | **Local vs. Production** | Analogy: "Camping in the backyard (Local) vs. Surviving in the wilderness (Production)." Discuss SSL, public access, and persistent uptime. |
| **20 min** | **The CI/CD Pipeline** | Live Demo: Make a small text change in VS Code, push to GitHub, and watch Render automatically rebuild the site. |
| **25 min** | **Secrets Management** | **Safety Briefing:** Reiterate that `OPENAI_API_KEY` is money. Show exactly where to paste it in Render. Discuss what happens if they forget (App crashes). |
| **25 min** | **Cost & Monitoring** | Show the OpenAI "Usage" page. Teach them how to set a "Hard Limit" of $5 or $10 so they don't wake up to a surprise bill. |
| **30 min** | **Lab: Deployment** | Facilitate the lab. Expect build failures. Walk around helping students read the "Logs" tab. |

---

## Delivery Notes & Teaching Tips

### 1. The "Missing Key" Crash

* **Teaching Moment:** 90% of students will forget to add the Environment Variable on Render during the first try.
* **Don't Fix It Immediately:** Let the app deploy and fail. Then, guide them to the **Logs**. Show them the error `Error: 401 Unauthorized` or `process.env.OPENAI_API_KEY is undefined`. This teaches them how to debug production errors.

### 2. The "Public API" Risk

* **Context:** Once deployed, the URL is public.
* **Discussion:** Ask, "What stops a hacker from writing a script that hits your `/api/chat` endpoint 1,000 times a second?"
* **Answer:** Rate Limiting. While we might not implement complex Redis rate limiting today, emphasize that this is why we need monitoring.

### 3. Port Mapping

* **Technical Detail:** Render (and most clouds) dynamically assigns a port.
* **Code Check:** Ensure students' server code uses `const PORT = process.env.PORT || 3000;`. If they hardcode `3000`, the deployment will time out because Render is trying to talk to a different port.

---

## Lab Guide: Deploying an AI Web App

**Lab Objective:** Deploy a working AI web app to Render and monitor API calls and latency.

### Setup

* **Tools:** GitHub Account, Render Account, Postman.
* **Prerequisites:** A working Node.js app from previous modules pushed to GitHub.

### Common Student Issues & Solutions

* **Issue:** "Build Failed: `sh: nodemon: command not found`."
* *Solution:* They are likely using `nodemon` in their start script (`"start": "nodemon server.js"`). `nodemon` is a dev dependency. Tell them to change the start script to `"start": "node server.js"`.


* **Issue:** "Deployment is successful, but the screen is white/blank."
* *Solution:* Usually a frontend path issue. If the React build isn't serving `index.html` correctly, check the static file serving logic in Express (`app.use(express.static...)`).


* **Issue:** "My API Key isn't working."
* *Solution:* Did they re-deploy? On some platforms, changing an Environment Variable requires a manual "Redeploy" to take effect.



### Debrief Questions

At the end of the lab, ask:

1. "Now that your URL is public, send it to the person next to you. Can they use your AI credits?" (Yes, they are using your backend, which uses your key).
2. "How do we stop them?" (Authentication/Login—which is a topic for a future module).

---

## Resources for the Instructor

* **Reference:** [Render: Configure Environment Variables](https://www.google.com/search?q=https://render.com/docs/configure-environment-variables)
* **Reference:** [Node.js Best Practices for Production](https://www.google.com/search?q=https://github.com/goldbergyoni/nodebestpractices)
* **AI Prompt Bank:**
* *"My Render deploy failed with 'Exit Status 1'. What are the most common reasons for this Node.js error?"*
* *"Write a `README.md` section explaining how to run this project locally vs. in production."*