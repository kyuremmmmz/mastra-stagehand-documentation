# Mastra + Stagehand + Browserbase Tutorial

## Introduction

This tutorial will teach you how to build an AI-powered browser QA automation agent using:

* Mastra
* Stagehand
* Playwright
* Browserbase
* OpenAI

By the end of this guide, you will be able to:

* Automate browser testing
* Run AI-driven QA checks
* Create autonomous browser agents
* Execute login flows automatically
* Detect broken UI elements
* Extract browser console errors
* Run cloud browser sessions

---

# What Each Tool Does

| Tool        | Purpose                                    |
| ----------- | ------------------------------------------ |
| Mastra      | AI agent orchestration                     |
| Stagehand   | AI browser control layer                   |
| Playwright  | Browser automation engine                  |
| Browserbase | Cloud browser infrastructure               |
| OpenAI      | Reasoning + natural language understanding |

---

# Architecture Overview

```txt
Mastra Agent
    ↓
Stagehand
    ↓
Playwright
    ↓
Browserbase
    ↓
Real Browser Session
```

---

# Prerequisites

You should already have:

* Node.js installed
* npm or pnpm
* OpenAI API key
* Browserbase account

Recommended:

* VS Code
* TypeScript knowledge
* Basic Playwright understanding

---

# Step 1 — Create the Project

Create a new project:

```bash
mkdir ai-browser-qa
cd ai-browser-qa
npm init -y
```

---

# Step 2 — Install Dependencies

Install the required packages:

```bash
npm install @mastra/core @browserbasehq/stagehand playwright dotenv
```

If you are using TypeScript:

```bash
npm install -D typescript ts-node @types/node
```

Initialize TypeScript:

```bash
npx tsc --init
```

---

# Step 3 — Create Browserbase Account

Go to:

