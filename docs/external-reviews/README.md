# External review by Claude (family), 30 Dec 2026

> **Experimental only. [Disclaimer](../../DISCLAIMER.md).** Pointer only. Not an audit sign-off, and nothing was posted upstream.

An external review of this repository, [STP-KAS/tn-security-advisories](https://github.com/STP-KAS/tn-security-advisories), was shared with the team on 31 Dec 2026. It covers the four advisories, their proposed fixes, and a safe method for validating them at scale. The review is stored unchanged in the DAG Knight study repository:

- PDF: [kaspa-dagknight-study/audits/external/claude-brother-tn-security-advisories-review-2026-12-30.pdf](https://github.com/STP-KAS/kaspa-dagknight-study/blob/main/audits/external/claude-brother-tn-security-advisories-review-2026-12-30.pdf)
- Text extract: [kaspa-dagknight-study/audits/external/claude-brother-tn-security-advisories-review-2026-12-30.txt](https://github.com/STP-KAS/kaspa-dagknight-study/blob/main/audits/external/claude-brother-tn-security-advisories-review-2026-12-30.txt)
- Study order that uses it: [kaspa-dagknight-study/audits/MC-21-study-order.md](https://github.com/STP-KAS/kaspa-dagknight-study/blob/main/audits/MC-21-study-order.md)

The review's "Read this first" constraint matches this repository's own position: these advisories were never tested on public TN14, and unpatched crash/DoS triggers stay off public TN14. Its recommended method is a closed, multi-node network we fully own, with dual-node Evidence A and stock versus patched as the result. The review states that it did not independently re-measure the advisory author's figures.

This pointer does not change the Summary table or any advisory status.
