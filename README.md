# AI Lead Triage Agent

An n8n workflow that reads every inbound lead with an LLM, classifies it, logs it to Google Sheets and alerts the team on Slack when it's urgent.

**[Watch the 90-second demo](VIDEO_LINK)**

![Workflow](screenshots/workflow.png)

## The problem

Small businesses receive enquiries through website forms, email and listing sites. Someone has to read each one and decide whether it's a real lead, a support issue or spam, how urgent it is and what to reply. In practice, hot leads wait hours for an answer, spam buries the important messages, and nothing gets tracked consistently.

## What this agent does

1. **Captures** a lead from a web form, or a batch of leads from a Google Sheet for testing
2. **Classifies** it with an LLM:
   - **Category:** Hot lead, Warm lead, Cold lead, Support, Partnership, Spam or Other
   - **Priority:** High, Medium or Low
   - A one-line **summary** and a **suggested first reply**
3. **Logs** every lead to Google Sheets, which works as a lightweight CRM
4. **Alerts** the team on Slack within seconds when the priority is High

| Google Sheet (CRM) | Slack alert |
|---|---|
| ![Google Sheet](screenshots/sheet.png) | ![Slack alert](screenshots/slack.png) |

## How it works

```
Form / sample sheet → Lead (normalize) → Loop (one lead at a time)
  → Classify lead (AI) → Save to Google Sheet → High priority?
  → Slack alert (if High) → Wait → next lead
```

| Node | What it does |
|---|---|
| On form submission | n8n-hosted form for live leads |
| Trigger manually + Get row(s) in sheet | Runs the 12 sample leads in one click |
| Lead | Normalizes fields from any source into Name, Email, Company and Message |
| Loop Over Items + Wait | Processes one lead at a time to stay within the model's rate limits |
| Classify lead (AI) | Basic LLM Chain with a Groq chat model and a Structured Output Parser |
| Save to Google Sheet | Appends one row per lead |
| High priority? | Routes only urgent leads onward |
| Slack alert | Posts the name, category, summary and suggested reply |

The full prompt is in [`prompts/system-prompt.md`](prompts/system-prompt.md).

## Key design decisions

- **Structured output:** the LLM must return four fixed fields, so later nodes never have to parse free text.
- **Business rules written into the prompt:** for example, a lead only counts as "Hot" if they state a budget or a deadline. Asking for a quote doesn't count.
- **Temperature 0:** the same lead always gets the same label.
- **One front door:** every lead source passes through the Lead node, so new channels (email, WhatsApp, a CRM) plug in without changing anything downstream.
- **Rate-limit safe:** the loop and wait keep a free-tier model under its per-minute token limit.
- **Human in the loop:** suggested replies are drafts for a person to review. Nothing is sent to the customer automatically.
- **Model-agnostic:** swap Groq for OpenAI or Claude by replacing one node.

## Results on test data

Tested on 12 fictional leads covering every category.

- Correctly labelled: **[X]/12**
- Time per lead: about **[N] seconds**, including the rate-limit wait

## Run it yourself

1. Import `workflow/ai-lead-triage-agent.json` into n8n (**⋯ → Import from File**).
2. Create a Google Sheet with these headers in row 1:
   `Timestamp | Name | Email | Company | Message | Category | Priority | Summary | Suggested Reply`
3. Add a second tab called **Sample Leads** by importing `sample-data/sample_leads.csv`.
4. Connect your credentials: Groq (a free API key from console.groq.com), Google Sheets and Slack.
5. Select your sheet in both Google Sheets nodes and your channel in the Slack node.
6. Click **Execute workflow** to process the sample leads, or open the form URL to submit a live lead.

## Ideas for extending it

- Gmail, Outlook or WhatsApp as lead sources
- HubSpot or Pipedrive instead of Google Sheets
- An automatic Gmail draft reply for hot leads
- A daily Slack summary of all leads by category

## Repository structure

```
ai-lead-triage-agent/
├── README.md
├── workflow/ai-lead-triage-agent.json
├── prompts/system-prompt.md
├── sample-data/sample_leads.csv
└── screenshots/
    ├── workflow.png
    ├── sheet.png
    └── slack.png
```

All sample leads are fictional.

## About

Built by **Ashutosh Kushwaha**, an AI automation and data engineer. I build AI agents, chatbots and data workflows that save small teams hours every week.

- Upwork: [UPWORK_PROFILE_LINK]
- LinkedIn: [linkedin.com/in/ashutosh-kushwaha333](https://linkedin.com/in/ashutosh-kushwaha333)