* [https://www.browserbase.com](https://www.browserbase.com)

Create:

* API key
* Project ID

You will use them in your `.env` file.

---

# Step 4 — Create Environment Variables

Create a `.env` file:

```env
OPENAI_API_KEY=your_openai_key
BROWSERBASE_API_KEY=your_browserbase_key
BROWSERBASE_PROJECT_ID=your_project_id
```

---

# Step 5 — Create the QA Agent

Create:

```txt
src/index.ts
```

Add this code:

```ts
import 'dotenv/config';

import { Stagehand } from '@browserbasehq/stagehand';

async function main() {
  const stagehand = new Stagehand({
    env: 'BROWSERBASE',
    apiKey: process.env.BROWSERBASE_API_KEY!,
    projectId: process.env.BROWSERBASE_PROJECT_ID!,
    verbose: 1,
    modelName: 'gpt-5-mini',
  });

  await stagehand.init();

  const page = stagehand.page;

  await page.goto('https://example.com');

  await page.act('Click the login button');

  await page.act('Fill the email field with admin@test.com');

  await page.act('Fill the password field with password123');

  await page.act('Submit the login form');

  const dashboardVisible = await page.observe(
    'Check if dashboard loaded successfully'
  );

  console.log(dashboardVisible);

  await stagehand.close();
}

main();
```

---

# Step 6 — Run the Agent

Run:

```bash
npx ts-node src/index.ts
```

Your AI agent will:

* Open a browser
* Navigate to the website
* Click buttons
* Fill forms
* Submit login
* Verify the result

---

# Understanding Stagehand

Stagehand gives AI semantic browser actions.

Instead of:

```ts
await page.locator('#login-btn').click();
```

You can do:

```ts
await page.act('Click the login button');
```

This reduces:

* brittle selectors
* failing tests
* maintenance burden

---

# Important Stagehand Methods

## page.act()

Executes an AI browser action.

Example:

```ts
await page.act('Click the checkout button');
```

---

## page.observe()

Checks or inspects the UI.

Example:

```ts
await page.observe('Find broken buttons');
```

---

## page.extract()

Extracts structured information.

Example:

```ts
const errors = await page.extract(
  'Extract all console errors'
);
```

---

# Example — Automated QA Flow

```ts
await page.goto('https://my-app.com');

await page.act('Login with valid credentials');

await page.observe('Check if navigation menu exists');

await page.observe('Check for broken images');

await page.extract('Extract console errors');
```

---

# Adding Mastra

Mastra helps orchestrate workflows and agents.

Install:

```bash
npm install @mastra/core
```

Example:

```ts
import { Agent } from '@mastra/core';

const qaAgent = new Agent({
  name: 'qa-agent',
  instructions: `
    You are a senior QA engineer.

    Test:
    - login flow
    - dashboard
    - forms
    - console errors
    - responsiveness
  `,
});
```

Mastra can coordinate:

* multiple browser sessions
* retry logic
* workflows
* memory
* reporting
* AI decision making

---

# Real QA Use Cases

## Login Testing

```ts
await page.act('Try invalid login credentials');
```

---

## Checkout Testing

```ts
await page.act('Complete checkout process');
```

---

## Broken UI Detection

```ts
await page.observe('Find broken UI components');
```

---

## Form Validation

```ts
await page.observe('Check validation messages');
```

---

## Console Error Monitoring

```ts
await page.extract('Extract JavaScript errors');
```

---

# Local vs Browserbase

| Local Browser          | Browserbase            |
| ---------------------- | ---------------------- |
| Runs on your machine   | Cloud browsers         |
| Limited scaling        | Massive scaling        |
| Manual infrastructure  | Managed infrastructure |
| Harder debugging       | Session replay         |
| Harder parallelization | Parallel sessions      |

---

# Why AI Browser QA Is Powerful

Traditional testing:

```txt
Strict selectors
Hardcoded flows
Brittle tests
```

AI browser testing:

```txt
Natural language actions
Semantic understanding
Adaptive workflows
```

Example:

```ts
await page.act('Find and click the pricing page');
```

The AI understands intent instead of exact selectors.

---

# Production Recommendations

Best setup:

| Task                    | Recommended Tool |
| ----------------------- | ---------------- |
| Stable regression tests | Playwright       |
| AI exploratory testing  | Stagehand        |
| Agent workflows         | Mastra           |
| Browser infrastructure  | Browserbase      |

---

# Example Folder Structure

```txt
src/
 ├── agents/
 │    └── qa-agent.ts
 │
 ├── workflows/
 │    └── login-flow.ts
 │
 ├── tests/
 │    └── checkout.ts
 │
 ├── utils/
 │    └── reports.ts
 │
 └── index.ts
```

---

# Debugging Tips

## Enable Verbose Logs

```ts
verbose: 1
```

---

## Use Browser Replay

Browserbase lets you:

* replay sessions
* inspect browser recordings
* debug failures visually

---

## Run Headed Mode Locally

```ts
headless: false
```

Useful for debugging.

---

# Advanced Ideas

You can build:

* AI QA Engineer
* Autonomous Testing Agents
* Browser Copilots
* AI Customer Support Agents
* Automated Web Operators
* Multi-agent browser systems

---

# Example Advanced Flow

```ts
await page.goto('https://staging.myapp.com');

await page.act('Login as admin');

await page.observe('Check for accessibility issues');

await page.observe('Check if charts rendered properly');

await page.extract('Extract failed network requests');

await page.act('Generate bug reproduction steps');
```

---

# Final Thoughts

Mastra + Stagehand + Browserbase is one of the strongest modern stacks for AI browser automation.

This stack is especially useful for:

* startups
* SaaS platforms
* AI agents
* browser automation
* QA systems
* autonomous workflows

Traditional automation is still important, but AI browser agents dramatically improve:

* exploratory testing
* resilience
* adaptability
* semantic interaction
* autonomous workflows

---

# Useful Resources

## Official Websites

Mastra:

[https://mastra.ai](https://mastra.ai)

Stagehand:

[https://github.com/browserbase/stagehand](https://github.com/browserbase/stagehand)

Browserbase:

[https://www.browserbase.com](https://www.browserbase.com)

Playwright:

[https://playwright.dev](https://playwright.dev)

---

# Next Steps

After learning the basics, try building:

1. AI login tester
2. Autonomous checkout bot
3. AI bug reporter
4. Browser monitoring agent
5. Accessibility QA agent
6. Visual regression agent
7. Multi-step SaaS testing agent

---

# End
