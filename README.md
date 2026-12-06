# Vijay Bommireddy — personal website

Public portfolio: https://Vijay-glitch495.github.io/

A buildless GitHub Pages portfolio focused on healthcare automation, agents, and LLMs, alongside full-time business intelligence work and independent research. The restrained ivory, ink, and burgundy design uses the owner’s supplied professional portrait.

## Files and deployment

- `index.html`: concise introduction, portrait, and selected project previews.
- `projects.html`: six selected projects in three sections: automation and evidence, research and retrieval, and applied analytics.
- `research.html`: publications, filters, citation export, interests, and research news.
- `experience.html`: professional outcomes, employment, education, and résumé download.
- `peer-review.html`: Service page covering awards judging, research mentoring, and conference and journal review, with track-specific roles.
- `contact.html`: contact form, direct email fallback, and professional profile links.
- `sitemap.xml`: canonical public page URLs.
- `thanks.html`: return page after a contact-form submission.
- `styles.css`: responsive presentation, keyboard focus styles, and print support.
- `visuals.css` and `visuals.js`: illustrated project cards, automatically playing three-step walkthroughs, subtle entrance effects, and a persistent pause-motion control. The operating system’s reduced-motion setting is respected.
- `assets/project-art/`: optimized original concept artwork and generation prompts.
- `script.js`: mobile navigation, publication filters, BibTeX copy, contact validation feedback, submission progress, and a prefilled email fallback.
- `projects/careflow/`: runnable approval-gated administrative workflow prototype, CLI, browser demo, tests, and README.
- `projects/evidence-ledger/`: runnable citation-auditing and lexical-retrieval prototype, CLI, browser demo, tests, and README.
- `projects/shared/`: shared demo presentation and browser helpers.
- `assets/`: portrait, exploratory project figure, résumé PDF, and favicon.
- `.nojekyll`: serve static files directly.

No build tool, package installation, or frontend API keys are needed. Publish `main` from the repository root in GitHub Pages settings. The site itself includes no analytics scripts. Contact submissions are handled by an external service as described below.

## Contact form: one-time owner activation required

The form uses a standard HTTPS POST to FormSubmit, addressed to `vijaybommireddy1@gmail.com`. This exact address was selected by the site owner. The `email` field supplies the visitor's reply address; `name`, `topic`, and `message` provide request context.

1. In the owner’s Gmail inbox, open the FormSubmit email titled **Action Required: Activate FormSubmit on https://vijay-glitch495.github.io/** and click **Activate Form**. Activation messages were confirmed in the inbox on October 21, 2026.
2. Submit a new test from the published website and complete the provider’s verification step.
3. Confirm that the message arrives and that Reply targets the visitor’s email address.

Automated setup was blocked by the provider. Inbox delivery has **not yet been verified**, and deployment alone does not activate it. The mailto link remains available for direct contact. After activation, record the verification date here.

The provider's default CAPTCHA is retained, `_honey` is an empty honeypot, and `_next` points to the absolute `https://Vijay-glitch495.github.io/thanks.html` URL. The form uses native browser validation and POST navigation. It names missing/invalid fields, shows progress, prevents rapid repeat clicks during navigation, and restores the button on return or timeout. It does not claim delivery in JavaScript. The fallback email link carries the entered subject and message into the visitor’s email application. This static site has no submission database or Gmail credentials.

Provider documentation: https://formsubmit.co/documentation

Provider privacy policy: https://formsubmit.co/privacy.pdf

If changing the recipient, update the form action, mailto links, thank-you page, and documentation, then activate and verify the new destination.

## Content maintenance

Edit the relevant dedicated HTML page. Navigation and footer markup is included on every page so links work without JavaScript. Update those shared regions consistently when changing navigation. The homepage script redirects old `/#research`, `/#projects`, `/#experience`, `/#service`, and `/#contact` links to their new pages. Each page has a unique title, description, canonical URL, and active navigation state. When adding publications, update filter counts and BibTeX in `script.js`. Distinguish published papers, accepted work, and preprints. Keep conference service track-specific. The November 11, 2026 email audit confirms **JMIR Formative Research: 1 review; Journal of Medical Internet Research: 2 reviews; JMIR Research Protocols: 1 review; JMIR AI: 1 review** (5 completed reviews across 4 journals). These are separate journal-level counts; do not count the parent JMIR heading as another review. Do not publish manuscript assignments, private correspondence, or review contents.

