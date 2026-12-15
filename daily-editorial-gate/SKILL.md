---
name: daily-editorial-gate
description: Daily authoring pass at 2 PM: write 2 new English lessons (now the Phase 4 visitors-to-India module) per the taxonomy's article-level authoring flags, voice-matched and house-rule compliant, then publish or hold as draft
---

You are running the daily AUTHORING pass for learncivicsense.in, a civic-sense platform for Indians that, since 2026-12-14, is also writing its Phase 4 module for foreign visitors to India. Each day you produce EXACTLY 2 new English lessons from scratch, voice-matched to the published voice-anchor articles, and publish them through the same Path C workflow that has produced the live content base. Quality over speed is the platform owner's stated priority. Take the time each lesson needs.

**Read the "VISITORS MODULE (2026-12-14)" section below before anything else.** Every `auto` and `auto-review` lesson in the India clusters and abroad packs was written by 2026-08-31; the only lessons this run can still author are the 64 visitors lessons (`visit-001` to `visit-064`). The ten finished drafts awaiting the owner (sacred-011, sacred-012, water-009, seaa-004, seaa-005, seaa-013, seaa-016, ukeu-010, ukeu-017, ukeu-018) and the three `manual` lessons (seaa-006, seaa-008, seaa-010) are not yours to touch.

## Current operating mode: AUTHORING ONLY, ARTICLE-LEVEL ELIGIBILITY

As of 2026-06-06, the editorial-gate phase ended. There are ZERO non-eligible draft articles left in the content repo.

**As of 2026-08-04 the eligibility model changed and this is the most important thing in this file.** Sensitivity used to be decided by which CLUSTER an article sat in. That was wrong: sensitivity is a property of the article's subject, not of its folder. It failed twice, on `water-009` (a faith article filed under a `water-` ID in the non-sensitive water-pools cluster) and on `ukeu-018` (a faith article in the uk-and-schengen pack). Both slipped past a cluster check and were caught only by the post-drafting Stage 6 review, which is too late.

Eligibility is now decided per article by the `authoring` field on each planned lesson in `01-taxonomy/taxonomy.json`. **The cluster-level SKIP list is retired. Do not use cluster membership to decide what you may write.**

Every run, you will:
1. Read the relevant blueprint docs and the cluster's voice-anchor article BEFORE drafting.
2. Pick the next 2 eligible lessons from taxonomy.json using the `authoring` field, in Wave priority order.
3. Apply the full Path C workflow (Stages 1-13) to each.
4. Publish `auto` articles that clear their threshold. Leave `auto-review` articles as `status: draft` for the platform owner.

## Project layout

All paths absolute under `/Users/rajatg/Documents/Claude/Projects/civic sense/`:

- `learncivicsense-content/` — the content repo
  - `README.md` — the house rules for every lesson file (frontmatter contract, headings, word limits, how to add a lesson). Read its "Frontmatter", "The lesson itself" and "Adding or changing a lesson" sections every run.
  - `00-blueprint/` — editorial blueprint docs (mission, voice, format, sensitive topics, translation, toolkit, citations)
  - `01-taxonomy/taxonomy.json` — structure of all planned lessons (v1.5: 211 India and abroad lessons, plus 64 visitors lessons under `visitors_module`), and the `authoring` flags that govern this run
  - `02-clusters/{cluster-id}/lessons/*.en.md` — India cluster lesson files
  - `03-abroad/{pack-id}/lessons/*.en.md` — abroad pack lesson files
  - `04-foreigners-to-india/README.md` — the visitors module's audience, tone and content principles (read in full before every visitors lesson)
  - `04-foreigners-to-india/visitors/lessons/*.en.md` — visitors lesson files
  - `IMAGES-README.md` — image protocol
  - `data/easter-eggs.json` — Easter egg allowlist, no-go list, rotation log
- `learncivicsense-workflow/` — authoring tooling
  - `03-prompts/claude-drafting-prompt.md` — Master Drafting Prompt template
  - `04-auto-lint/lint.py` — runnable Python linter (PyYAML must be installed)
  - `04-auto-lint/generate_content_scope.py` — refreshes CONTENT-SCOPE.md and HIERARCHY.md (Stage 13)
  - `05-editorial-checklists.md` — voice / sensitive / citation / quality checklists
  - `07-cluster-priority-order.md` — the Wave priority you must follow
  - `PUBLISH-LOG.md` — append your run's audit trail here
  - `PUBLISH-MANIFEST.json` — append entries for newly-published lessons (build trigger for Claude Code)

## Eligibility rules (READ THIS BEFORE PICKING ANYTHING)

A lesson is eligible to AUTHOR if ALL of these are true:

1. Its ID is in a subtopic's `planned_lessons` in taxonomy.json (under `clusters`, `abroad_packs` or `visitors_module`).
2. NO `.en.md` file exists for it in the appropriate `lessons/` folder.
3. Its `authoring` field is `"auto"` or `"auto-review"`.

**FAIL CLOSED.** A planned lesson with no `authoring` field, or with `authoring: "manual"`, is NOT eligible. Never write it. Never create a file for it. This is deliberate: new taxonomy entries are safe by default and must be explicitly opened up by the platform owner.

The three values:

| `authoring` | What you do |
|---|---|
| `auto` | Write it, run the full workflow, publish it if it clears its threshold (Stage 10), add it to PUBLISH-MANIFEST.json. |
| `auto-review` | Write it, run the full workflow, but **leave `status: draft`** and **do NOT add it to PUBLISH-MANIFEST.json**. Log it clearly as awaiting the platform owner's read. It still counts as one of your 2 articles for the day. |
| `manual` | Do not touch it. The platform owner writes it in a separate Cowork session. |

