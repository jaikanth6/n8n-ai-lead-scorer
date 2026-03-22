# AI Lead Scorer & Router

An n8n workflow that receives inbound leads via webhook, enriches them with company data, uses GPT-4o to score and qualify each lead (0-100), and routes them to the right team with full audit logging.

```
                        AI Lead Scorer & Router
 ___________________________________________________________________

  Webhook ──> Normalize ──> Enrich ──> IF ──> AI Score ──> Route
                            (Apollo)   |                    |
                                       |        ┌──────────┼──────────┐
                                       |        |          |          |
                                       |      HIGH       MEDIUM      LOW
                                       |    (80-100)    (40-79)    (0-39)
                                       |       |          |          |
                                       |     Slack      Email     No-Op
                                       |       |          |          |
                                       |       └──────────┼──────────┘
                                       |                  |
                                       |            Google Sheets
                                       |              (log all)
                                       |                  |
                                       └──> Error ──> Slack + Sheet
 ___________________________________________________________________
```

## Features

- **Webhook intake** - POST leads from any source (forms, CRM, Zapier, Make)
- **Data enrichment** - Apollo.io lookup for company size, industry, revenue, LinkedIn
- **AI scoring** - GPT-4o with a detailed rubric scores leads 0-100 across four dimensions
- **Smart routing** - Switch node sends high leads to Slack, medium leads to email nurture, low leads to log-only
- **Full audit trail** - Every lead logged to Google Sheets with score, reasoning, and enrichment data
- **Error handling** - Error trigger catches failures, alerts Slack, and logs to a separate error sheet
- **Retry logic** - HTTP nodes retry on failure with configurable backoff
- **Webhook response** - Returns lead ID and score to the caller synchronously

## Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         n8n Workflow                                │
│                                                                     │
│  ┌──────────┐   ┌───────────┐   ┌──────────────┐   ┌───────────┐  │
│  │ Webhook  │──>│ Set Fields│──>│ HTTP Request │──>│    IF     │  │
│  │ (POST)   │   │ Normalize │   │ Apollo.io    │   │ Has Data? │  │
│  └──────────┘   └───────────┘   └──────────────┘   └─────┬─────┘  │
│                                                      Yes  │  No    │
│                                                     ┌─────┴─────┐  │
│                                                     v           v  │
│                                               ┌──────────┐ ┌──────┐│
│                                               │  Merge   │ │ Set  ││
│                                               │ Enriched │ │Deflt ││
│                                               └────┬─────┘ └──┬───┘│
│                                                    └─────┬─────┘   │
│                                                          v         │
│                                                   ┌────────────┐   │
│                                                   │  OpenAI    │   │
│                                                   │  GPT-4o    │   │
│                                                   │  Score Lead│   │
│                                                   └──────┬─────┘   │
│                                                          v         │
│                                                   ┌────────────┐   │
│                                                   │   Parse    │   │
│                                                   │ AI Response│   │
│                                                   └──────┬─────┘   │
│                                                          v         │
│                                                   ┌────────────┐   │
│                                                   │   Switch   │   │
│                                                   │  by Score  │   │
│                                                   └──┬───┬───┬─┘   │
│                                            High     Mid    Low     │
│                                              v       v       v     │
│                                          ┌──────┐ ┌─────┐ ┌─────┐ │
│                                          │Slack │ │Email│ │NoOp │ │
│                                          │Alert │ │Nurt│ │     │ │
│                                          └──┬───┘ └──┬──┘ └──┬──┘ │
│                                             v        v       v    │
│                                          ┌──────────────────────┐  │
│                                          │    Google Sheets     │  │
│                                          │    (Lead Log)        │  │
│                                          └──────────┬───────────┘  │
│                                                     v              │
│                                          ┌──────────────────────┐  │
│                                          │  Respond to Webhook  │  │
│                                          │  (return score+ID)   │  │
│                                          └──────────────────────┘  │
│                                                                     │
│  ┌─────────────────── Error Handler ──────────────────────────┐    │
│  │ Error Trigger ──> Format ──> Slack #ops-alerts             │    │
│  │                          ──> Google Sheets (Error Log)     │    │
│  └────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────┘
```

## Prerequisites

| Requirement | Purpose |
|---|---|
| n8n instance (self-hosted or cloud) | Workflow runtime |
| OpenAI API key | GPT-4o lead scoring |
| Apollo.io API key | Lead/company enrichment |
| Slack Bot Token | Sales notifications + error alerts |
| Google Sheets OAuth2 | Lead and error logging |
| Customer.io API key (optional) | Email nurture sequences |

## Setup Instructions

### 1. Import the Workflow

1. Open your n8n instance
2. Go to **Workflows** > **Import from File**
3. Select `workflow.json` from this repository
4. The workflow will appear with all nodes and connections

### 2. Configure Credentials

Create these credentials in n8n (**Settings** > **Credentials**):

**OpenAI API**
- Type: OpenAI API
- API Key: Your OpenAI key (needs GPT-4o access)

**Apollo.io** (via HTTP Request node)
- Set the environment variable `APOLLO_API_KEY` in your n8n instance
- Or hardcode it in the "Enrich: Apollo Lookup" node headers

**Slack API**
- Type: Slack API
- Bot Token: Your Slack bot token (needs `chat:write` scope)
- Create channels `#sales-leads` and `#ops-alerts`

