# Alto API integration and MCP server: connect Alto to ChatGPT, Claude and any AI agent

**Alto API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your Alto account.** Alto has no official MCP server and no ChatGPT or Claude app; its API is for partners who register and get each agency to activate them (checked 26 Nov 2026). Cotlet.dev connects your own signed-in Alto account to any AI agent, so you ask in plain words and the AI helps you manage applicants, viewings, sales and lettings.

## What you can ask

> List today's new applicant enquiries in Alto, match each to the property, and draft a reply with two viewing slots from the diary. Send nothing yet.

> Which sales agreed in Alto have no progression update for 10 days? Draft a chase to the buyer's and seller's solicitors for each.

> Write a short Friday update for every vendor with a live listing: viewings, feedback and offers this week from Alto. Send after my OK.

> List lettings properties in Alto whose gas safety, EICR or EPC expires in the next 60 days, with landlord and tenant.

> When a let property comes back to market, put it back to let in Alto and list matching applicants from the last 90 days.

## What UK estate and letting agents ask their AI to do in Alto

From UK estate and letting agents' posts on Reddit, forums, review sites and the Alto help center (checked 26 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Book viewings without text tennis | "List today's new applicant enquiries in Alto, match each to the property, and draft a reply with two viewing slots from the diary. Send nothing yet." | Daily |
| Chase sales progression | "Which sales agreed in Alto have no progression update for 10 days? Draft a chase to the buyer's and seller's solicitors for each." | Weekly |
| Client updates for vendors | "Write a short Friday update for every vendor with a live listing: viewings, feedback and offers this week from Alto. Send after my OK." | Weekly |
| Certificate renewals | "List lettings properties in Alto whose gas safety, EICR or EPC expires in the next 60 days, with landlord and tenant." | Monthly |
| Relist and rematch | "When a let property comes back to market, put it back to let in Alto and list matching applicants from the last 90 days." | When a tenancy ends |
| Tenancy report to a sheet | "Put every tenancy ending in the next 3 months in a sheet with property, tenant, rent and renewal status." | Your own endpoint, called from a sheet or n8n |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## Alto API

The Alto API is for partner companies: they create an integration in the developer portal and each agency activates it (checked 26 Nov 2026). With Cotlet.dev you build your own Alto API: show your AI agent a job once in your signed-in Alto account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/alto

Endpoints you can build in a few minutes (none of them exists until you build it):

- `tenancies-ending`: Property, tenant, rent and end date for the period you name
- `stalled-sales`: Sales agreed with no progression update for N days
- `new-enquiries`: Applicant, property and source since a time
- `certificates-due`: Gas safety, EICR and EPC dates by property
- `vendor-week`: Viewings, feedback and offers per live listing
- `add-sale-note`: A note saved on the sale you name

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/tenancies-ending`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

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

This repo is a real MCP server. It speaks MCP over stdio, lists its Alto tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"alto":{"command":"uvx","args":["alto-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t alto-mcp .
docker run -i --rm -e COTLET_API_KEY alto-mcp
```

