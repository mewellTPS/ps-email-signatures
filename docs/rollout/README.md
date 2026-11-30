# Soft-launch rollout (2026-10-29)

Fifteen hardcoded CodeTwo cloud rules, one per sender address, went live on 2026-10-29. Every field is
hardcoded until Ntiva fixes Entra job titles; then people move back to the brand `default.html`
(see `docs/entra-fixes.md`). Faith's ACE rule (`09-ace-faith-collier.html`) is built but not created yet.

## Files

| Path | What |
|---|---|
| `paste/NN-*.html` | Generated paste source per rule (with comments). Built by `docs/review/build-rollout.py`. |
| `paste-clean/NN-*.html` | The same with comments stripped: **exactly what is in CodeTwo** (verified by clipboard round-trip). |
| `codetwo-before/*.html` | The template each edited rule had before 2026-10-29. Paste one back to roll a rule back. |
| `stage-assets.py` | Copies the images the paste files need into ps-assets; never overwrites. Dry run by default. |
| `verify-live.py` | Checks every ps-assets file against assets.purple-standard.app by SHA-256. |
| `../../shared-mailbox/*.html` | Backup copy/paste files for the PS shared mailboxes. CodeTwo signs these addresses; paste only if a rule is turned off. |

## What was verified

- ps-assets deployed by Michael (dashboard upload); `verify-live.py` 62/62 match. Before the deploy the same check found the 26 new files missing (positive control).
- Each rule's template was copied back out of the CodeTwo source editor and diffed against `paste-clean/`: identical for all 15. Every image URL in each file returned 200.
- CodeTwo Test Rules, sender chosen with **Select** (the From box is read-only and silently defaults to the signed-in user): each of the 15 addresses applied its own rule and no other.

## Changes since launch

- **2026-10-30:** three rules re-pasted, each verified by copying the saved source back out and diffing it against `paste-clean/` (identical), then by Test Rules (each sender applied its own rule).
  - **PS - Brady Bodden:** a blank line, then "Thanks," in Outlook's body font, above the block.
  - **ACE - Nan Mallory** and **PS - Nan Mallory (shared mailbox):** a blank line above the block, with her name kept. Nan keeps her own Outlook signature with only her closing ("Thanks, Nan"). Fonts aren't sent with mail, so her Lucida Handwriting only shows where it is installed; a CodeTwo closing would not look like hers on Mac or iPhone.
  - Michael's hand-added "Thanks," edits on Brady's and Nan's PS rules were replaced. The live sources from before this change are in `codetwo-before/ps-brady-2026-10-30.html` and `codetwo-before/ps-nan-shared-2026-10-30.html`. Nan's ACE rule matched `paste-clean/` before, so its old version is in git history.

- **2026-11-03:** **ACE - Ryan Clarke** and **PS - Ryan Clarke (shared mailbox)** re-pasted. Each has a blank line above the block, and the phone line is removed at Ryan's request (the email line takes its 8px top margin). `build-rollout.py` gains `NO_PHONE`. Before the paste, both live sources matched `paste-clean/` at HEAD, so the old versions are in git history. Each saved rule was reopened, and its source was copied back out and diffed against `paste-clean/`: identical. Senders were not changed, so Test Rules was not re-run.

