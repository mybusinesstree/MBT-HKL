# MyBusinessTree Human Knowledge License

[Download the free MBT Shield Creator Guide (PDF, 2 pages)](https://mybusinesstree.com/mbt-shield/creator-guide.pdf)

**MBT-HKL 0.1 · Discussion draft for independent legal review**

## The New Data Economy

### The Last Frontier Is Human Experience.

You earned your knowledge. You invested your time, education and experience. When that knowledge generates commercial value, you deserve to participate in that economy.

**75% to creators. 25% to MyBusinessTree.**

Under the proposed [MBT Shield exchange](https://mybusinesstree.com/en/apps/mbt-shield), 75% of eligible gross article licensing revenue, excluding sales tax, would go to the creator pool. MyBusinessTree would receive 25%. At the 20¢ Discovery rate, one eligible paid retrieval would contribute 15¢ to creators and 5¢ to MyBusinessTree. Volume discounts change those amounts.

**Buyer access and checkout are closed.** [Compare the plans](https://mybusinesstree.com/en/mbt-shield/buyers) or [read the current policy](https://mybusinesstree.com/api/v1/ai-licensing/policy). Crawler visits and badge displays earn no fees.

The Human Knowledge License template is free to adopt. Participation in MBT Shield is optional. The split applies only to eligible sales through the exchange. You can use this kit independently and negotiate your own agreements.

## How the license works

A clockmaker wants every customer to read her repair guide. She also wants a company building a paid answer service to ask before copying her writing into its product. This kit gives her a way to say both on the page where people find her work.

[Read the proposed terms](MBT-HKL-0.1.md) · [See who benefits](BENEFITS.md) · [Try the clockmaker example](NOTICE.example.md)

## Use it for one edition

1. **Choose the work.** Identify the original material you control, the author and the rights holder. Check contracts, previous permissions and all third-party material first. Keep private evidence offline.
2. **Write a notice.** Copy [NOTICE.example.md](NOTICE.example.md) to your own folder as `NOTICE.md`. Replace the fictional details, including the source, revision, effective date, exclusions and public contact. Remove the example label only after review.
3. **Attach the terms.** Put the unchanged [MBT-HKL-0.1.md](MBT-HKL-0.1.md) beside that notice. Link the work to the notice and test both links as a signed-out reader. Preserve a dated copy for each edition.
4. **Optionally add structured information.** Copy [notice.example.json](notice.example.json) as `notice.json`. Follow the [notice format](STANDARD.md), replace the examples and check it against the [schema](notice.schema.json). A machine-readable notice communicates the same choices as the written one.

### Where the files go

For a repository containing software and a separately authored guide, a layout could look like this.

```text
LICENSE                         existing software license, unchanged
src/                            existing software, unchanged
guides/clock-care/v1/
  guide.md                      original writing identified in the notice
  NOTICE.md                     completed notice for this edition
  MBT-HKL-0.1.md                proposed reading terms
  notice.json                   optional matching data
  badge.svg                     optional self-hosted artwork
```

Confirm the guide is eligible before using this layout. Moving a file cannot undo a previous license. Keep existing MIT and other software licenses, attribution and upstream notices intact. This kit proposes reading terms for specific works. It is neither an OSI-approved software license nor an official SPDX identifier.

### Display the optional badge

[![Human Knowledge Protected • View reading terms • Powered by MyBusinessTree](badge.svg)](MBT-HKL-0.1.md)

The sample above leads to the draft. For your own guide, link the badge to your completed notice so readers can see exactly what it covers. If the files sit together, add this line to your guide.

```markdown
[![Read the terms for this edition](./badge.svg)](./NOTICE.md)
```

For a website, [the HTML example](embed.example.html) links to the terms directly. Place it beside the completed notice or change its destination to your public notice page. Use a web address visitors can read without downloading source. You may display the supplied artwork unchanged with a truthful notice linking to the terms. It signals the author's choices. It cannot verify ownership, block copying or collect fees.

## What changes when someone wants commercial use?

Readers can read, use accessible formats, keep one personal reference copy and share the original link under the draft. Keep the author and notice with permitted copies. For additional uses requiring permission, contact the named rights holder. This kit grants no commercial retrieval or model training rights. Applicable legal exceptions and earlier grants remain intact.

The independent kit is free and needs no account. A rights holder can negotiate directly. [MBT Shield](https://mybusinesstree.com/en/apps/mbt-shield) separately offers ownership review for eligible MyBusinessTree articles. Posting a file on GitHub does not enroll it. [Read the benefits and pricing examples](BENEFITS.md) before considering the optional service.

## Review the proposal

We welcome specific improvements. [Read the feedback guide](CONTRIBUTING.md) before sharing an example. Keep personal records, credentials, client materials and ownership evidence private.

The [draft terms](MBT-HKL-0.1.md) govern reuse of the template. Preserve the version on unchanged copies and identify substantive changes as your own variant. No grant extends to the MyBusinessTree application, private records, editorial media or brand rights beyond the badge permission above. Seek independent legal review before relying on the draft.