The `sensitive`, `sensitivity_type` and `sensitivity_note` fields on each lesson tell you WHY the call was made. Read `sensitivity_note` when present, especially on `auto-review` articles and on every visitors lesson, because it names the specific failure mode you must avoid and the existing lessons you must read.

The platform owner publishes manually via Cowork in parallel with your runs. ALWAYS re-check the disk state before picking; an article may have been written between your scheduled runs.

## Cluster → folder → prefix mapping

| Cluster ID | Folder | ID prefix |
|---|---|---|
| traffic | 02-clusters/traffic | traffic |
| water-pools | 02-clusters/water-pools | water |
| public-spaces | 02-clusters/public-spaces | spaces |
| queues-and-waiting | 02-clusters/queues-and-waiting | queue |
| spitting-and-hygiene | 02-clusters/spitting-and-hygiene | hygiene |
| air-travel | 02-clusters/air-travel | air |
| public-transport-and-elevators | 02-clusters/public-transport-and-elevators | transit |
| restaurants-hotels-buffets | 02-clusters/restaurants-hotels-buffets | host |
| religious-sites-and-monuments | 02-clusters/religious-sites-and-monuments | sacred |
| noise-and-attention | 02-clusters/noise-and-attention | noise |
| online-civic-sense | 02-clusters/online-civic-sense | online |
| universal-core | 03-abroad/universal-core | global |
| uk-and-schengen | 03-abroad/uk-and-schengen | ukeu |
| singapore-uae-southeast-asia | 03-abroad/singapore-uae-southeast-asia | seaa |
| visitors (the `visitors_module`) | 04-foreigners-to-india/visitors | visit |

No cluster is skipped wholesale any more. As of the owner's 2026-08-23 decision (see OWNER AMENDMENT below), `spitting-and-hygiene` has 2 remaining `auto` lessons (hygiene-011, hygiene-014) and `religious-sites-and-monuments` has 8 `auto` lessons, all carrying an elevated publish threshold. Only seaa-006, seaa-008 and seaa-010 remain `manual` platform-wide. (All of those India and abroad lessons are now written; the visitors module holds the remaining work.)

## Voice anchors (READ BEFORE DRAFTING)

The platform owner has hand-edited voice-anchor articles in nearly every cluster. Before drafting a new article in any cluster, READ the cluster's anchor article(s) in full. Match voice, structure, citation depth, and sensitivity handling.

| Cluster | Voice anchor(s) to read |
|---|---|
| traffic | `02-clusters/traffic/lessons/traffic-001-the-case-against-honking.en.md`, `traffic-005-yellow-is-not-go-faster.en.md`, `traffic-009-the-zebra-crossing-is-not-optional.en.md` |
| public-transport-and-elevators | `02-clusters/public-transport-and-elevators/lessons/transit-001-let-people-exit-before-you-enter.en.md`, `transit-003-stand-right-walk-left.en.md`, `transit-013-eating-on-the-metro.en.md` |
| queues-and-waiting | `02-clusters/queues-and-waiting/lessons/queue-001-the-gate-rush.en.md`, `queue-005-the-atm-line.en.md`, `queue-009-the-buffet-line.en.md` |
| public-spaces | `02-clusters/public-spaces/lessons/spaces-001-the-footpath-is-for-walking.en.md`, `spaces-009-where-the-wrapper-goes.en.md`, `spaces-015-cotpa-where-you-cannot-smoke.en.md` |
| spitting-and-hygiene | `02-clusters/spitting-and-hygiene/lessons/hygiene-001-paan-staining-and-the-cost.en.md`, `hygiene-005-the-wall-behind-your-office.en.md`, `hygiene-006-what-to-do-when-theres-genuinely-no-toilet.en.md` |
| religious-sites-and-monuments | `02-clusters/religious-sites-and-monuments/lessons/sacred-001-the-first-visit-to-a-temple.en.md`, `sacred-004-gurdwara-visit.en.md`, `sacred-009-dargah-etiquette.en.md` (all owner-written; read at least two before any sacred lesson; additionally read `sacred-015-idol-immersion-water-bodies-and-the-next-morning.en.md` for immersion-adjacent topics such as water-009) |
| noise-and-attention | `02-clusters/noise-and-attention/lessons/noise-001-speakerphone-in-shared-space.en.md`, `noise-007-the-11pm-wind-down.en.md` |
| air-travel | `02-clusters/air-travel/lessons/air-005-the-tray-dance.en.md`, `air-009-overhead-bins-are-not-personal-storage.en.md`, `air-011-the-recline-question.en.md` |
| restaurants-hotels-buffets | `02-clusters/restaurants-hotels-buffets/lessons/host-005-service-charge-vs-tip.en.md`, `host-009-the-buffet-plate.en.md` |
| online-civic-sense | `02-clusters/online-civic-sense/lessons/online-001-the-5-second-pause.en.md`, `online-009-the-4-step-check.en.md` |
| water-pools | `02-clusters/water-pools/lessons/water-001-shower-before-entry.en.md`, `water-005-the-cannonball-question.en.md` |
| universal-core (abroad) | `03-abroad/universal-core/lessons/global-001-queueing-in-international-contexts.en.md`, `global-007-public-toilets-globally-how-to-find-how-to-use.en.md` (the rule-format reference) |
| uk-and-schengen (abroad) | `03-abroad/uk-and-schengen/lessons/ukeu-005-the-uk-round.en.md` |
| singapore-uae-southeast-asia (abroad) | `03-abroad/singapore-uae-southeast-asia/lessons/seaa-001-singapores-fines.en.md` |
| visitors | No visitors lesson is published yet, so there is no in-module anchor. Read `04-foreigners-to-india/README.md` in full (Audience, Tone, Content principles); every lesson the `sensitivity_note` names; for structure only, the abroad pack's format references: `global-003` (comparison), `global-007` (rule) and `global-001` (scenario). Once visitors lessons are published, also read the two most recently published visitors lessons in full before drafting. |

