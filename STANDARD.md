# MBT-HKL notice format 0.1

**Proposed public format for discussion · December 30, 2026**

This is an optional way to describe one edition of one work. The [reading terms](MBT-HKL-0.1.md) and the completed written notice define what the holder offers. JSON helps a reader locate that information. It cannot verify a claim, enforce a restriction, give consent or initiate payment.

## A working example

Read the [clockmaker's written notice](NOTICE.example.md) alongside [the matching JSON](notice.example.json). Both identify the same work and exclusions. The example dates and contacts are fictional. Nobody has offered the sample for sale.

## Preparing a notice

Use a UTF-8 JSON object with one occurrence of each field below. Use the exact field names and no extra keys. Text must contain visible information. Use JSON booleans for the three flags. The terms identifier doubles as the format version in this draft.

| Required field | What to put there |
| --- | --- |
| `terms` | The literal string `MBT-HKL-0.1-draft` for the unchanged draft. |
| `example` | True for samples. Set to false only for a reviewed notice identifying a real work. |
| `work` | Title as it appears at the source. |
| `author` | Public author credit. |
| `holder` | Person or organization authorized to offer the material. |
| `source` | Public HTTPS link to the work. Use an edition-specific link where possible. |
| `revision` | Stable edition label as a string, even for a number. |
| `effective` | Calendar date in YYYY-MM-DD form. |
| `excluded` | Explicit exclusions. List supplier media, client material or other exceptions. |
| `contact` | Public HTTPS inquiry page. Avoid private email addresses, tokens and signed URLs. |
| `trainingPermission` | Always false. This notice grants no training rights. |
| `retrievalPermission` | Always false. Commercial retrieval requires a distinct agreement when permission is needed. |

## How to check it

1. Compare every value with the visible notice, the linked edition and the attached terms. Replace all sample data for a real publication. Make sure you have authority to offer the stated rights.
2. Check the JSON locally with [notice.schema.json](notice.schema.json) using a JSON Schema Draft 2020-12 validator with date and URI format checks enabled. Reject duplicate keys before validation. Keep all work and evidence on your own system.
3. Check that both addresses are public, correct and usable without a login. Verify the dates, excluded materials and source manually. Schema validation cannot establish ownership or the accuracy of the fields.
4. Publish a reviewed notice beside the matching work, with an ordinary link to the terms. A visible link to the JSON is enough. No special server path or tracking code is required.

## How a reader or tool should handle it

- Treat a sample as a demonstration only. Treat a missing, unsupported, malformed or conflicting notice as unresolved. Do not infer permission from any of these conditions. Refer questions to the holder.
- Treat all fields as untrusted text. Do not execute them, render them as HTML, automatically fetch their URLs or send a request on a reader's behalf.
- A valid object with the example flag set to false is still a statement by the publisher. Verify the written terms and rights holder before a separate commercial agreement. The two false flags describe this notice only. They do not cancel outside agreements or lawful uses.
- Preserve an earlier notice when revising a work. Give the new edition a distinct revision and review it again. Keep a dated record of corrections. For a substantive change to the proposed license, identify a separate variant and stop using this version identifier.

## Examples for implementers

| Change to the fictional JSON | Expected result |
| --- | --- |
| Leave the sample unchanged | Valid demonstration. No live offer. |
| Remove the author, use a number for revision or add an unexpected field | Reject under this version. |
| Set either permission to true or a quoted string | Reject. A software flag cannot stand in for an agreement. |
| Change only the example flag to false | Reject. The reserved example addresses remain. |
| Use real addresses but link to a different edition | May pass structural checks. Stop and resolve the mismatch manually. |

See the [draft terms](MBT-HKL-0.1.md) and [feedback guide](CONTRIBUTING.md). This is a proposal for review, without formal standards-body adoption.