**Google Sheets OAuth2**
- Type: Google Sheets OAuth2
- Follow n8n's Google OAuth2 setup guide
- Set the environment variable `GOOGLE_SHEET_ID`

**Customer.io** (optional)
- Set the environment variable `CUSTOMERIO_API_KEY`
- Or replace the "Email: Nurture Sequence" node with your email provider

### 3. Create the Google Sheet

Create a Google Sheet with two tabs:

**Tab: Lead Log**

| lead_id | received_at | name | email | company | title | source | budget | timeline | score | priority | tier | reasoning | action | enriched_industry | enriched_company_size |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|

**Tab: Error Log**

| timestamp | workflow | node | error | execution_id |
|---|---|---|---|---|

### 4. Set Environment Variables

In your n8n instance settings or `.env` file:

```
APOLLO_API_KEY=your_apollo_api_key
GOOGLE_SHEET_ID=your_google_sheet_id
CUSTOMERIO_API_KEY=your_customerio_api_key
N8N_BASE_URL=https://your-n8n-instance.com
```

### 5. Activate and Test

1. Toggle the workflow to **Active**
2. Send a test payload:

```bash
curl -X POST https://your-n8n-instance.com/webhook/lead-intake \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Jane Smith",
    "email": "jane@techcorp.com",
    "company": "TechCorp Inc",
    "title": "VP of Engineering",
    "source": "website_form",
    "message": "Looking to automate our CI/CD pipeline for 50+ developers",
    "budget": "$50k-100k",
    "timeline": "Q2 2026"
  }'
```

3. Expected response:

```json
{
  "status": "accepted",
  "lead_id": "LEAD-12345678-A1B2",
  "score": 78,
  "tier": "medium",
  "priority": "P2",
  "message": "Lead received and scored successfully"
}
```

## Scoring Criteria

The AI scores leads across four dimensions:

| Dimension | Max Points | What It Measures |
|---|---|---|
| Company Fit | 30 | Size, industry, revenue match with ICP |
| Buyer Intent | 35 | Budget clarity, timeline urgency, message specificity |
| Decision Authority | 20 | Title/seniority and ability to sign off |
| Engagement Quality | 15 | Email domain, phone provided, lead source |

See `ai-prompts/scoring-prompt.md` for the full prompt with examples.

## Routing Rules

| Score Range | Tier | Action | Destination |
|---|---|---|---|
| 80-100 | High | Slack alert to sales team | `#sales-leads` channel |
| 40-79 | Medium | Email nurture sequence | Customer.io / email provider |
| 0-39 | Low | Log only | Google Sheets |

All tiers are logged to Google Sheets regardless of routing.

## Customization Guide

### Modify Scoring Criteria

Edit the system prompt in the **AI: Score Lead** node. The prompt uses explicit point values for each criterion. To change weights:

