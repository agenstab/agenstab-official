<a href="https://agenstab.com/"><img src="./assets/agenstab.png" width="100%" alt="AGENSTAB — Official guide"></a>

<p align="center">
  <a href="https://agenstab.com/compare"><strong>Try the example</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/agenstab/agenstab-official/releases/tag/inventory-example-v1.0">Download files</a> &nbsp; · &nbsp;
  <a href="https://agenstab.com/docs">Developer docs</a> &nbsp; · &nbsp;
  <a href="https://agenstab.com/support">Support</a>
</p>

## What changed in the listings?

AGENSTAB is building browser agents that return work you can verify. This guide starts with a result you can reproduce today, using two fictional property exports and prices in US dollars.

[![The sample report shows four IDs to review. Listing A101 changed from $320,000 to $335,000.](./assets/price-check.png)](https://agenstab.com/compare)

### Reproduce the report

1. Open [Compare inventory](https://agenstab.com/compare) and select **Try sample listings**. No account, API key or extension is required.
2. Expand **View the two sample files**. Compare record 2 in the approved file with record 3 in the current export. Both refer to listing A101.
3. Select **Download sample findings**. Compare the result with the [expected CSV](examples/expected-findings.csv).

| Listing | What the report tells you |
| --- | --- |
| A101 | The asking price increased by $15,000. Check whether someone approved the change. |
| B207 | The ID is missing from the new export. Check its filters before assuming anyone removed a listing. |
| C304 | Two rows disagree on status. The comparison flags both for review. |
| E509 | The new export includes an ID absent from the approved list. |

One other ID, D408, changed position and still matches. **[Try correcting the price](examples/README.md#test-a-correction)** and check which finding disappears.

The comparison runs locally in your browser. It uses the supplied files without an AI agent, portal sign-in or edits to a live listing.

## How the platform fits together

| Area | What you can explore |
| --- | --- |
| [Browser extension](https://agenstab.com/extension) | How the user chooses a tab and grants access |
| [Execution engine](https://agenstab.com/product) | How an agent reads a page and requests actions |
| [Workflow catalog](https://agenstab.com/agents) | The tasks under evaluation and their current status |
| [Verification guide](docs/verification.md) | How to check a result and interpret the [engineering tests](https://agenstab.com/research#workflow-tests) |

## Follow development

See [what changed](CHANGELOG.md), [review our priorities](ROADMAP.md) or star this repository to find the examples again. For product access, see [pricing and availability](https://agenstab.com/pricing).

[Suggest a workflow](https://agenstab.com/contact) with a description of the task and the evidence you would need to trust its result. Use [private security reporting](SECURITY.md) for sensitive issues. Never post credentials, session data or customer records here.

AGENSTAB is proprietary and in pre-launch. This repository contains public documentation and fictional examples. The product source and private integrations remain private.