Tools: `alto_guide`, `alto_status`, `alto_open`, `alto_read`, `alto_click`, `alto_type`, `alto_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install alto-mcp        # or run it once: uvx alto-mcp connect
alto-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 alto_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 alto_agent.py status    # is Alto ready in your Cotlet.dev account
python3 alto_agent.py guide     # Alto screens and sign-in link
python3 alto_agent.py read      # open Alto, read the page, close the browser
python3 alto_agent.py tools     # list Cotlet.dev tools
python3 alto_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Alto

These are real jobs Alto users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Alto account.

### Enquiries and viewings

#### Can AI handle my applicant enquiries and book viewings in Alto without text tennis?

Yes. With Cotlet, ChatGPT or Claude reads today's new enquiries in your signed-in Alto account, matches each to its property, checks the diary and drafts a reply with two viewing slots. Nothing is sent or booked until you say yes.

Ask your agent: "List today's new applicant enquiries in Alto, match each to the property and draft a reply with two viewing slots from the diary. Send nothing yet."

As an API endpoint: Yes. Save the enquiry check as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to get the drafts in one list.

#### Can ChatGPT or Claude put a let property back to let in Alto and list the applicants who match?

Yes. Alto lets you make a let property available to let again. With Cotlet, your agent does those steps in your signed-in account and lists matching applicants from the last 90 days. Nothing changes until you say yes.

Ask your agent: "Put the property at 14 Mill Lane back to let in Alto and list applicants from the last 90 days who match it. Show me before you change it."

As an API endpoint: Yes. Save the applicant match as an endpoint in Cotlet and call it from n8n or Make when a tenancy ends.

### Sales progression and vendors

#### Can AI do sales progression updates in Alto and chase solicitors on stalled sales?

Yes. With Cotlet, your agent reads Progressions in your signed-in Alto account, lists sales agreed with no update for 10 days and drafts a chase to each side's solicitor. Nothing is sent until you say yes.

Ask your agent: "Which sales agreed in Alto have no progression update for 10 days? Draft a chase to the buyer's and seller's solicitors for each."

As an API endpoint: Yes. Save the stalled-sales list as an endpoint in Cotlet that takes a number of days, then call it every Monday from n8n, Make or Zapier.

#### Can ChatGPT or Claude write a Friday update for every vendor with a live listing in Alto?

Yes. With Cotlet, your agent reads each live property in your signed-in Alto account, collects this week's viewings, feedback and offers and drafts a short update for each vendor. Nothing is sent until you say yes.

Ask your agent: "Write a short Friday update for every vendor with a live listing: viewings, feedback and offers this week from Alto. Do not send yet."

As an API endpoint: Yes. Save the weekly read as an endpoint in Cotlet and call it every Friday from n8n, Make or Zapier to collect the updates.

### Lettings and compliance

#### Can ChatGPT or Claude list the Alto properties whose gas safety, EICR or EPC expires soon?

Yes. With Cotlet, your agent reads the compliance dates in your signed-in Alto account and lists lettings properties whose gas safety, EICR or EPC expires in the next 60 days, with landlord and tenant. It reads only.

Ask your agent: "List lettings properties in Alto whose gas safety, EICR or EPC expires in the next 60 days, with landlord and tenant."

As an API endpoint: Yes. Save the expiry list as an endpoint in Cotlet and call it monthly from n8n, Make or Zapier to email yourself the list.

#### How do I see which tenancies end soon in Alto and put them in a sheet?

Yes. Alto has a Tenancy Details report. With Cotlet, your agent reads it in your signed-in account and puts every tenancy ending in the next 3 months in a sheet with property, tenant, rent and renewal status.

Ask your agent: "Put every tenancy ending in the next 3 months in a sheet with property, tenant, rent and renewal status from Alto."

As an API endpoint: Yes. Save the report as an endpoint in Cotlet that takes a period, then call it monthly from n8n, Make or Zapier to refresh your sheet.

### Exports and your data

#### Can I get my Alto data into a spreadsheet or Excel without the Alto API?

Yes. The Alto API is for partners who register in its developer portal and get each agency to activate them. With Cotlet, your agent reads tenancies, sales and listings in your own signed-in account and puts them in a sheet or CSV.

Ask your agent: "Read my live sales and lettings listings in Alto and put them in a sheet with address, price, status and negotiator."

As an API endpoint: Yes. Save the read as an endpoint in Cotlet that returns JSON, then send it to Google Sheets from n8n, Make or a script.

## Questions from Alto users

**Does Alto have an API?**

The Alto API is for partner companies: they create an integration in the developer portal and each agency activates it (checked 26 Nov 2026). With Cotlet.dev you build your own Alto API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/alto

**How do I connect Alto to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to Alto once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no Alto API key.

**Is there a way to use Claude with Alto?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own Alto account.

**Is there a Alto MCP server?**

Alto has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own Alto account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Can AI handle applicant enquiries and viewings in Alto?**

Yes. Your AI reads new enquiries in your signed-in Alto account, matches them to properties and the diary, and drafts replies with viewing slots. It books or sends only after your OK.

**Can I get Alto data into a spreadsheet without the Alto API?**

The Alto API is for partners who register in its developer portal and get each agency to activate them (checked 26 Nov 2026). Your AI reads tenancies, sales and listings in your own account and puts them in a sheet.

## Find it on

- [Alto on Cotlet.dev](https://cotlet.dev/integrations/mcp/alto?utm_source=github&utm_medium=readme&utm_campaign=alto&utm_content=find)
- [PyPI package alto-mcp](https://pypi.org/project/alto-mcp/)
- [Odel](https://odel.app/modules/cotlet/alto)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/alto/)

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
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/alto?utm_source=github&utm_medium=readme&utm_campaign=alto

Start free: https://cotlet.dev/signup?app=alto&utm_source=github&utm_medium=readme&utm_campaign=alto
