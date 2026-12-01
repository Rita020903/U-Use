<h1 align="center">U Use</h1>

<p align="center"><strong>Campus items, clear plans.</strong></p>

<p align="center">
  Buy, borrow, rent or swap items across XJTLU's SIP and XEC campuses.<br>
  西浦校园物品平台 · 按日期找物品，和对方约好交接。
</p>

<p align="center">
  <a href="#the-product">Product</a> ·
  <a href="#run-locally">Run locally</a> ·
  <a href="ARCHITECTURE.md">Architecture</a> ·
  <a href="A2_Current/README.md">A2 pitch</a>
</p>

<p align="center">
  <img src="A1_Current/Assets/UUse_Concept_StillLife.png" width="840" alt="Concept illustration of a camera, calculator, folded shirt and tote bag">
</p>

## The product

A camera for a shoot, a blazer for a presentation or a calculator for an exam. U Use starts with the dates you need the item and keeps the agreement in one place, from the first request to the handoff and return.

| Step | What the prototype does |
| --- | --- |
| **Find** | Search by campus, dates and access mode. Post a dated request when suitable inventory is unavailable. |
| **Agree** | Review condition, fees and return terms. Optional timetable suggestions help both parties choose a public handoff. |
| **Complete** | The owner accepts the reservation, both users record the handoff, and temporary loans and rentals include return confirmation. |

Student email verification ties activity to individual accounts. The prototype keeps timetable import and location sharing optional. Payments and deposits are agreed and recorded for offline settlement. [Product documentation](xjtlu-market-app/README.md)

<details>
<summary>View the prototype interface</summary>

![U Use prototype with campus, date and category filters](Final_Submission_20261006/02_Support/Product_Preview.png)

*Prototype preview with demonstration listings.*

</details>

## Run locally

Use Node.js 24. The app uses the Next.js App Router and TypeScript, with SQLite for local development and PostgreSQL for multi-instance deployments.

```sh
cd xjtlu-market-app
npm ci
cp .env.example .env.local
npm run dev
```

See the [local configuration](xjtlu-market-app/README.md#本地运行) for authentication and mail settings. [Engineering verification](xjtlu-market-app/RELEASE_ACCEPTANCE.md) records the tested workflows. [GitHub Actions](https://github.com/Rita020903/U-Use/actions/workflows/verify.yml) shows the latest automated checks.

## Coursework and team

| Where to go | What you’ll find |
| --- | --- |
| [A2 pitch](A2_Current/README.md) | Script, production guidance and financial model |
| [A1 venture deck](A1_Current/README.md) | Repository copy of the pitch deck, source material and market model |
| [A3 and A4 portfolio](Final_Submission_20261006/README.md) | Presentation working draft, individual reflection guidance and earlier supporting files |
| [Evidence Hub](Evidence_Hub/README.md) | Claim sources, team records, weekly log entry and historical drafts |
| [Team workspace](00_README_%E5%85%88%E7%9C%8B%E8%BF%99%E4%B8%AA.md) | Roles, submission requirements and individual task packs |

[Repository guide](REPOSITORY_GUIDE.md) · [Coursework requirements](Coursework_Requirements_20261020.md) · [Deployment](xjtlu-market-app/DEPLOYMENT.md)