1. Open the node
2. Edit the system message
3. Adjust point values (ensure they still sum to 100)
4. Update the few-shot examples to match new weights

### Change Routing Thresholds

Edit the **Route by Score** Switch node:

1. Open the node
2. Modify the conditions (default: 80+ high, 40+ medium, 0+ low)
3. Add additional ranges if needed (e.g., a "warm" tier at 60-79)

### Add Enrichment Sources

The enrichment step uses Apollo.io but can be swapped or extended:

- **Clearbit**: Replace the HTTP Request URL and parse the different response format
- **LinkedIn Sales Navigator**: Add a second HTTP Request node in parallel
- **Custom CRM lookup**: Point to your internal API

### Replace Email Provider

The nurture node uses Customer.io via HTTP Request. Swap it for:

- **n8n-nodes-base.sendGrid** - SendGrid integration
- **n8n-nodes-base.mailchimp** - Mailchimp integration
- **n8n-nodes-base.hubspot** - HubSpot workflow trigger
- Any HTTP Request to your email API

### Add CRM Integration

After the Google Sheets log, add nodes for:

- **HubSpot**: Create/update contact with score as custom field
- **Salesforce**: Create lead with AI score and reasoning
- **Pipedrive**: Create deal in appropriate pipeline stage

## Sample Test Payloads

See `test-payload.json` for five sample leads covering all score ranges. Send them individually:

```bash
# High-score enterprise lead
curl -X POST http://localhost:5678/webhook/lead-intake \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Sarah Chen",
    "email": "sarah.chen@stripe.com",
    "company": "Stripe",
    "title": "VP of Engineering",
    "source": "partner_referral",
    "message": "We need to automate our deployment pipeline across 12 microservices.",
    "budget": "$100k-200k",
    "timeline": "Q2 2026",
    "phone": "+1-415-555-0142"
  }'

# Low-score casual inquiry
curl -X POST http://localhost:5678/webhook/lead-intake \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Alex K",
    "email": "alexk9924@gmail.com",
    "message": "hi, interested in learning more about automation"
  }'
```

## n8n Nodes Used

| Node | Type | Purpose |
|---|---|---|
| Webhook | `n8n-nodes-base.webhook` | Receive lead data via POST |
| Set | `n8n-nodes-base.set` | Normalize fields, parse AI output, format errors |
| HTTP Request | `n8n-nodes-base.httpRequest` | Apollo enrichment, email API |
| IF | `n8n-nodes-base.if` | Branch on enrichment success |
| Switch | `n8n-nodes-base.switch` | Route by score ranges |
| OpenAI | `@n8n/n8n-nodes-langchain.openAi` | GPT-4o lead scoring |
| Slack | `n8n-nodes-base.slack` | Sales alerts, error alerts |
| Google Sheets | `n8n-nodes-base.googleSheets` | Lead log, error log |
| Respond to Webhook | `n8n-nodes-base.respondToWebhook` | Return score to caller |
| Error Trigger | `n8n-nodes-base.errorTrigger` | Catch workflow errors |
| No-Op | `n8n-nodes-base.noOp` | Pass-through for low-score path |

## Error Handling

The workflow implements three layers of error handling:

1. **Node-level retry**: The Apollo enrichment and AI scoring nodes retry up to 2 times with 3-second backoff on transient failures.

2. **Graceful degradation**: If enrichment fails, the IF node routes to "Set Default Enrichment" which fills in "Unknown" values. The AI still scores the lead with whatever data is available.

3. **Workflow-level error trigger**: Any unhandled error fires the Error Trigger node, which formats the error details and sends them to both Slack (`#ops-alerts`) and a Google Sheets error log tab.

## Project Structure

```
n8n-ai-lead-scorer/
  workflow.json            # n8n workflow (import this)
  test-payload.json        # Sample leads for testing
  ai-prompts/
    scoring-prompt.md      # Full AI prompt with examples
  README.md                # This file
  LICENSE                  # MIT
  .gitignore
```

## License

MIT License. See [LICENSE](LICENSE).
