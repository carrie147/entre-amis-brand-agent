# Partner content operations

**Status, 12 December 2026:** requirements 1 to 17, the four amendments and
the 17 additions below are `CONFIRMED` (founder decision B3-8, 12 December
2026, 09:44, Decision Register). Requirement 18 is `CONFIRMED` (founder,
12 December 2026, 09:55, B3.0 sign-off). Requirements
marked "to explore" stay exploratory. Confirmation sets requirements only: no
B3 implementation, deployment or spending is authorised.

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

## Requirements (B3, future) `CONFIRMED` 12 December 2026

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

18. **Operational time measured.** `CONFIRMED` Operational tests measure
    end-to-end preparation, validation and approval time, to show the
    commercial efficiency of content operations. (First approved on
    2 December 2026, 14:01, in the Work Tracker row CMS-BATCH-02 as its item
    17; confirmed by the founder at the B3.0 sign-off, 12 December 2026,
    09:55.)

**Gate:** the Sanity datasets must be private before any real partner or
proprietary content is introduced (runbook rule, 1 December 2026; confirmed by
the founder 2 December 2026). Until then, fictional content only.

## Amendments `CONFIRMED` 12 December 2026 (decision B3-8)

These read alongside the original wording above, which is kept as written.

- **Guiding principle and requirement 9:** others may prepare, check and
  submit a batch; only the founder approves and publishes until she delegates
  approval (decision B3-4).
- **Requirement 13:** "a person publishes" means the founder, or a person she
  has delegated publishing to.
- **Gate:** it names the card master explicitly and applies to development as
  well as production (decisions B3-5 and B3-9).
- **Requirement 1:** "Entre Amis staff" also covers editors with draft-only
  permission.

## Additions `CONFIRMED` 12 December 2026 (decision B3-8)

- **A1.** Sanity is the single editorial master, including card content; no
  editorial or partner content is managed in Supabase by hand (B3-1).
- **A2.** Card master migration preserves approved wording, stable ids, rules,
  formats and edition history; the spreadsheet stays authoritative until the
  migration is verified and accepted (B3-2). The whole library is migrated:
  box and app cards, Word Play, Wine Knowledge, Secret Missions and their rules
  and variables.
- **A3.** Editions reference cards, never copy them; a card used in several
  editions is one record (B3-2).
- **A4.** One master for physical and digital cards; print files and the app
  both come from published content (B3-2).
- **A5.** Full content lifecycle without a developer: create, preview,
  approve, publish, schedule, correct and withdraw (B3-3).
- **A6.** No app rebuild or redeploy to change content (B3-3).
- **A7.** No live dependency: the app keeps working when Sanity, or the
  network, is unavailable (B3-3, B3-7).
- **A8.** History protected: games, tastings, runs and physical editions keep
  the content they were played or printed with; later edits and withdrawals
  never change them (B3-3, B3-14).
- **A9.** Delegation-ready permissions, so delegation can be switched on later
  without rebuilding (B3-4).
- **A10.** Editors and partners draft only what they are allowed to and never
  bypass approval (B3-4).
- **A11.** AI-prepared content is marked and always needs human approval; the
  mark can't be removed without approval (B3-4, B3-13).
- **A12.** An audit trail of who drafted, submitted, approved, published,
  scheduled, corrected and withdrew what, and when, kept beyond Sanity's own
  history period (B3-4).
- **A13.** Development and production kept apart, with access controlled per
  environment; no automatic transfer from development to production (B3-5,
  B3-9).
- **A14.** Backup and restore for editorial content, tested (B3-5).
- **A15.** Dummy cards may be used in development to test the infrastructure
  (B3-5).
- **A16.** Orange is the wine category; amber is a descriptive word only.
  Sweet `#D9A441`, Fortified `#8A4B2A` (B3-6).
- **A17.** No manual Supabase step for producers, wines, partners, tastings or
  events: canonical ids and versioned operational records are created
  automatically on publish (B3-1, B3-12).

Also retained explicitly by the founder (B3-8): reuse of the B0a importer;
full cross-batch rollback testing (waived in B0a); detection of manually
deleted records; protection of human edits during later imports;
founder-operated end-to-end content management without Claude or Terminal.

## Distribution, partners and AI `CONFIRMED` 12 December 2026

- **Distribution (B3-7).** Approved content reaches the app as immutable,
  versioned releases through Supabase, cached on the device, with a built-in
  fallback. New releases never interrupt games or tastings under way.
  Publication status (successful, failed, scheduled) is visible to the
  founder. Distribution respects customer entitlements: proprietary card
  libraries and private partner content are never publicly downloadable.
- **Partners and the future vineyard portal (B3-11).** Partners contribute and
  review their own information without Sanity accounts; Entre Amis keeps
  editorial control and publishing approval. Intake, validation, identity
  matching, permissions and approval accept submissions from external
  interfaces, not only Sanity Studio, so a future vineyard portal can use
  them. Partners see only their own information and never need direct Sanity
  or Supabase access. Building the portal is not B3 scope. Private approval
  links stay exploratory and subject to legal review.
- **Experiences (B3-12).** Sanity manages the experience definition; Supabase
  manages the experience in operation.
- **AI content (B3-13).** AI-assisted content complies with the Brand Brain:
  tone of voice, factual accuracy, editorial guardrails and responsible
  drinking. Human approval is mandatory before editorial publication.
  Dynamically generated tasting guidance works within human-approved rules and
  templates. AI involvement, factual sources and provenance are kept
  internally. Missing facts are never invented; uncertainty is flagged.
  Human-approved AI-assisted editorial content may be presented as Entre Amis
  content. Generated tasting guidance is distinguishable from verified wine
  facts. No AI-generated imagery: genuine, licensed or permissioned
  photography and approved brand assets only. Applicable disclosure
  requirements are checked before launch.
- **Retention (B3-14).** Withdrawal stops future use without rewriting
  historical experiences. Retention and deletion periods are deferred to the
  privacy, legal and data governance review; indefinite retention is not
  assumed.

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

- ~~Who, besides the founder, may approve a batch~~: answered 12 December
  2026 (B3-4): the founder only, until she delegates.
- Whether partner approval links (12) carry any legal weight for image
  permissions; this needs the legal review.
- ~~How AI-written content is labelled to partners and guests~~: answered 12
  December 2026 (B3-13): approved AI-assisted editorial content may be
  presented as Entre Amis content; generated tasting guidance is
  distinguishable from verified wine facts; disclosure rules to be checked
  before launch.