- **2026-11-05:** **ACE - Patty Clarke** created (rule 17, sender pclarke@acesepticandwaste.com). Default ACE template with no job title or phone line (`build-rollout.py` gains `NO_TITLE`), plus a blank line and "Thanks," above the block. The saved source was copied back out and matched the paste file (whitespace aside); it is `paste-clean/17-ace-patty-clarke.html`. Test Rules with sender pclarke@acesepticandwaste.com: her rule applied, the other 15 were skipped. Entra also lists a second Patty Clarke mailbox, pclarkeold@septicandwaste.com, which this rule does not cover.
- **2026-11-09:** Two labeled addresses replace the single Carson Dr line on the 12 non-ACE rules: **Operations:** 21516 Carson Dr, Land O' Lakes, FL 34639 and **Mailing:** 8011 Land O' Lakes Blvd, Land O' Lakes, FL 34638 (labels bold, in each brand's label color). The five operator rules break each address after the street; PS rules keep one line each. Boyette also labels its Reddick location **Field:**. ACE rules are unchanged (8005). Three new rules, cloned from Patty (ACE) and Faith (PS), with title Administrative Support, email only, blank line and "Thanks,": **ACE - Laya Nawabit**, **PS - Laya Nawabit**, **PS - Alyssa Baker** (senders by email address). Before each paste the live source was copied out to `codetwo-before/*-2026-11-09.html` and diffed against `paste-clean/` at HEAD: 10 matched; **PS - Michael Ewell** and **PS - Josh Irvine** carried hand-added blank lines above the block, which were kept (`LIVE_PREFIX` in `build-rollout.py`). After publishing, every one of the 15 rules was reopened and its saved source copied back out: identical to `paste-clean/`. Test Rules with each new sender applied only its own rule.
- **2026-11-10:** **ACE - Laya Nawabit** and **PS - Laya Nawabit** re-pasted. Title is now Business Operations & Development Coordinator (two lines in the ACE layout). The closer "Thanks," becomes "Service Simplified," with the same blank line above. Phone (813) 508-8694 is added (`laya` leaves `NO_PHONE`). Before the paste, both live sources were copied out to `codetwo-before/*-laya-2026-11-10.html` and matched `paste-clean/` at HEAD. Each source was copied back out before saving and again after reopening the published rule: identical to `paste-clean/`. Senders were not changed, so Test Rules was not re-run.
- **2026-11-19:** Patty Clarke moved to Purple Standard. The **ACE - Patty Clarke** rule was converted in place to **PS - Patty Clarke**: renamed, sender changed from pclarke@acesepticandwaste.com to pclarke@purple-standard.com, and the PS template pasted. Her tweaks carry over: no job title, no phone, a blank line and "Thanks," above the block. Rule 17's paste files are now `17-ps-patty-clarke.html`. Before the paste, the live source was copied out to `codetwo-before/ace-patty-2026-11-19.html` and matched `paste-clean/` at HEAD. The editor source was copied back out before saving, and again after reopening the published rule: identical to `paste-clean/`. Entra's user picker lists her mailbox as pclarke@purple-standard.com (plus pclarkeold@septicandwaste.com); the ACE address no longer appears.
- **2026-11-30:** **ACE - Wilfredo Morales** created (rule 21, sender wmorales@acesepticandwaste.com), cloned from ACE - Kelly Lanzone. Title Client Coordination Team; phone is ACE's main office line (813) 971-8770, labelled O: like Kelly's. A blank line above the block, no closer. The editor source was copied back out before saving and again after reopening the published rule: identical to `paste-clean/21-ace-wilfredo-morales.html`. Test Rules with sender wmorales@acesepticandwaste.com: his rule applied, every earlier rule was skipped. Entra lists him as Wilfredo Morales.

## Rule map

| Rule | Sender | Was |
|---|---|---|
| BPW - Danny Boyette | dboyette@BoyettePumpWell.com | Boyette |
| WTR - Sean Myatt | smyatt@wtrdr.com | WTR DR |
| PC - Kenny Morrow | kmorrow@purple-current.com | Purple Current |
| BRS - Victor Rodriguez | vrodriguez@brisaclimate.com | Brisa Climate |
| TYR - John Rodrigues | Jrodrigues@tyrianroofing.com | Tyrian Roofing |
| ACE - Ryan Clarke | rclarke@acesepticandwaste.com | ACE Septic Ryan (was unpublished, no design) |
| ACE - Nan Mallory | nmallory@acesepticandwaste.com | new (split from Nan Shared Mailbox) |
| ACE - Kelly Lanzone | klanzone@acesepticandwaste.com | new (split from Kelly Shared Mailbox) |
| PS - Patty Clarke | pclarke@purple-standard.com | ACE - Patty Clarke (pclarke@acesepticandwaste.com), converted 2026-11-19 |
| PS - Brady Bodden | bbodden@purple-standard.com | Purple Standard (jirvine, mewell removed) |
| PS - Michael Ewell | mewell@purple-standard.com | new |
| PS - Josh Irvine | jirvine@purple-standard.com | new |
| PS - Nan Mallory (shared mailbox) | nmallory@purple-standard.com | Purple Standard - Nan Shared Mailbox |
| PS - Ryan Clarke (shared mailbox) | rclarke@purple-standard.com | Purple Standard - Ryan Shared Mailbox (was unpublished, no design) |
| PS - Faith Collier | fcollier@purple-standard.com | Purple Standard - Faith |
| PS - Kelly Lanzone (shared mailbox) | klanzone@purple-standard.com | Purple Standard - Kelly Shared Mailbox |
| ACE - Laya Nawabit | lnawabit@acesepticandwaste.com | new (2026-11-09) |
| PS - Laya Nawabit | lnawabit@purple-standard.com | new (2026-11-09) |
| PS - Alyssa Baker | abaker@purple-standard.com | new (2026-11-09) |
| ACE - Wilfredo Morales | wmorales@acesepticandwaste.com | new (2026-11-30) |
