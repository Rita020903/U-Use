# Repository guide

[Project home](../README.md) · [Team workspace](team-start.md) · [Coursework requirements](../coursework/requirements.md)

U Use combines the product source with coursework and evidence. The table shows where to edit, find a working draft or trace an earlier version.

| Area | Location | What belongs there |
| --- | --- | --- |
| Product | [xjtlu-market-app](../xjtlu-market-app/) | Application source, operational documentation and engineering tests |
| A1 | [A1_Current](../A1_Current/) | Repository deck, research summaries, market model and claim-evidence table |
| A2 | [A2_Current](../A2_Current/) | Recording script, production guide, financial model and script PDF |
| A3 and A4 | [coursework/portfolio](../coursework/portfolio/) | A3 presentation working draft, A4 reflection guidance and earlier snapshots |
| Course reference | [coursework](../coursework/) | A1–A4 requirements, roster/data policy, portfolio and practice examples |
| Evidence | [Evidence_Hub](../Evidence_Hub/) | Evidence index, team records, log navigation and historical plans |
| Delivery coordination | [Team_Work_Packs_20261007](../Team_Work_Packs_20261007/) | Member workspaces, instructions, task cards, blank forms and offline ZIPs |
| Project documentation | [docs](./) | Architecture and contributor navigation |
| Automation | [.github/workflows](../.github/workflows/) | Type checking, tests, build and dependency audit |

## Which copy to use

- **A2 recording.** Edit [the primary script](../A2_Current/A2_Recording_Script.md) and [financial model](../A2_Current/UUse_A2_Financial_Model.xlsx) together. Read [the production guide](../A2_Current/Production_and_Evidence.md) for evidence and export requirements. Reconcile dated assumptions with the A1 version adopted by the team.
- **A1 evidence.** Use [the A1 claim-evidence map](../A1_Current/Claims_and_Evidence.csv) with the accompanying deck and [research summaries](../A1_Current/Research_Summaries.md). Use the submitted file and receipt to identify the uploaded version.
- **A3 and A4.** Open [the portfolio index](../coursework/portfolio/START_HERE.md). A3 has a staged deck and presentation requirements. A4 has individual prompts and a reference guide.
- **Weekly work.** Open [team administration](../Evidence_Hub/00_Team_Admin/) for the charter, baseline, contribution and AI records. [Weekly Log](../Evidence_Hub/01_Weekly_Log/README.md) points to the team's shared log process.
- **Practice data.** [Practice examples](../coursework/examples/README.md) includes synthetic user and task data, earlier interview material and an offline ZIP. The [current A1 summaries](../A1_Current/Research_Summaries.md) retain their own provenance.

<details>
<summary>Product source</summary>

| Location | Purpose |
| --- | --- |
| [app](../xjtlu-market-app/app/) | Next.js routes, student interface, administrator page and user policies |
| [app/api](../xjtlu-market-app/app/api/) | Server endpoints for accounts, products, requests, bookings, recommendations, notifications and operations |
| [components](../xjtlu-market-app/components/) | Student and administrator interface panels |
| [lib](../xjtlu-market-app/lib/) | Domain logic, data storage, timetable import and matching |
| [data](../xjtlu-market-app/data/) | Legacy JSON fixtures and demonstration seeds |
| [scripts](../xjtlu-market-app/scripts/) | Tests and tools for assets, backup and isolated demonstrations |

</details>

<details>
<summary>Coursework portfolio and archives</summary>

| Location | Purpose |
| --- | --- |
| [Portfolio assessments](../coursework/portfolio/01_Assessments/) | A3 work and previous A1/A2 snapshots |
| [Portfolio support](../coursework/portfolio/02_Support/) | Earlier market model, research forms, preview and engineering records |
| [A4 individual](../coursework/portfolio/03_A4_Individual/) | Requirements and suggested evidence prompts for individual submissions |
| [Evidence archive](../Evidence_Hub/Archive/) | Historical weekly plans, earlier working drafts and old product requirements |

</details>

<details>
<summary>Member workspaces and ZIPs</summary>

[Open the seven member workspaces](../Team_Work_Packs_20261007/README.md). Each member folder starts with a README and handover. Inside it, `每周任务` holds dated task cards, `模板` stores blank forms, `共同规则` contains guide copies, `资料` holds reference materials, and `交付物` explains how to log completed work. The `个人分发包` directory contains dated ZIP snapshots.

Use the member README and [the contribution record](../Evidence_Hub/00_Team_Admin/03_%E5%88%86%E5%B7%A5%E8%A1%A8.md) to check current handovers.

</details>

The [pre-reorganisation snapshot](https://github.com/Rita020903/U-Use/tree/edb961d6c17410d65e5f4136c80c69216422752d) preserves the earlier directory names and the detailed directory census. Downloaded ZIPs retain the instructions of their distribution date.
