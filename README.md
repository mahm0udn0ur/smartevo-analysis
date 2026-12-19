# Smartevo · Where do creative teams get stuck?

Competitor review analysis for **Smartevo**, a French content-review and approval platform for communication and marketing teams. Built during EDC Paris Business School's *AI Compliance Frontier Mission* (company project week, 30 Nov – 4 Dec 2026).

**Question:** where do communication and marketing teams get stuck when they share, review and approve content, and what does that mean for Smartevo's product and sales pitch?

▶ **[Open the interactive dashboard](https://mahm0udn0ur.github.io/smartevo-review-analysis/)**

## Data and method

| Step | What we did |
|---|---|
| Source | 85 public G2 reviews of 5 tools, copied by hand on 2–3 Dec 2026: Ziflow 20 · Trello 20 · Notion 20 · PageProof 16 · Filestage 9 |
| Window | Dec 2025 – Dec 2026 (Filestage had only 5 reviews in that window, so 4 from Oct–Nov 2024 were added and flagged) |
| Selection | Skipped reviews G2 marks as partner, competitor or guest. Trello and Notion: only reviews about team projects, coordination or creative feedback |
| Labels | One codebook of 7 frictions + sentiment, up to two frictions per review ([codebook](codebook.csv)) |
| AI check | AI labelled all 85 reviews; 20 were hand-labelled (4 per tool) and 19 of 20 agreed (95%) |

## Findings

| Complaints about… | Filestage | Ziflow | PageProof | Trello | Notion | Total |
|---|---|---|---|---|---|---|
| Tool overload | 1 | 1 | 2 | 8 | 7 | **19** |
| Collecting feedback | 1 | 4 | 4 | 4 | 0 | 13 |
| Support / onboarding | 4 | 0 | 2 | 3 | 3 | 12 |
| Sharing files | 0 | 2 | 3 | 2 | 4 | 11 |
| Approval stages | 3 | 5 | 0 | 0 | 1 | 9 |
| Versions | 1 | 7 | 0 | 0 | 0 | 8 |
| Annotation | 1 | 4 | 2 | 0 | 0 | 7 |

1. **General tools leave teams juggling too many tools** (19 of 85 reviews, mostly Trello and Notion). Confidence: high.
2. **Proofing tools get stuck on approvals and versions** (9 approval + 8 version complaints, mostly Ziflow). Confidence: medium.
3. **Support and onboarding let teams down** (12 complaints, including the only 0-star review). Confidence: medium.

**Unmet need:** easy onboarding for occasional reviewers. 7 reviews across 4 tools ask for it, and no tool is praised for solving it.

## Recommendations

- **Product:** let an approval carry over to the next version after minor changes · a first-time guide for occasional reviewers · a self-serve Trello/Notion import with preview.
- **Sales:** "brief, files, feedback and approvals in one place" · human support in French or English · discovery question: *"How do your reviewers know which version needs their decision today?"*
- **Claims tested:** human support and onboarding are supported by the data; French hosting is not tested (no review mentions it).

## Repository

```
index.html                            interactive dashboard (single file, also live on GitHub Pages)
reviews_labels.csv                    85 reviews: tool, date, rating, G2 link, labels (no review text)
codebook.csv                          friction definitions
complaints_by_friction_and_tool.csv   counts behind the findings
```

## Limitations

G2 reviewers are not a random sample and many reviews are incentivised. Same-day batches suggest review campaigns (9 PageProof reviews on 4 Dec 2025; 11 Notion reviews on 24–27 Jul 2026). Counts are small: gaps of 1–2 reviews are noise. Hand labels were visible during the AI check, so 95% may be overstated. Smartevo itself has no G2 reviews in the sample.

## Compliance

- **Reviewer privacy (GDPR):** no names, titles, companies or photos kept.
- **G2 terms:** reviews were copied by hand (no scraping). Full review texts are **not republished** here; each row links to the original review on G2.
- **AI use:** only anonymised review text was shared with an AI (Claude) for labelling; findings and recommendations were chosen by the team.

## Credits

Mahmoud NOUR (data collection, labelling, analysis, dashboard) · with Myriam BELLAHCENE, Charlemagne PARE and Carla MERY SOBEUNE · EDC Paris Business School, BACH3 Data Analytics & AI.

*Student analysis prepared for Smartevo; not a Smartevo publication.*