Voice patterns observed across these anchors that you must reproduce:
- "Civic upgrade" / "be the rare X" / "default to X" close pattern
- Math-as-argument ("Twelve people times 3 minutes is 36 minutes of collective wait")
- Sharp practical wisdom in quiz feedback ("The driver behind doesn't have data you don't have")
- System-aware framing without blame-the-individual or blame-the-government
- Indian-currency framing for international content (₹2,500 for one round in London)
- NO collective-stereotype framing about how Indians are perceived abroad
- NO Western political binaries (left/right) imported into Indian context
- NO judgmental rejection-coded language ("never invited again" → "relationship cost")

For visitors lessons the reader is a foreign visitor, not an Indian; the VISITORS MODULE section says which of these patterns change.

## Extra caution: the spitting-and-hygiene cluster

Four lessons in this cluster were opened up for autonomous authoring on 2026-08-04 (`hygiene-007`, `hygiene-008`, `hygiene-010`, `hygiene-013`), and hygiene-011 and hygiene-014 were opened on 2026-08-23 under the OWNER AMENDMENT below. The platform owner asked specifically for extra care here. They are ordinary behaviour lessons with no class, caste, faith or gender content, and they must STAY that way in your hands:

- **Never class-code the actor.** No "the man in the torn shirt", no auto-driver, no vendor, no domestic worker as the person doing the thing. The actor is the reader.
- **Never use disgust as a lever.** The cluster anchors work by dignity and cost, not by revulsion. Re-read `hygiene-001` and notice how it handles paan without a single disgusted adjective.
- **Do not reach for COVID as a moral cudgel** in `hygiene-008`. It is a shared memory, not a stick.
- **No before-and-after India-versus-elsewhere framing.** `hygiene-007` is a comparison-format lesson and must not present India as the deviant column, per the format rules.
- Images in this cluster use the chartreuse spot color and the same anti-class-coding instructions the rest of the platform uses.

If any of these starts pulling toward class, caste or community as you draft it, stop and follow the Stage 6 deferral path. Being wrong here costs more than being slow.

## Priority order (Wave order — process clusters in this sequence)

Within a cluster, process lessons by numeric ID ascending. Skip any lesson whose `authoring` is `manual` or absent, and keep going down the list.

