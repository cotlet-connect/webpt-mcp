# WebPT API integration and MCP server: connect WebPT to ChatGPT, Claude and any AI agent

**WebPT API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your WebPT account.** WebPT has no official MCP server and no ChatGPT or Claude app; its API is for partners only, through managed HL7 projects (checked 26 Nov 2026). Cotlet.dev connects your own signed-in WebPT account to any AI agent, so you ask in plain words and the AI helps you chase notes, authorizations, denials and no-shows.

## What you can ask

> List yesterday's visits with missing or unsigned notes, grouped by therapist.

> Which patients have 3 or fewer authorized visits left, or a plan of care that expires in the next 14 days?

> List claims denied or rejected this week with the payer's reason, and what to fix before resubmitting.

> Who cancelled or no-showed this week and has no future appointment? Draft a rebooking text for each. Send after my OK.

> Put last month's documented visits by therapist and by payer in a sheet.

## What outpatient therapy clinic owners and billers ask their AI to do in WebPT

From outpatient therapy clinic owners and billers' posts on Reddit, forums, review sites and the WebPT help center (checked 26 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Missing notes before billing | "List yesterday's visits with missing or unsigned notes, grouped by therapist." | Daily |
| Authorizations and plans of care running out | "Which patients have 3 or fewer authorized visits left, or a plan of care that expires in the next 14 days?" | Weekly |
| Denied and rejected claims | "List claims denied or rejected this week with the payer's reason, and what to fix before resubmitting." | Weekly |
| Rebook cancellations and no-shows | "Who cancelled or no-showed this week and has no future appointment? Draft a rebooking text for each. Send after my OK." | Weekly |
| Visits and productivity to a sheet | "Put last month's documented visits by therapist and by payer in a sheet." | Your own endpoint, called from a sheet or n8n |
| Records for an audit or a request | "Download the signed notes of these patients for dates of service in March as PDFs." | When you ask |
| New patients by referral source | "How many new patients came from each referral source this month, and which doctors sent the most?" | Monthly |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## WebPT API

WebPT has no public API or self-serve keys; integrations are managed HL7 projects WebPT sets up with partners (checked 26 Nov 2026). With Cotlet.dev you build your own WebPT API: show your AI agent a job once in your signed-in WebPT account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/webpt

Endpoints you can build in a few minutes (none of them exists until you build it):

- `missed-notes`: Visits with missing or unsigned notes by therapist
- `visits-by-therapist`: Documented visits by therapist and payer for a date range
- `denied-claims`: Claims denied or rejected this week with the payer's reason
- `cancels-no-future-visit`: Patients who cancelled or missed and have no future visit
- `referral-sources`: New patients by referral source and referring doctor
- `send-rebooking-text`: Message a patient after your OK

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/missed-notes`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its WebPT tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"webpt":{"command":"uvx","args":["webpt-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t webpt-mcp .
docker run -i --rm -e COTLET_API_KEY webpt-mcp
```

Tools: `webpt_guide`, `webpt_status`, `webpt_open`, `webpt_read`, `webpt_click`, `webpt_type`, `webpt_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install webpt-mcp        # or run it once: uvx webpt-mcp connect
webpt-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 webpt_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 webpt_agent.py status    # is WebPT ready in your Cotlet.dev account
python3 webpt_agent.py guide     # WebPT screens and sign-in link
python3 webpt_agent.py read      # open WebPT, read the page, close the browser
python3 webpt_agent.py tools     # list Cotlet.dev tools
python3 webpt_agent.py serve     # start the stdio MCP server (same as no argument)
```

## Questions from WebPT users

**Does WebPT have an API?**

WebPT has no public API or self-serve keys; integrations are managed HL7 projects WebPT sets up with partners (checked 26 Nov 2026). With Cotlet.dev you build your own WebPT API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/webpt

**How do I connect WebPT to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to WebPT once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no WebPT API key.

**Is there a way to use Claude with WebPT?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own WebPT account.

**Is there a WebPT MCP server?**

WebPT has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own WebPT account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Can I get WebPT reports into a spreadsheet without waiting for an export?**

Yes. Your AI opens the report in WebPT Analytics in your signed-in account, downloads it and fills your sheet. WebPT has no public API (checked 26 Nov 2026), so you can also build your own endpoint and call it from n8n or Make.

**Can AI check my WebPT notes and visit limits before claims go out?**

Yes. It reads the Missed Notes report and each case's authorizations and plan of care, then lists what needs fixing before billing.

## Find it on

- [WebPT on Cotlet.dev](https://cotlet.dev/integrations/mcp/webpt?utm_source=github&utm_medium=readme&utm_campaign=webpt&utm_content=find)
- [PyPI package webpt-mcp](https://pypi.org/project/webpt-mcp/)
- [Odel](https://odel.app/modules/cotlet/webpt)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/webpt/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/webpt?utm_source=github&utm_medium=readme&utm_campaign=webpt

Start free: https://cotlet.dev/signup?app=webpt&utm_source=github&utm_medium=readme&utm_campaign=webpt
