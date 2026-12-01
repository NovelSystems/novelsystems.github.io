# Site TODO

Items left out of the 5-page reorganization. Each one needs a decision from Sam. Nothing here renders on the site.

## 1. Removed from the site (Step 2)

Old text can be recovered with `git show HEAD:content/candor.md` and `git show HEAD:layouts/index.html`.

- **CANDOR name and expansion.** "Core Architecture for Non-Deferrence, Oversight, and Reasoning". The CANDOR page spelled it "Non-Deferrence". The Home card spelled it "Non-Deference".
- **Principled Agent Debate (PAD).** Removed from 4 places: the CANDOR page "Architecture" section, the Home card summary, the Home image caption ("CANDOR · Principled Agent Debate"), and the page figure caption ("Principled Agent Debate · Three-model arbitration").
- **34.5% figure.** Removed from 3 places: the status block ("Result: Up to +34.5%"), the tag "Published · +34.5%" (page and Home card), and the Home card summary ("up to 34.5% accuracy improvement over control baselines").
- **SycophancyEval results claim.** Removed with the CANDOR page "Results" section.
- **White paper download mention.** Removed from the "Results" section ("The white paper is available for download.") and from the Home card summary. Also removed: "An arXiv submission is pending."
- **Other CANDOR-page content removed with the body.** The "Problem" section, the tagline, the tags "AI · Multi-agent" and "RLHF · 2026", the status entries "Domain" and "Published: 2026", and the margin note "two opponents, one judge / stability through structured conflict".
- **Home About block.** Removed the paragraph that named CANDOR ("Two technology threads have come out of it ... Both are patent-pending or published and available for review."). Removed "Paper published" from the right-hand aside. "Patent pending" and "Available for review" remain. Confirm that "Available for review" is still accurate.

## 2. Facts not verified (left out)

- What "DEF" stands for. The DEF page has no expansion line.
- DEF Arbitration publication date. The Research entry has no date.
- DDR utility patent application: filing date and application number. The Research entry has no date.
- DDR provisional applications: titles, application numbers, and exact filing days. Research lists them as "(1 of 2)" and "(2 of 2)", both "February 2026". The order is not verified.
- Research status "published" for the DEF repository comes from the task prompt. The repository was not checked.

## 3. PDFs not placed

- There are no PDFs under `static/`. Research has no paper or preprint entries.
- `docs/` holds unpublished Word files: `The Birthmark Standard v1.2.docx`, `SBIR_Phase1_Technical_Volume_DDR_Sensor.docx`, `SBIR_Phase1_Budget_Volume_DDR_Sensor.docx`, `Maritime Dual 1D LiDAR Array.docx`, `2ndProvP - DDR_Supplemental_Provisional.docx`. Decide whether any should become a Research entry.

## 4. CANDOR-era text still in the repo (does not render)

- `docs/README.md` and `docs/Novel Systems.html` (the original design handoff) describe CANDOR, PAD, and "published". They were left unchanged as a historical archive.
- `static/images/candor_courtroom.jpg` and `docs/candor_courtroom.jpg` keep the old filename, as instructed. No template or content file references the image any more (see section 7).

## 5. Other decisions for Sam

- **Old About file deleted.** `content/about/_index.md` never rendered because `hugo.toml` disables the `section` page kind. It held a different bio ("Principal Engineer", education list, prior roles). It was replaced by `content/about.md`, which carries the Home Founder text verbatim. Recover the old text with `git show HEAD:content/about/_index.md`.
- **Unrendered leftovers.** `content/applications/`, `content/contact/`, `content/ip-portfolio/`, `content/technology/`, `data/capabilities.yaml`, and `data/domains.yaml` are never built. `content/contact/_index.md` lists a different email address. Decide whether to delete them.
- **Contact email mismatch.** `hugo.toml` `params.contact` uses a different address than the nav mailto (sam@novelsystems.me). No layout reads `params.contact`.
- **README is out of date.** It describes a `themes/novelsystems/` theme, a dark color scheme, and EB Garamond. None of these exist.

## 6. Visual redesign: open items

- **Mockup placeholder omitted.** The mockup's DEF block had the line "[CONFIRM STATUS LINE]" under the MIT license and repository line. It is not rendered. Supply the status line if one should appear.
- **Mockup placeholder replaced.** The mockup's "[Headshot placeholder]" box is replaced by `static/images/sam_ryan_headshot.jpg`.
- **Repository line is now a link.** In the mockup, the Home DEF repository line was plain text. On the site it links to the repository URL. The text is unchanged.
- **DDR page needs a content update.** The `/ddr/` page copy still describes the older applications (drone detection, radar augmentation, maritime search and rescue). The new Home DDR block describes radar cueing. The page copy was not changed.
- **Numerals in mockup copy.** The Home founder text from the mockup says "seven industries over fifteen years". The About page has the same words. Both were kept as written. Change them to "7 industries over 15 years" if the numerals rule should apply.
- **About page repeats the name.** The About page shows "Samuel C. Ryan." as the page heading and "Samuel C. Ryan" again above the role. Both come from the earlier layout. Copy was not changed.
- **Unused front matter.** `content/ddr.md` still has `figCaption` ("Polarized SWIR Return · 1550 nm"). It was the caption for the removed header image. No layout reads it.
- **Folio labels.** "Folio 2 · DEF Arbitration" and "Folio 3 · DDR" now show as a small label above each page title. They were the header image captions. Decide whether to keep them.
- **README is further out of date.** It lists `novel_systems_mark.png` as the header logo. The header now uses `logo_teal.png`.

## 7. Unused static files (not deleted)

No template, content, data or CSS file references these:

- `static/images/hero_bird.jpg` (old Home hero)
- `static/images/ddr_laser.jpg` (old DDR card and page header)
- `static/images/candor_courtroom.jpg` (old DEF card and page header)
- `static/images/novel_systems_mark.png` (old header logo)
- `static/images/novel_systems_logo.png` (old logo master)
- `static/images/laser_background.jpg`
- `static/images/novel_systems_banner.png`
- `static/images/novel_systems_banner2.png`
- `static/img/banner.png`
- `static/images/portfolio/` (2 files)
- `static/images/technology/` (7 files)
