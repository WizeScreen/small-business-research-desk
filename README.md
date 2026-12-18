# Small Business Research Desk

**Product design case study · Patrick Harris · Design stage**

A shop lists a phone number. Two pages on its website have no booking button. What can you honestly say about how the shop handles new work?

You can say what you checked. You still need to ask how requests get handled. That distinction is the starting point for this project.

I’m designing a research tool for small businesses and independent consultants who want to see the source behind a conclusion, correct a bad assumption and control what a research run costs.

## A decision someone can check

A consultant wants to know which businesses have enough evidence for a conversation. Here is how the proposed product would handle four fictional listings.

| Business | Evidence | Decision | Export preview |
|---|---|---|---|
| Pane Works | Two listings point to the same shop. Two independent service incidents have sources. A human has confirmed an introduction and permission. | Keep one business and preserve the duplicate record. | Eligible after review and ranking |
| Lake Glass Repair | Its website says to call. A public directory lists a shared affiliation. | Needs human check. Ask how requests get handled. | Blocked |
| Dock Glass | A dated closure notice identifies the exact branch. | Kill for this search. Keep the history and source. | Blocked |

A bakery owner could use the same product to compare published catering minimums. The answer should show how many pages were checked, which prices had conditions and which sites gave no answer. The bakery can leave relationship tracking turned off.

## Design decisions

| Decision | Why it matters |
|---|---|
| Start with a saved example | Someone can try the workflow without buying credits, setting up a database or sharing a client list. |
| Attach evidence to each fact | A reader can inspect the URL, date, purpose, excerpt, parser or model, and prompt version. Disagreements stay visible. |
| Use ordinary code for repeatable work | Matching, counting, budgets and permissions need predictable rules. An optional model can help interpret ambiguous wording. |
| Give providers a common contract | Changing a scraper or AI model should leave the inputs, outputs and acceptance tests intact. |
| Separate visibility from relationships | A high search rank, an AI citation and a shared membership each tell you something different. None confirms an introduction. |
| Reserve the maximum cost before a request | A second worker or uncertain retry should never spend the same remaining allowance twice. |
| Let a human correct a judgment | The browser, report and export must all respect the same correction, including after a rerun. |

## How the proposed workflow works

1. Choose one decision and a business profile. Review allowed sources, expected coverage, time and worst-case cost.
2. Replay a saved input or approve a bounded collection. Record failures and unavailable sources.
3. Extract facts, group likely duplicates and link each conclusion to the evidence. Route conflicts to a person.
4. Start new searches from wording used by companies the operator likes. Catalog search results, AI mentions and explicit citations separately.
5. Review changes in a local browser. Only verified, ranked and human-confirmed warm relationships can enter a CSV or HubSpot preview. Delivery requires a separate decision.

### A cost control you can test

Suppose the approved cap is 5.00 credits. A provider has settled 3.25 and another request has 1.00 reserved. Only 0.75 remains. If the next request might use 1.50, the tool should pause before sending it. The operator can finish with partial results, shrink the request or raise the cap to 5.75.

## First milestone

The first proposed build is an offline replay with fictional data. Its acceptance criteria are deliberately small.

- Four listings resolve to three businesses. The duplicate has a visible reason and source.
- Replaying the same input adds no new facts and reports no changes.
- Missing input or a reviewer identity stops the run before a new report is produced.
- No network requests, model calls, credentials or paid credits are required.

The handoff test comes later. A second business owner should be able to follow the guide without coaching, change the industry and location, and explain a result from the original evidence.

## Status and limits

This repository documents a product design. There is no installable release, tested integration or performance claim here. All examples are fictional. The proposed model and scraper adapters still need compatibility tests.

Public pages can be stale or incomplete. A customer account of a problem is evidence of what that person reported. It cannot establish how often a problem happens, what it costs or whether an owner wants help.

The design excludes private contact discovery, automated outreach and bulk prospect exports. Public materials contain no live business records, customer notes, provider credentials or production run logs.