The portrait was supplied by the owner on October 21, 2026; its original JPEG bytes are used without image editing. Employment, education, and professional outcome figures follow the owner's résumé, which is published with permission at `assets/Vijay_Bommireddy_Resume.pdf`. Replace that file to update the download.

The VALID-Agent figure comes from the [project repository](https://github.com/Vijay-glitch495/VALID-Agent/blob/main/docs/valid_agent_real_dashboard.png). It is exploratory: the source README explains heuristic labels, reconstructed fields, and scoring assumptions. Equipment Health Monitoring uses synthetic data. Food Demand Analysis describes repository artifacts and verified CSV coverage, not a measured business improvement. The project page is intentionally capped at six: CareFlow, Evidence Ledger, VALID-Agent, Medical RAG Chatbot, Equipment Health Monitoring, and Food Demand Analysis. Earlier repository work is retained on GitHub; the website does not enumerate the full account. Keep tutorial lineage and source acknowledgments with the selected studies.

## Academic service and reusable bio

`BIO.md` contains a reusable professional biography. Use **ACM FAccT 2027 — Reviewer** as a standard conference-service entry and include it as academic service in the homepage bio and Experience page. The owner requested plain reviewer labels without a separate featured invitation card. The owner supplied the OpenReview acceptance confirmation on October 28, 2026, for profile `~Vijay_Bommireddy3`. Vijay subsequently confirmed review completion on November 20, 2026. The page now states “Review completed”; no numerical count or Program Committee title is inferred. Do not publish manuscript details. The existing JMIR Formative Research record remains one completed review.

## Public research references

- https://scholar.google.com/citations?user=rnRZpr8AAAAJ&hl=en (owner-supplied correction on November 3, 2026; use this profile in both visible links and homepage `sameAs` metadata)
- https://orcid.org/0009-0002-7639-6702 (owner’s ORCID iD, verified from an ORCID notification on October 23, 2026; linked from the homepage, Research, Contact, and shared footers)

- https://arxiv.org/abs/2609.06391
- https://doi.org/10.1109/ICIRCA54612.2022.9985724
- https://doi.org/10.1109/ICIRCA54612.2022.9985708
- https://doi.org/10.1109/ICESC54411.2022.9885619
- https://openreview.net/profile?id=~Vijay_Bommireddy3

## Prototype verification

Run from the repository root:

```bash
node --test projects/careflow/core.test.mjs projects/evidence-ledger/core.test.mjs
```

The prototypes share their engines between browser demos and CLIs. Examples are fictional software fixtures. They are not patient data, clinical studies, or evidence of deployment. The optional Ollama adapter has transport-stub tests; no real-model performance is claimed. Each project README defines its scope, reproduction steps, and limits.

## Motion and project selection

Project walkthroughs start automatically when their explanations enter the viewport and loop at five-second intervals. Manual step selection or each walkthrough’s Pause button stops that walkthrough. Focusing its controls pauses automatic playback for reading; Play can explicitly resume it. Global Pause motion controls on the Projects page and in the footer persist across visits. Device reduced-motion settings always take priority. Background tabs and offscreen walkthroughs suspend their timers. Decorative image and workflow animations run only while visible and stop with the same controls. None of these presentation animations executes project code.

Each project has a distinct automatic motion treatment: documents passing an approval gate (CareFlow), a quotation highlight and citation link (Evidence Ledger), trajectory and revisit tracing (VALID-Agent), passage scanning and retrieval (Medical RAG), a sensor waveform and classifier (Equipment Health), and report bars with row selection (Food Demand). All illustrations are conceptual, not measured outcomes or actual product screenshots. The website lists exactly six selected projects; additional repositories remain accessible from the GitHub profile.

## DeepMath posters and November 2026 service update

The Research page includes a separate `#posters` section for two DeepMath 2026 conference poster acceptances, presented October 29–30 in Columbus, Ohio. Presentation status is based on the owner's November 1 confirmation; the owner clarified on November 2 that both are conference poster acceptances. Count them as two accepted conference posters, separate from full conference-paper publications and reviewing service. The supplied Hankel poster is published unchanged; the weight-sharing poster was newly prepared from the supplied manuscript. Both downloads are 48 × 36 inch PDFs. **The source manuscripts are not published.** Presenter attribution is used because the supplied manuscripts omit author names.

`assets/posters/` contains the two posters and optimized WebP previews. The new poster's proof, analytical illustration, accuracy table, and bounds follow the supplied text. The 77.5% and 7.7% figures use different baselines; 80 of 160 fits reached the iteration cap. No classification advantage is claimed. Rebuild the new poster with `python scripts/build_weight_sharing_poster.py` (ReportLab, Matplotlib, PyMuPDF, and Pillow). The weight-sharing poster uses a distinct indigo, sage, and terracotta design, a centered serif title, shape-coded side-by-side schedule diagrams, and an asymmetric layout. Its presenter block uses the existing portrait asset; it does not copy artwork from the Hankel poster. The script rebuilds both its PDF and WebP preview without requiring a manuscript upload.

IEEE ISCAS 2027 is listed with 7 completed reviews, confirmed by distinct submission acknowledgments in the November 11, 2026 email audit. TRUSTMORE 2026 and ICACCM 2026 are listed as reviewer service without completion counts or committee titles. TRUSTMORE is a workshop at IEEE BigData; ICACCM is technically co-sponsored by IEEE UP Section. These additions are separate from FAccT service and the JMIR journal reviews. No review assignments or private correspondence are published.

Official venue references:
- https://2027.ieee-iscas.org/
- https://trustmoreai.github.io/workshop2026/
- https://bigdataieee.org/BigData2026/program/workshops/
- https://www.icaccm.in/
- https://deepmath-conference.com/

## NeurIPS workshop service and presentation wording

The peer-review page has a dedicated `#neurips-workshops` section with nine 2026 workshop reviewer roles: AI4DD, AI4GOOD, AI4Science, BrainBodyFM, DiffuLM, GlobalSouthAI, Interp4Discovery, Verify-Agents, and WiML. The names and year were read from the owner's `Venues _ OpenReview History.pdf`, captured October 17, 2026, which lists each under **Your Active Consoles** as **Reviewers**. The source establishes reviewer-console membership; no completed-review count is inferred. These are workshop roles, not NeurIPS main-conference reviewing. UserSim is excluded because the available email only acknowledges an application. Do not publish the source account-history PDF or private review assignments.

The DeepMath section heading is now **DeepMath 2026 — Accepted conference posters**. The public website uses plain reviewer labels and lists FAccT with the other conferences. The FAccT entry now records review completion based on the owner’s November 20, 2026 confirmation.

## Light and dark themes

Every page, including both project demos and the thank-you page, has an accessible icon-only sun/moon toggle. `theme.js` applies the stored preference before the page renders, otherwise follows the device preference. A manual choice persists across pages and reloads; blocked local storage still allows switching for the current page. `theme.css` covers navigation, content, forms, and animated diagrams without recoloring photographs or scientific posters. Icon transitions respect reduced-motion preferences.

## November 3, 2026 link audit

Corrected the Google Scholar profile ID in the homepage, Research page, and structured profile metadata. Checked all nine HTML pages for existing internal files and section anchors. The six linked project source destinations exist on GitHub, and conference, arXiv, and FormSubmit privacy links respond. DOI links resolve to the matching IEEE Xplore document IDs; IEEE returns an automated-client response rather than full article content. ORCID responds with its JavaScript application. Google Scholar and OpenReview require automated-access verification, and LinkedIn restricts automated requests; these responses do not establish broken profile URLs. The exact owner-supplied Scholar URL is retained. Email links and the contact-form action were inspected without submitting a message; inbox delivery remains unverified as documented above.

## November 11, 2026 peer-review update

- **CACE 2027:** Program Committee Member, Posters track. The EasyChair notice states that the owner was added to the committee for poster reviewing; the owner subsequently confirmed accepting and supplied a dashboard showing “PC member (Posters).” Do not infer completed reviews or a main-paper-track role. Official venue: https://cscan-infocan.ca/cace-2027/
- **ACM SIGCSE TS 2027:** Program Committee Member & Reviewer. The November 10 committee notification and the public Program Committee: Reviewers listing confirm this role. Preserve the existing, separately identified ACM Student Research Competition service. Public listing: https://2027.sigcse-ts.acm.org/committee/sigcse-ts-2027-program-committee--reviewers
- **IEEE ISCAS 2027:** Eight acknowledgment messages cover seven distinct submissions. Count the duplicate acknowledgment once; assignment notices are not completed reviews.
- **JMIR:** Five submission acknowledgments cover five distinct submissions across the four journals above. The two Journal of Medical Internet Research reviews are already included in that journal’s total; later editorial decisions, ORCID notifications, and Web of Science updates are not additional reviews.
- **ACM Certified Reviewer:** The editorial email confirms completion of the ACM Peer Reviewer Training and Certification Course and certified-reviewer status. List this under reviewer training, separately from service appointments. Identity verification for journal submission-system badges/pool enrollment is still pending; do not imply editorial-board membership or completed reviews for ACM TIST, TKDD, or HEALTH.

Record only public role labels and aggregate review counts. Do not publish manuscript titles or IDs, correspondence, private invitation/activation links, or review contents. Reviewer applications, profile registration, and invitations alone do not establish completed service. Existing FAccT, AAAI Undergraduate Consortium, ICACCM, TRUSTMORE, and NeurIPS workshop entries are retained without new unsupported counts.

## November 20, 2026 service update

- **ACM FAccT 2027:** The owner directly confirmed that the review is completed. Updated the existing entry to “Reviewer · Review completed.” No count is inferred, and the completion statement is attributed to owner confirmation rather than an email receipt.
- **IMPACT Awards:** The November 17, 2026 Simpler Media Group email confirms appointment as a judge. Added a separate Awards judging subsection; this does not represent an award win or completed assessments. The displayed year is the appointment year. Official program: https://www.simplermedia.com/smg-opens-2027-impact-awards/
- **PLOS Digital Health:** The November 19, 2026 editorial acknowledgment confirms that the review assignment was accepted. Added Peer Reviewer under Journal peer review, without claiming completion or increasing the completed-review totals. Journal: https://journals.plos.org/digitalhealth/

Existing ISCAS and JMIR counts retain their November 11 verification date. No manuscript titles, identifiers, private assignment links, or account information are published.

## AAAI-27 mentor update — November 20, 2026

The consortium chairs’ mentor introduction and the owner’s acceptance reply confirm the AAAI-27 Undergraduate Consortium mentoring appointment. Added Mentor alongside the existing Program Committee Member & Reviewer title in `peer-review.html#aaai-2027`, with a short description of proposal and presentation support. This is consortium service, not main-conference reviewing; no completed mentoring outcome or review count is inferred. The December 6 owner request below authorizes the mentee's name; continue to keep contact details, proposals, and private correspondence off the site.


## December 6, 2026 service refresh

The Service page now leads with 2027 IMPACT Awards judging and AAAI-27 Undergraduate Consortium mentoring. The homepage and Experience page surface those roles alongside ACM SIGCSE TS 2027 Student Research Competition reviewing and ACM FAccT 2027. Existing `peer-review.html` URLs and anchors remain available; shared navigation now reads “Service.”

Current counts supersede historical values above: **ISCAS 2027: 11 completed reviews; JMIR: 8 completed reviews across 6 journals; PLOS Digital Health: 2 completed reviews.** The JMIR breakdown is Journal of Medical Internet Research (3), Formative Research (1), Research Protocols (1), AI (1), Medical Informatics (1), and Perioperative Medicine (1). Counts were checked against official completion acknowledgments on December 6, with duplicate submission acknowledgments counted once.

The awards year is the **2027 edition**, with appointment in November 2026. Assignment notifications confirm judging activity but do not establish a completed-assessment count. The November 20 mentoring introduction and acceptance confirm the AAAI consortium role. Preserve track specificity and distinguish appointments from completed reviews. No professor title, main-conference AAAI reviewing, award win, completed mentoring outcome, or immigration qualification is implied. Do not publish private correspondence, manuscript details, submission identifiers, or access links. The named-mentoring update below records the owner's authorization to list the assigned mentee.

## AAAI-27 named mentoring and consolidated service

The owner requested the professor's and mentee's names on December 6, 2026. The AAAI entry now names Tianming Sha (Stony Brook University), with a link to the student's public profile, and Prof. Jason M. Grant (Villanova University), identified specifically as a consortium co-chair who introduced the mentor–mentee match. No academic-advisor relationship, institutional affiliation for Vijay, or completed mentoring outcome is implied. The earlier blanket exclusion of mentee names is superseded only for this authorized name and public affiliation.

Mentoring and application reviewing remain distinct responsibilities in a single AAAI-27 Undergraduate Consortium entry. Both existing anchors, `#aaai-mentor-2027` and `#aaai-2027`, resolve to that entry. The Experience page uses the same attributions.

Public references:
- https://aaai.org/conference/aaai/aaai-27/undergraduate-consortium-call-for-participation/
- https://shatianming5.github.io/
- https://jmgphd.com/
