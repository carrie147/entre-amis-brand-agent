# Partner content operations `PROPOSED`

Requirements banked by the founder on 2 December 2026, at the close of B0a (the
first safe batch import of fictional partner content into the development copy
of Sanity). **Nothing here is truth or authorised work.** These are future
requirements for B3 (content upload by partners and Entre Amis staff). No B3
implementation is authorised. The Work Tracker rows CMS-BATCH-02 and
CMS-BATCH-03 are where they are tracked; this note keeps them next to the
brand rules they must respect.

## Guiding principle

**Human approval without unnecessary human administration or founder
bottlenecks.** People approve what matters: new or changed content, missing or
conflicting facts, and anything an AI wrote. They are not asked to approve the
same unchanged content again and again, and the founder is not the only person
who can move a batch forward.

Entre Amis keeps editorial control. Publishing is always a person's decision.
Partner content follows the Brand Brain, in particular
[`03-guardrails.md`](../03-guardrails.md) (claims, no price, responsible
drinking) and [`02-brand-voice.md`](../02-brand-voice.md#partner-materials--who-were-talking-to-confirmed).

## Requirements (B3, future)

1. **Uploads by people, in Studio.** Entre Amis staff run a batch upload from
   Sanity Studio, without Claude and without Terminal.
2. **Partners' existing materials accepted.** Websites, PDFs, technical sheets,
   spreadsheets and images, not only our template.
3. **A content preparation agent, to explore.** An AI agent that turns those
   materials into draft content for review, grounded in the Brand Brain. It
   marks what it wrote and where each fact came from.
4. **Richer wine information.** Photography, logos, the permission for each
   image or logo, and the source of each fact.
5. **Questions at three levels.** Vineyard, wine and tasting.
6. **Ongoing enrichment.** Existing content is improved over time, not only
   loaded once.
7. **Clear intent for every field.** Each change says which of four things it
   means: leave unchanged, fill only if blank, replace, or deliberately clear.
   It can also require a field to be blank before it changes it. (Banked from
   the B0a amendment test, 2 December 2026.)
8. **One preview as the customer will see it.** A consolidated preview of the
   tasting as a guest will meet it, not record by record.
9. **Approval in bulk, by section, or by exception.** Approve a whole batch, a
   section, or only the items flagged.
10. **Flags.** Missing, conflicting and AI-generated information is flagged
    for a person to check.
11. **Review changes, not everything.** Only what changed since the last
    approval needs a look.
12. **Private approval links for partners, to explore.** A partner checks
    their facts and confirms asset permissions through a private link, without
    a Studio account.
13. **Editorial control and human publishing.** Entre Amis has the final say,
    and a person publishes.
14. **Mandatory fields protected.** Clearing a field (requirement 7) can never
    empty a field the content needs to be valid. (Founder, 2 December 2026.)
15. **Never invent; flag uncertainty.** Missing facts are left blank, never
    invented or inferred (for example, a wine's producer is never copied from
    the partner). Uncertain information is flagged for a person to check,
    alongside missing, conflicting and AI-generated information (10).
16. **Question wording.** Knowledge questions may have a factual right answer.
    Tasting questions ask about what a person notices or likes, so they stay
    non-judgemental, with no right or wrong. (Founder, 2 December 2026; this
    refines the "no right-or-wrong wording" rule for partner tastings.)
17. **AI-assisted preparation is part of the operating model.** Partners' and
    Entre Amis' content may be prepared with AI help, always followed by human
    review before upload and human approval before publishing.

**Gate:** the Sanity datasets must be private before any real partner or
proprietary content is introduced (runbook rule, 1 December 2026; confirmed by
the founder 2 December 2026). Until then, fictional content only.

## Demonstration estates (B5, future)

Three **fictional** estates in the development copy of Sanity may be reused as
B5 demonstration content:

- **Fennick Down**: the founder's own prototype, built in Studio on 28 November
  2026 (part of the original 64 documents). The B0a import test made a separate
  test copy, which was rolled back.
- **Domaine des Trois Collines**: the founder's own earlier Provence content
  built in Studio, with the tasting "A Taste of Provence" (part of the original
  64 documents). It was not imported.
- **Domaine des Trois Restanques**: imported on 2 December 2026 in two batches
  from AI-prepared workbooks (13 drafts: partner, vineyard, winemaker, six
  wines, two tastings and two new grapes).

They are fictional and must never be presented as real partners. Before any
future creation or enrichment, check what already exists in Sanity first, so
nothing is duplicated. No further content changes are authorised now.

## Gaps for the founder

- Who, besides the founder, may approve a batch (requirement 9 and the
  guiding principle).
- Whether partner approval links (12) carry any legal weight for image
  permissions; this needs the legal review.
- How AI-written content is labelled to partners and guests, if at all.
