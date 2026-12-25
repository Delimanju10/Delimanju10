# Sangyeop Kim (김상엽) — AI Workflow Builder

**Non-developer Travel Product Manager who turned everyday travel operations into a multi-agent AI system.**

I plan and escort trekking & adventure tour products. I don't write code for a living. Instead, I design, direct, and iterate on AI agents in plain language, and I use them every day to produce real work: customer-facing travel guides, fare monitoring, structured knowledge bases, review analysis, and spreadsheet operations.

- **Role:** Travel Product Manager (trekking & adventure travel)
- **Builder focus:** Multi-agent workflows, reusable agent skills, scheduled routines, Notion & Google Sheets automation
- **Approach:** Start from a real operational pain point, give an agent a clear template and rules, review the output, and tighten the instructions until the workflow is repeatable.

---

## System Architecture: Hub-and-Spoke Multi-Agent Ecosystem

A primary router bot receives requests and hands each one to a specialized bot. Each specialized bot owns one workflow, its own context, and its own rules, and works through connected tools such as Notion, Google Sheets, Google Drive, and the web.

```mermaid
flowchart TD
    U["User: Travel Product Manager"] --> R["Primary Router Bot<br/>(Grok Bot)"]

    R --> A["Travel Product & Research Agents"]
    R --> B["Airfare & Seat Monitoring Agents"]
    R --> C["Notion Content & Knowledge Agents"]
    R --> D["Google Sheets & Club Ops Agents"]
    R --> E["Personal Productivity Agents"]

    A --> A1["Customer review analysis"]
    A --> A2["Product improvement tracker"]
    A --> A3["Season & destination research"]

    B --> B1["Multi-airline fare checks"]
    B --> B2["Remaining seat & schedule checks"]

    C --> C1["Customer travel guide generation"]
    C --> C2["Notice-to-Notion curation"]
    C --> C3["Team wiki cleanup"]

    D --> D1["Sheet readability & layout"]
    D --> D2["Auto-counting formulas"]
    D --> D3["Running club operations"]

    E --> E1["Reusable skills"]
    E --> E2["Scheduled routines"]

    A1 & A2 & A3 & B1 & B2 & C1 & C2 & C3 & D1 & D2 & D3 & E1 & E2 --> T["Connected tools:<br/>Notion · Google Sheets · Google Drive · Web"]
```

**Scale:** 20+ specialized Grok Bots coordinated under one primary router bot.

---

## Key Real-World AI Workflows

### 1. Automated Notion Travel Guide Generation
- **Problem:** Customers called repeatedly before departure to ask what to pack and how each day would go.
- **What I built:** A dedicated bot that takes an existing guide as a template, reads the official itinerary and the confirmed schedule document, and drafts a new customer guide in the same structure.
- **How it works:** Template page → itinerary sources → drafted guide → my review → readability fixes (clear "at a glance" summary, consistent spacing, photo placement).
- **Result:** Pre-departure guides that customers can read on their own, produced by reusing one proven layout across destinations.

### 2. Multi-Airline Fare & Seat Monitoring
- **Problem:** Checking round-trip fares and remaining seats across several low-cost carriers, for several date combinations, is repetitive manual work.
- **What I built:** An airfare bot that looks up round-trip prices, fare types, flight times, and remaining seats for a given route and date range, and also checks nearby return dates when a flight does not operate.
- **How it works:** The bot runs the searches, records what it found (including site errors and "no operation" dates), and reports a consolidated comparison with screenshots.

### 3. Notice-to-Notion Structured Knowledge Base & Reusable Skills
- **Problem:** Company notices arrived as unstructured pasted text and were hard to find later.
- **What I built:** A notice bot that reads the notice database schema and turns each raw notice into a structured page with a title, properties, and a clean body. A batch of about 45 pasted notices was registered in one run, with duplicates skipped automatically.
- **Reusable skill:** The procedure became a reusable agent skill (`notice-to-notion`), so future notices are filed the same way every time.
- **Safety rule:** Credentials that appeared in source notices were deliberately left out of Notion.
- **Also:** Cleaned up and reorganized a team wiki so that colleagues who are not comfortable with Notion can navigate it, editing pages in place based on feedback.

### 4. Customer Review Analysis & Product Improvement
- **Problem:** Customer reviews contain product issues, but they are scattered and hard to turn into action.
- **What I built:**
  - A review bot that, given a tour product and a date range, finds reviews and counts and extracts the ones that mention the tour leader, with the exact wording of each mention.
  - A product improvement bot that grouped 21 customer reviews into 9 categories and produced an improvement tracker with 27 action items, each with priority, status, owner, and target timing.

### 5. Google Sheets Operations & Running Club Automation
- **Problem:** Shared operations spreadsheets had grown hard to read across many tabs.
- **What I built:**
  - A sheet-improvement bot that reorganized a season-check tab for several destinations in one consistent format, and improved the readability of a checklist tab without changing its content.
  - A running club bot (I lead our company running club) that improved every tab of the club's management sheet, added formulas that automatically count members by group, consolidated per-event tabs, and prepared the next year's calendar and activity plan.

---

## Live Public Examples

Customer-facing travel guides published on Notion:

1. [Vietnam Sapa / Fansipan / Ninh Binh 6-Day Packing & Trekking Guide](https://whimsical-thorn-2d5.notion.site/6-43acd5d1d125805cb39def1230ed50ac)
2. [Mt. Kinabalu Summit Packing Guide](https://whimsical-thorn-2d5.notion.site/33ccd5d1d12580099e3cc0110c481053)
3. [Bhutan Trekking PART 1: Gear Guide](https://whimsical-thorn-2d5.notion.site/PART-1-359cd5d1d12580e09f09ef4f23638ebb)
4. [Bhutan Trekking PART 3: Day-by-Day Guide](https://whimsical-thorn-2d5.notion.site/PART-3-Day-by-Day-355cd5d1d1258045af27d0274bcd67e3)
5. [Xinjiang Tian Shan / Xiata Trail Gear Guide](https://whimsical-thorn-2d5.notion.site/35dcd5d1d12580008be4ccf12ee6f46c)

---

## Tech & Tools

| Area | Tools |
| --- | --- |
| AI agents | Grok Bot (primary router + 20+ specialized bots) |
| Knowledge & content | Notion (via Notion integration) |
| Data & operations | Google Sheets, Google Drive (via integrations) |
| Reuse | Reusable agent skills (e.g. `notice-to-notion`) |
| Automation | Scheduled routines |
| Research | Web research and browser-based lookups |

---

## What I'm Looking For

I want to keep pushing non-developers' ability to build real systems with AI: more reliable routines, better reusable skills, and workflows that other non-technical teammates can run themselves.

*This portfolio describes workflows only. Internal company data, systems, and personal information are intentionally omitted.*
