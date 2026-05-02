# CareerChain — Industry Chain & Job Search AI Agent

Input any industry name. Get a structured deep-dive report covering the full upstream-midstream-downstream value chain, top companies per segment, and direct campus recruitment links — all in ~20 minutes.

## What It Solves

Job seekers face two pain points when researching a new industry:
1. **Fragmented information** — manually piecing together industry structure, company rankings, and recruitment channels from dozens of sources takes ~1 day
2. **Information asymmetry** — no quick way to identify which companies are leaders in each segment, or where to apply

CareerChain turns this manual grind into an automated, reusable AI workflow.

## How It Works

7-step autonomous pipeline:

1. Multi-round web search to establish authoritative upstream / midstream / downstream breakdown
2. Decompose each segment with business scope and industry role
3. Rank top companies per segment by market influence
4. Retrieve official campus recruitment links (or Boss Zhipin fallback) for each company
5. Compile into a structured research report
6. Generate Markdown tree + Mermaid mindmap visualizations
7. Cite all data sources with retrieval dates

## Case Study: Embodied Intelligence (具身智能)

Single run output: **17 sub-segments, 110+ companies, every company with a direct recruitment link**, delivered in ~20 minutes vs. ~1 day of manual research.

## Project Structure

```
.claude/
  CLAUDE.md              # Project-level agent configuration
  commands/行业.md         # Slash command trigger (/行业)
  skills/industry-job/
    SKILL.md             # Core agent skill definition (7-step workflow)
```

## Reusability

Not industry-specific. Input any industry name and the same pipeline runs end-to-end — marginal cost approaches zero.

## Tech Stack

- Claude Agent SDK (Skills system)
- WebSearch + WebFetch (built-in capabilities)
- Markdown + Mermaid for structured output