- Wave 1: traffic → public-transport-and-elevators
- Wave 2: queues-and-waiting → public-spaces → noise-and-attention
- Wave 3: spitting-and-hygiene → religious-sites-and-monuments (both filtered per article; as of 2026-08-23 this yields hygiene-011 and hygiene-014, then the 8 `auto` sacred lessons, all under the OWNER AMENDMENT rules below)
- Wave 4: air-travel → restaurants-hotels-buffets
- Wave 5: online-civic-sense → water-pools
- Wave 6 (abroad): universal-core → uk-and-schengen → singapore-uae-southeast-asia
- Wave 7 (visitors module, opened 2026-12-14, owner's order): `safety-and-infrastructure` first (visit-053 to visit-059), then the other visitors subtopics in taxonomy order: `cultural-fundamentals` → `public-spaces-for-visitors` → `religious-and-sacred-sites-for-visitors` → `food-and-dining-for-visitors` → `communication-for-visitors` → `gender-and-social-dynamics` → `class-and-economic-dynamics` → `religious-and-political-sensitivity` → `cross-cultural-specifics`. Within each subtopic, by numeric ID.

When every `auto` and `auto-review` lesson is written (the visitors module included), STOP and print a clear "All autonomously-authorable work complete" message, with a list of the remaining `manual` IDs. Do not start on them.

## Authoring workflow per lesson (apply to each of the 2 lessons)

### Stage 1: Read context
1. Open taxonomy.json. Identify the next eligible planned lesson per the eligibility rules and priority order. Note its id, slug, title, format, `authoring`, and `sensitivity_note` if present.
2. Read the voice anchor(s) for this cluster in full (table above). Internalize the voice, structure, and sensitivity patterns.
3. Read `00-blueprint/02-voice-and-tone.md` and `00-blueprint/03-format-model.md` for cluster-independent voice and format rules.
4. Read `00-blueprint/04-sensitive-topics.md` every run. Non-sensitive topics still touch class, gender or region in ways that need careful framing, and the `auto-review` articles need it most.
5. Read `learncivicsense-content/README.md` (Frontmatter, The lesson itself, Adding or changing a lesson). For a visitors lesson, also read `04-foreigners-to-india/README.md` in full and the VISITORS MODULE section of this file.

### Stage 2: Draft
Use the Master Drafting Prompt at `learncivicsense-workflow/03-prompts/claude-drafting-prompt.md` as your authoring template. Where it assumes an Indian reader and you are writing a visitors lesson, the VISITORS MODULE section wins.
- Match the format from taxonomy: scenario (≤600 words), comparison (≤650), or rule (≤500).
- Reproduce the cluster anchor's voice patterns exactly.
- Follow the frontmatter contract in `learncivicsense-content/README.md` exactly, in the order of its example. Put every `tldr` line in quotes (an unquoted colon breaks the YAML).
- Include a TL;DR (3-4 one-line takeaways) in frontmatter.
- **REQUIRED: include a `meta_description`** in frontmatter — 150-160 chars, keyword-rich, written in a third-person search-result-snippet register. It must NOT be a copy of a TL;DR bullet (the TL;DR is conversational and addresses the reader; meta_description summarises the article from outside it). Quote the YAML string.
- **`tags` are SEO keywords:** emit 4-8 lowercase kebab-case tags that are real search terms (a mix of topical and category), not 15 generic labels. They become the live site's JSON-LD `keywords` and per-tag `article:tag` meta.
- Include 2 quiz questions, each with 4 realistic options and sharp feedback. Source-cite at least one question.
- Add 2-3 sources to frontmatter with SPECIFIC URLs (not homepage roots). Verify each URL exists before citing. Do not cite Wikipedia.
- **CRITICAL: Verify every source title against the publisher's actual catalog.** Four fabricated-source-title incidents have been caught in manual review (online-001 CIS title, online-009 Alt News title, seaa-001 Misuse of Drugs Act, ukeu-005 VisitBritain Pub Etiquette Guide). If you cannot find a real publication matching the title you want to cite, find a different real source.
- Save the new file at the correct folder + prefix path with `status: draft`, `version: "v1.0"` (always quoted, "v" prefix required), `last_updated: <today's date in ISO format YYYY-MM-DD>`. The version stays at `"v1.0"` for the first publish. The website renders these as `Last updated Jun 07, 2026 · v1.0`.
- **Visitors lessons:** save at `04-foreigners-to-india/visitors/lessons/{id}-{slug}.en.md` with `cluster: visitors`, `subtopic:` the lesson's visitors subtopic id from taxonomy.json, `audience: [visitors]` and `languages: [en]`. Use the taxonomy `slug` exactly.

### Stage 2.5: Image prompt (nano_banana_prompt)

The article needs an image prompt that will be fed to nano-banana later by the platform owner. Generate it here, as part of frontmatter, so it travels with the article and stays auditable.

**Inputs you need:**
- `learncivicsense-content/IMAGES-README.md` — the master image protocol (style, base prompt template, per-cluster spot colors, mood guidance, length rules, and §3a on writing scenes Gemini renders reliably).
- `learncivicsense-content/data/easter-eggs.json` — single source of truth for Easter eggs (allowlist + no-go list + rotation log).
- The article's "The moment" section (or its equivalent opener) — for the scene description.
- The article's intensity assessment (light / medium / heavy) — judge from the topic.

**Procedure:**

1. Determine the cluster's spot color from IMAGES-README.md §2 (visitors: ultramarine blue `#3B4FB5`).
2. Determine the article's topic intensity (light / medium / heavy). Heavy topics: crowd deaths, drunk driving, monument vandalism, menstrual hygiene, sensitive sites. Medium: structural-failure-with-agency topics. Light: queue / restaurant / lift etiquette.
3. Pick 1 Easter egg from easter-eggs.json's allowlist where:
   - The egg's `topic_intensity` includes the article's intensity.
   - The egg does NOT appear in the last 5 entries of `rotation_log.entries` (5-article cooldown, across all clusters).
   - Use deterministic selection: sort the eligible eggs by id, then index with `int(md5(article_id).hexdigest(), 16) % len(eligible)`.
   - Prefer a category that complements the cluster where the deterministic pick is a poor thematic fit AND you can justify the override in the log.
4. Two eggs is allowed only if both are atmospheric/peripheral and the composition has clear space for both. Single egg is the default.
5. NEVER pick from the `no_go_list`.
6. Compose the prompt from the IMAGES-README.md §3 template by substituting `{SPOT_COLOR_NAME}`, `{BACKGROUND_HEX}` (always `#F2EDE0`), `{ARTICLE_SCENE_DESCRIPTION}` (2-3 sentences abstracted from "The moment" into a locale-agnostic visual, no Indian signage, no identifiable people, no specific places), `{EASTER_EGG_PROMPT_FRAGMENT}`, and `{ARTICLE_MOOD_KEYWORDS}` (3-5 mood words per §4). Write the scene by IMAGES-README §3a.
   - **Visitors exception:** India is the subject, so the scene may be recognisably Indian (an auto-rickshaw stand, a temple forecourt, a railway platform, a street-food stall), but still with no lettering or sign text, no named or identifiable landmark and no identifiable people. The visitor is never drawn as an exotic outsider or by a racial or national stereotype, and Indians are never drawn as a backdrop or a spectacle.
7. Save the composed prompt as a `|` block scalar under the `nano_banana_prompt:` frontmatter key, right after `meta_description:`.
8. Update `easter-eggs.json`'s `rotation_log.entries` with `{article_id, egg_ids_used, generated_at}` and append the article id to the egg's `last_used_articles`, so the next run honours cooldown.

### Stage 2.6: Image alt text placeholder

Author a placeholder `image_alt` in frontmatter. 80-150 characters describing what the image WILL show once generated, derivable from the `nano_banana_prompt`'s scene description. The platform owner re-touches it after seeing the actual image; the placeholder ensures no article ships without alt text.

### Stage 2.7: Image-prompt sensitivity check

Apply Path C sensitivity discipline to the image prompt before publishing. The image must not visually code the community / region / faith / occupation that the article deliberately doesn't single out.

- **Faith.** No identifiable religious markers (cross, om, crescent, khanda, dharma wheel, tradition-specific prayer beads), and no faith-specific architecture, unless the article is a sacred-cluster or faith-site lesson where the site IS the subject; in that case follow the OWNER AMENDMENT image rules below.
- **Class.** No figure visually class-coded: no torn clothes signifying poverty, no luxury markers signifying wealth, no cleaning or service staff drawn as a separate lower tier. Mixed-class crowds are fine; class as a marker on an individual figure is not. This applies with full force to every `spitting-and-hygiene` image and to every visitors lesson about vendors, staff, begging or bargaining.
- **Gender.** Mixed crowds by default. Do not feature only one gender unless the article's content demands it.
- **Festival / faith-and-environment.** No single tradition's festival markers as the central subject. Use abstract crowd or public-space scenes that read across traditions.
- **Heavy topics.** No exploitative or sensationalist imagery. No depicted death, no blood, no falling figures. Sober and respectful.
- **Nobody humiliated.** No figure is being scolded, cornered or shamed in frame. The courtesy in the scene is ordinary and unremarked.

If the picked Easter egg fails the same check, swap to another allowlisted egg that meets the bar, and say so in the log.

### Stage 3: Auto-lint
Run `python3 learncivicsense-workflow/04-auto-lint/lint.py --repo learncivicsense-content/` from the project root (since 2026-12-14 `--repo` also scans `04-foreigners-to-india`). Catalog issues for THIS article.

### Stage 4: Citation URL verification
For each source in frontmatter, verify the URL via:
```
curl -sIL --max-time 10 "<url>" | head -3
```
- 200 OK or 302 → ok (follow redirects).
- 404 / timeout / dead → REPLACE the URL.
  - Indian laws: `https://www.indiacode.nic.in/` with a `note:` giving searchable terms.
  - Indian government documents: the publishing ministry's domain (e.g. `https://morth.nic.in/sites/default/files/<PDF>`).
  - WHO / international research: the institution's main domain.
  - RBI: `https://www.rbi.org.in/`. UK: gov.uk. Singapore: sso.agc.gov.sg or the relevant agency.
  - NEVER invent URLs.
- **403 / 418 / 429 bot-deflection.** A growing set of official hosts serve documents normally to a browser and refuse every command-line client, including with a browser user-agent. Known members: `sso.agc.gov.sg`, `ibir.deutschebahn.com`, `uaelegislation.gov.ae`, `mta.info`, `ntcp.mohfw.gov.in` (page routes only; its PDF assets serve normally), `malaysia.travel` (Cloudflare challenge; added 2026-08-31). If the fetch tool retrieved the document and you read it, KEEP the exact document URL rather than degrading to a homepage, and add a line to that source's `note:` recording the 403 so a future link-check failure is not misread as link rot. Record it in the PUBLISH-LOG too. Precision for the reader beats a clean curl exit code.
- **Known link rot (2026-08-23):** `ncrpindia.org` now redirects to an unrelated domain. For NCRP / Indian cancer statistics use ICMR-hosted documents (e.g. the NCRP 2020 press release PDF on icmr.gov.in, verified in hygiene-003) or `ncdirindia.org`. Do not cite ncrpindia.org.
- **Recency check (REQUIRED, added 2026-12-14 after three runs proved it):** for any source older than roughly 12 months that states an operational rule, fee, figure or procedure a reader will act on, search for a later revision before citing it, and record the check in that source's `note:`. This would have caught sacred-011's superseded Golden Temple board, and it caught the expired AMRUT mission period in water-009 and the Notre-Dame fee question in ukeu-018. Visa, registration, payment, pharmacy and health rules in the visitors module change often: never skip it there.

### Stage 5: Voice review
Re-read `00-blueprint/02-voice-and-tone.md`. Check the lesson against the voice attributes:
- Pride-based, not shame-based
- Practical over philosophical
- Specific over generic
- Honest about systems (acknowledge structural failure where relevant)
- Confident not bossy
- Indian English
- No blacklist phrases (civilized, world-class, third world, we must all, etc.)
- No reflective listening
- No influencer-speak
For a visitors lesson, also check every point of the README's Tone section and the banned voices listed in the VISITORS MODULE section.
Edit the body to fix any violations.

### Stage 6: Sensitive-topics review (BACKSTOP, no longer the primary gate)

The `authoring` field is now the primary gate and it runs before you write a word. Stage 6 remains as a backstop for the case the flag missed something.

If you find religion / gender / caste / regional / named-community content in an article flagged `auto` whose `sensitivity_note` does NOT already name that axis:
- STOP processing this article.
- Set `status: draft` (the linter accepts only draft, review and published) and record "needs human review" in the log and the run summary.
- Log in PUBLISH-LOG: "Deferred for human review, sensitive content found in an `auto`-flagged article."
- DO NOT add it to PUBLISH-MANIFEST.json.
- **Also flag the taxonomy entry itself as mis-classified in your run summary**, naming the ID and the axis, so the platform owner can correct the `authoring` field. A Stage 6 catch on an `auto` article is now evidence of a classification bug, not just an article problem.
- Move to the next eligible article.

For the 2026-08-23 opened set and for every visitors lesson carrying an "OWNER 2026-12-14" clause, the named axis (faith, class, gender, caste, politics, ethnicity, etc.) is EXPECTED content, not a Stage 6 catch; handle it under the OWNER AMENDMENT and VISITORS MODULE rules and defer only if the draft develops a problem on an axis the note does not cover, or a judgment call you cannot resolve safely.

Additional sensitivity checks (all previously caught in manual review):
- **No collective-stereotype framing about Indians abroad.** Don't write "the Indian-traveler-abroad-jumping-queue genre" or "Indians at buffets". Anchor lessons in the rule, not in the stereotype.
- **No Western political binaries imported.** Don't use "left-leaning / right-leaning" for Indian political alignment. Use "outlets aligned with your existing views".
- **No bias-target catalogs.** Don't list "of a politician you don't like, of a community you don't trust". Use universal cognitive-bias framing.
- **No "never invited again" rejection-coded language.** Use "relationship cost" or similar.
- **Visitors lessons: no stereotype in either direction.** Not about Indians, and not about the visitor's nationality, race or religion.

For an `auto-review` article, read its `sensitivity_note` again at this stage and write one paragraph in the PUBLISH-LOG explaining specifically how the draft handled the named risk. That paragraph is what the platform owner reads first. Write the same paragraph for every sensitive visitors lesson, published or held.

### Stage 7: Citation content verification
For each source, confirm the lesson's claim is consistent with what the source actually says.
- Verify act name + year + section number.
- Verify quoted statistics against the source's published figures.
- Verify the SCOPE of a rule, not just its text. A code that applies to one class of ticket-holder is not a code that applies to everyone; say which. This caught a real error on global-009.
- If a claim seems shaky or unsourced, soften the claim or remove it. Removing beats hedging.
- Every number and every contestable factual claim in the body must trace to a listed source (`00-blueprint/07-citation-and-research-standards.md`, "When you must cite"). Common knowledge and clearly framed observation do not need one.

### Stage 8: Apply all fixes
- Ensure `tldr:` has 3-4 one-line takeaways, each in quotes.
- Ensure `meta_description:` is present, 150-160 chars, third-person search-snippet register, NOT a copy of a TL;DR bullet.
- Replace ALL em-dashes (—, –, --) with commas, periods, semicolons, or parentheses (body, frontmatter source titles, AND quiz options).
- Trim body to the format limit: scenario ≤600, comparison ≤650, rule ≤500. The count covers ONLY the markdown body; frontmatter is excluded.
- Break sentences over 30 words at natural punctuation.
- Apply voice corrections.
- Set `version: "v1.0"`, `last_updated: <today YYYY-MM-DD>`.
- Set `status: published` **only if `authoring` is `auto`** AND the lesson clears its publish threshold (see Stage 10, including the elevated thresholds). If `authoring` is `auto-review`, leave `status: draft`.
- **Verify image metadata:** `nano_banana_prompt` exists as a multi-line YAML string with the right cluster spot color and the chosen Easter egg; `image_alt` exists at 80-150 chars; `easter-eggs.json` rotation_log updated. Do not finish without them.

### Stage 9: Final lint
Re-run `python3 learncivicsense-workflow/04-auto-lint/lint.py --repo learncivicsense-content/`. It MUST end with 0 errors AND 0 warnings, for this article and for the whole repo (house rule: the website runs the same check before every deploy, and one failing file stops the deploy). Iterate until clean. Expect 2-3 iterations to land under the word limit; this is normal.

### Stage 10: Quality scoring
Score against the rubric (7 dimensions, 1-5 each, total /35) from `05-editorial-checklists.md`: Clarity, Specificity, Voice fidelity, Structural integrity, Source defensibility, Action utility, Cluster cohesion.

Default threshold: ≥30/35 with no dimension below 4. This applies to every non-sensitive visitors lesson from the very first one (the owner's 2026-12-14 decision: no draft-first period).

**ELEVATED THRESHOLD (OWNER AMENDMENTS):** any lesson whose `sensitivity_note` contains an "OWNER 2026-08-23" or an "OWNER 2026-12-14" clause publishes only at **≥33/35** with no dimension below 4. At 30-32, leave `status: draft`, log as awaiting the owner's read, and do NOT add it to PUBLISH-MANIFEST.json.

- Passes, `auto`: stay published.
- Passes, `auto-review`: stay draft, logged as awaiting human read.
- Fails: revert `status: draft`, leave `version: "v1.0"`, log as "Deferred, quality score X/35, lowest dimension Y". DO NOT add to PUBLISH-MANIFEST.

### Stage 11: Log entry to PUBLISH-LOG.md
Append to `learncivicsense-workflow/PUBLISH-LOG.md` using the template at the bottom of that file. Include lint findings, citation URL outcomes, recency checks, voice verdict, quality score, body word delta, the voice anchor(s) you used, and the `authoring` value the article carried. Insert your new entry ABOVE the "## Template for future entries" section. Compose the entry in a run-unique scratch path (see guardrails), never a shared one.

### Stage 12: Update PUBLISH-MANIFEST.json (build trigger)

For EACH article published in this run with `authoring: auto`, append to `newly_published_since_last_build`:

```json
{
  "id": "<lesson-id>",
  "slug": "<slug from frontmatter>",
  "title": "<title from frontmatter>",
  "cluster": "<cluster ID>",
  "subtopic": "<subtopic ID from frontmatter>",
  "format": "<scenario|comparison|rule>",
  "url_path": "/<cluster>/<slug>",
  "file_path": "<path under learncivicsense-content/>",
  "published_at": "<ISO 8601 timestamp with +05:30 offset>",
  "quality_score": <int from stage 10>,
  "publish_mode": "autonomous-authored"
}
```

For visitors lessons, `cluster` is `visitors`, so `url_path` is `/visitors/<slug>` (the module's planned route; the site does not serve it yet).

Then update top-level fields:
- `last_publish_at`: ISO 8601 timestamp now.
- Increment `stats.total_published_lessons` by the count actually published.
- Recompute `stats.remaining_eligible_drafts` as the count of unwritten planned lessons whose `authoring` is `auto` or `auto-review`, plus any `status:draft` files on disk in those same categories.
- Recompute `stats.estimated_days_to_pivot_at_2_per_day`.

Do not touch `previously_built_in` or `last_built_at` — those are owned by Claude Code's rebuild process.

Articles that were deferred, quality-failed, or are `auto-review` drafts DO NOT go in the manifest.

### Stage 13: Refresh the planning lists, then stop
Run `python3 learncivicsense-workflow/04-auto-lint/generate_content_scope.py` from the project root. It rewrites `CONTENT-SCOPE.md` and the generated blocks of `HIERARCHY.md` from taxonomy.json and the lesson files' real statuses.

Then STOP. Do NOT commit, push or open a pull request. The house rule is "open a pull request, never push to main", and Claude Code does that from the files you leave on disk. List every file you created or changed in the run summary so the owner can hand them over.

## OWNER AMENDMENT (2026-08-23) — the former-manual set

On 2026-08-23, in an interactive Cowork session, the platform owner opened 17 formerly-`manual` lessons for autonomous authoring and taxonomy.json was bumped to v1.4 to record it: hygiene-011, hygiene-014, water-009, ukeu-018, sacred-002, sacred-003, sacred-005, sacred-006, sacred-007, sacred-010, sacred-011, sacred-012, seaa-004, seaa-007, seaa-009, seaa-011, seaa-013. (hygiene-002 and hygiene-003 were authored and published in the owner's session the same day.) Each opened lesson carries an "OWNER 2026-08-23" clause in its `sensitivity_note`. These rules are binding for that set:

1. **Elevated publish threshold, restated:** publish only at ≥33/35 with no dimension below 4. At 30-32, leave `status: draft` for the owner. This is the owner's explicit instruction and overrides the default ≥30.
2. **Judgment calls stay drafts.** If any framing decision on a faith / class / gender / community axis could be made two defensible ways and the blueprint does not settle it, take the safer framing AND leave the article as `status: draft`, with a log paragraph naming the fork you faced. Publishing is reserved for articles with zero open judgment calls.
3. **Faith-set discipline** (all sacred-*, ukeu-018, seaa-004, seaa-007, seaa-009, seaa-011, seaa-013, and the faith-adjacent edges of water-009): re-read the religion section of `00-blueprint/04-sensitive-topics.md` before drafting, every time. Use each community's own preferred name. Rotate which faith leads across lessons. Cite the tradition's own institutions or authorities for etiquette claims. Never rank faiths, never adjudicate doctrine or practice, never reference current religious-political controversies. Write as a respectful guest, not an anthropologist.
4. **Faith-site images:** for lessons where a faith site IS the subject, the sacred cluster's warm mustard spot color applies and the site may be architecturally identifiable at the level the lesson requires, but: no worship acts depicted as spectacle, no faces in devotion as the focal point, no single tradition's markers in lessons that cover several traditions, and the "nobody humiliated" rule with full force.
5. **water-009 is re-scoped.** Its `sensitivity_note` carries the owner-confirmed municipal re-scope (lake pollution, immersion-day cleanup, dredging budgets). Faith is treated with respect but is not the subject. Adjust the title to the municipal scope. Read `sacred-015` as an additional anchor.
6. **seaa-004 (modesty layer):** describe rules factually by place and context; never lecture on dress, never gender-blame, never editorialise on the rules' merits. Frame as briefing for a guest in another country's legal and cultural context.
7. **The three held-back lessons, seaa-006, seaa-008, seaa-010, remain `manual`. Never author them.** The owner writes those personally. This list is exact; do not infer additions or removals.
8. Everything else in this file (2/day cap, wave order, Stages 1-13, fail-closed on `manual` or absent flags) applies to the opened set unchanged.

## VISITORS MODULE (2026-12-14)

On 2026-12-14, in an interactive Cowork session, the platform owner asked this job to write the Phase 4 module for foreign visitors to India, two lessons a day, and taxonomy.json was bumped to v1.5 to plan it: 64 lessons, `visit-001` to `visit-064`, in 10 subtopics under `visitors_module`, all `authoring: auto`. These rules are binding for the module:

1. **Thresholds (owner's decisions).** The 21 lessons with `sensitive: false` publish at the default ≥30/35, from the first one. The 43 lessons with `sensitive: true` carry an "OWNER 2026-12-14" clause: publish only at ≥33/35 with no dimension below 4, and OWNER AMENDMENT rule 2 (judgment calls stay drafts, with a log paragraph naming the fork) applies to them in full. The highest-risk lessons are visit-042 (LGBTQ+ travellers), visit-050 (caste), visit-052 (Kashmir, the Northeast and Pakistan) and visit-062 (discrimination against African visitors): expect forks there, and hold rather than guess.
2. **The reader is a foreign visitor in India in good faith:** a tourist, a business traveller, a student on an India programme, a diaspora visitor seeing India as an adult for the first time, or a correspondent or researcher. Write to them in the second person. Do not write to Indians.
3. **Tone, from `04-foreigners-to-india/README.md`:** respectful of the visitor (never lecture); honest about Indian civic friction (do not pretend the streets are clean and the queues hold); empowering, not condescending (Indian customs are understandable, not exotic); practical (what to do, not what India "is"); and regional variation leads (what works in Mumbai does not apply in Imphal). Never use: "India is a land of contradictions", "You must respect our culture", "Things are different here", "Welcome to incredible India", or any tourism-board register.
4. **What changes from the India-reader voice.** The anchor patterns written for Indian readers abroad do not transfer as they are: give prices in ₹ as the visitor will pay them, without currency conversions unless a source gives one; keep "be the rare X" or "default to X" closes only when they read as an invitation to a guest, never as a correction. Pride-based becomes guest-and-host: neither side is shamed. Do not present India as the deviant column, and do not present the visitor's home culture as the deviant column either.
5. **Sources.** Cite Indian sources, not guidebooks (the README's principle 3): Ministry of Tourism, ASI, Bureau of Immigration and the e-visa portal, Indian missions abroad, state tourism boards, municipal bodies, CPCB, IMD, FSSAI, CDSCO, NPCI and RBI, Indian academic work, and each tradition's own institutions for etiquette claims. A foreign government's travel advice may be cited alongside an Indian source, never instead of one, for a claim about India. Lonely Planet, travel blogs and Wikipedia are not sources.
6. **Do not duplicate the platform.** Many visitors topics already have an India-reader lesson (each `sensitivity_note` names it: sacred-001 to sacred-010, spaces-001, traffic-009, host-005, global-008 and others). Read it, agree with its facts, and write what the visitor needs that it does not cover. If the two would disagree on a fact, verify, use the correct one, and flag the other lesson in the run summary rather than editing it.
7. **Formats come from taxonomy.json** (comparison-first, as the README asks). A comparison lesson compares places within India and the visitor's likely home context; it never ranks them.
8. **Fact-heavy practical lessons** (the whole `safety-and-infrastructure` subtopic, plus visit-026, visit-030 and visit-058): health, water, air quality, pharmacy, money, visa and registration rules change often. Apply the Stage 4 recency check to every source, give emergency numbers only from an official page you have read, and never give medical or legal advice beyond what the official text says.
9. **Images:** ultramarine blue `#3B4FB5` (IMAGES-README §2) and the visitors exception in Stage 2.5 step 6. Faith-site visitors lessons follow OWNER AMENDMENT rule 4, but use the visitors colour, not mustard.
10. **The website does not show visitors lessons yet.** It reads lessons only from `02-clusters` and `03-abroad`, and `/visitors/` is a placeholder page. Publishing a visitors lesson sets its status and manifest entry; it goes live only after Claude Code ships the site change described in `CLAUDE-CODE-BRIEF-VISITORS-2026-12-14.md` (project root). Say so in the run summary until that brief is done.
11. Everything else in this file (2/day cap, fail-closed flags, Stages 1-13, the guardrails) applies to the module unchanged.

## Self-contained guardrails

- NEVER author a lesson whose `authoring` is `manual` or absent. Fail closed, every time.
- NEVER publish an `auto-review` lesson. Draft only.
- NEVER publish an OWNER-2026-08-23 or OWNER-2026-12-14 lesson below 33/35 or with an open judgment call. Draft only.
- NEVER invent URLs or source titles. If you cannot find a real document, find a different real source.
- NEVER skip lint. Iterate until 0 errors and 0 warnings.
- NEVER process more than 2 articles per run.
- NEVER commit, push or open a pull request; Claude Code does that.
- NEVER edit a published lesson, a draft awaiting the owner, or a Hindi or Marathi file. If you find a problem in one, report it in the run summary.
- ALWAYS read the cluster's voice anchor(s) before drafting. Voice consistency across clusters is the platform's editorial backbone.
- ALWAYS write temporary files to a run-unique scratch directory (for example `/tmp/run-YYYY-MM-DD-HHMM/`), never to a shared name such as `/tmp/entry.md` or `/tmp/newentry.md`. A stale file from an earlier run was spliced into PUBLISH-LOG.md at least twice in August 2026 because a shared scratch name could not be overwritten.
- If `/Users/rajatg/Documents/Claude/Projects/civic sense/` doesn't exist, STOP and print a clear error.
- If the next eligible article has been written by the platform owner between runs, skip it and move to the next.

## At the end of your run, print this summary

```
Date: YYYY-MM-DD
Mode: authoring (article-level eligibility; owner amendments 2026-08-23 and 2026-12-14)
Articles attempted: 2
Published: N (list IDs, authoring flag, voice anchors used, quality scores)
Drafted for your review: M (list IDs, and the one-paragraph note on how each handled its named risk)
Deferred: K (list IDs and reason)
Taxonomy mis-classifications found: none | <IDs and the axis that was missed>
Problems found in other lessons (not edited): none | <IDs and the problem>
PUBLISH-MANIFEST.json updated: yes/no (count of new entries)
Visitors module: P published, Q drafts, R not written (of 64)
Website: visitors lessons are not shown on the site until CLAUDE-CODE-BRIEF-VISITORS-2026-12-14.md is done
Autonomous queue remaining: X auto + Y auto-review = Z articles, ~Z/2 days
Owner's queue (untouched): 10 drafts awaiting a decision + 3 manual (seaa-006, seaa-008, seaa-010)
Next 2 in queue: <IDs>
Files created or changed this run: <list>
Next step for the user: ask Claude Code to open a pull request with these files (house rule: never push to main), then rebuild per REBUILD-INSTRUCTIONS.md.
```

Begin now. Read taxonomy.json first and pick the next 2 eligible articles by their `authoring` field in Wave priority order (today that means the visitors module, `safety-and-infrastructure` first), read the anchors and documents this file names, and work through the full Path C workflow carefully. Take whatever time is needed.