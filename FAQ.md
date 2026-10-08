# Frequently Asked Questions

## What do 319 and 17 mean?

319 available verse records across 17 chapters. Each chapter contains numbered verses. Choose them in the reader without editing URLs.

## Where do I start?

Open [verse 1](https://chanakya-neeti-api.vercel.app/read/1.1#browse), then press Next. Choose another chapter or verse at any time.

## Does Next go to the next chapter?

Yes. At the end of a chapter it opens the first available verse in the next chapter. The final verse has Next disabled.

## Why is a verse number unavailable?

Available numbering is preserved rather than fabricating records. Use the chapter index or numbered reader to find valid numbers.

## Do I need a key or login?

No on a public deployment with API_KEY unset. Owners can enable a key for /api/v1. Website reading stays public. There is no account/login feature.

## Is English a literal translation?

It is a short modern interpretation of each idea, including context when needed. Both Tamil and English explanations are available.

## Can I search English?

Yes. Search includes English explanations, topic keywords and Tamil text. It uses keywords rather than semantic understanding.

## Is today's verse the next verse in order?

No. Daily selects a deterministic candidate for date, filters and content version. Use numbered reading for sequential exploration.

## Why did a daily result change after an update?

Selection includes dataset_version. Content updates can change which verse a date selects.

## Can I download the collection?

Export returns JSON or NDJSON with optional filters. Access does not change licensing; read the [license guide](https://github.com/961222243021-sudo/chanakya-neeti-api/wiki/License-and-Copyright).

## Do I need a database or AI key?

No. The app uses bundled records and no runtime dependencies. English meanings are stored, not generated per request.

## Is every entry proofread?

Full editorial proofreading remains pending. Software checks establish structural completeness and behavior, not independent linguistic accuracy.

## Is the code open source?

It has a proprietary license: © 2026 Shyam, all rights reserved. Public visibility does not grant a general open-source license. Read LICENSE for scope and exceptions.

Next: [Home](https://github.com/961222243021-sudo/chanakya-neeti-api/wiki/Home).

---

[Wiki Home](https://github.com/961222243021-sudo/chanakya-neeti-api/wiki/Home) · Developed by **Shyam** · © 2026 Shyam. All rights reserved.
