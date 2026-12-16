# AGENSTAB · Official guide

**Delegate browser work. Verify the result.**

AGENSTAB is building AI agents that work through authorized browsers and deliver results people can check. This repository explains what you can try today, how to reproduce an example and where to find the latest test results.

[Website](https://agenstab.com/) · [Developer docs](https://agenstab.com/docs) · [Workflow catalog](https://agenstab.com/agents) · [Support](https://agenstab.com/support)

## Start with a result you can check

Compare two listing exports and find the records that need attention. The sample uses fictional prices in US dollars. You can repeat the check without an account, an API key or an extension.

1. Open [Compare inventory](https://agenstab.com/compare) and select **Try sample listings**.
2. Expand **View the two sample files** to inspect the inputs.
3. Select **Download sample findings** and compare your CSV with the [expected report](examples/expected-findings.csv).

The sample contains five distinct IDs. Four need review and one matches. To try a change of your own, follow the [walkthrough](examples/README.md).

[Download the example files](https://github.com/agenstab/agenstab-official/releases) · [See what changed](CHANGELOG.md)

If this saved you time, star this repository to find it again. [Tell us which browser task you would like to delegate next](https://agenstab.com/contact).

## Product status

| Capability | What you can verify |
| --- | --- |
| File comparison | The browser matches records by ID, flags differences and exports a report. You supply the files or choose the sample. |
| Browser execution | We are testing selected workflows under controlled conditions. Our [engineering notes](https://agenstab.com/research#workflow-tests) describe the scope and limits. |
| Agent catalog | Each entry describes a task. Check its validation status in the [catalog](https://agenstab.com/agents) before planning an integration. |

The comparison works without an AI agent. It does not collect records from a signed-in portal or edit a listing.

## Explore the platform

- [Workflow verification](docs/verification.md) explains how to interpret the evidence.
- [Platform](https://agenstab.com/product) explains how agents observe pages and request actions.
- [Browser extension](https://agenstab.com/extension) describes the role of an approved tab.
- [Developer documentation](https://agenstab.com/docs) covers interfaces and examples.
- [Pricing and access](https://agenstab.com/pricing) describes the current release stage.

## Scope and support

AGENSTAB is a proprietary platform. This public repository contains documentation and fictional data. The product source code, private integrations and internal operating procedures are outside its scope.

For product questions, use [support](https://agenstab.com/support). For confidential reports, see [SECURITY.md](SECURITY.md). Please keep customer records, credentials and session information out of public GitHub content.
