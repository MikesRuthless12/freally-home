# Legal review — the Freally home page

Kept under the owner's rule *Always legal, always disclosed* (2026-11-30). Claude is not a lawyer: this records
what was checked, against which licence or rule, and what was done. The full register (every part's verdict and
the repository's whole history) is TASK-LEGAL1, still to write; this file starts with the licence.

## The licence: AGPL-3.0-only, with a commercial licence on request (2026-12-04)

- **What changed.** From 2026-12-04 the project's own code is under the GNU Affero General Public License,
  version 3 only (`LICENSE`, the text as gnu.org serves it). Every version published before then stays GPL-3.0-only, as it was published (the section below). The author also offers a closed-source
  commercial licence on request (freallyproducts@gmail.com), for anyone who wants to keep their changes
  closed; the site itself stays free for everyone. The owner's words: *"i want to ensure that anyone can
  modify it, but if they do they have to share their code"*; *"if they want my version then they have to
  contact me and buy a license from me"*; *"i am never planning on selling it"*; and for every repository,
  public and private: *"i want all my repos, public and private to adopt this dual-licensing"*.
- **Who can relicense.** Only the copyright holder. Every commit in this repository's history is the owner's
  (under his two author names) or written by Claude at his direction; no outside contribution has been merged.
  Checked 2026-12-04: all 42 commits on every branch are authored by Mike Weaver; the only co-author is Claude.
- **Outside contributions.** None accepted without a contributor licence agreement, since the commercial
  licence needs the author to hold the copyright of all of the code (`CONTRIBUTING.md`, said in the README).
  There is no CLA yet, so pull requests are closed unmerged and the change is asked for as an issue.
- **AI-written code (an open question, disclosed).** Much of the code was written by Claude (an AI) at the
  owner's direction. The US Copyright Office's report of 29 January 2025 (*Copyright and Artificial
  Intelligence, Part 2: Copyrightability*) says copyright needs human authorship: purely AI-generated
  material is not protected, prompts alone generally don't make one its author, and a human's creative
  selection, arrangement and changes can be (upheld in *Thaler v. Perlmutter*, D.C. Cir., March 2025). How
  far the owner's own authorship reaches in this repository is unsettled. It bears on how far the AGPL (or
  a commercial licence) can be enforced, not on anyone's right to use the code. So a commercial licence is
  offered *as is*, says the code was written with AI assistance under his direction, and promises no more
  than he holds; his direction and decisions are recorded in the roadmaps, handoffs and commits.
- **Third-party parts** keep their own licences (the fonts in `kit/fonts/` (SIL Open Font License 1.1, their licence files beside them) and `.claude/skills/frontend-design/` (Anthropic's, Apache-2.0)); a commercial licence covers the author's own code
  only, and never the Freally names or icons (`TRADEMARKS.md`, AGPL-3.0 § 7(e)). Every dependency's licence
  is one the AGPL-3.0 can include (GPL-3.0 code may be combined with it under § 13 of both).
- **Where it is said:** `LICENSE`, the manifests (`AGPL-3.0-only`), the README's top line and its *Licence*
  section, `CONTRIBUTING.md`, `TRADEMARKS.md`, and the changelog.

## The licence before 2026-12-04

GPL-3.0-only until 2026-12-04 (`LICENSE`, `README.md`). Free, forever.

## The owner's personal addresses out of the history (2026-12-05)

- Rewritten on 2026-12-05 at the owner's word (*"let's go ahead and do the scrub for all my apps that are public ONLY right now for my personal email addresses"*; his rule of that morning: only freallyproducts@gmail.com appears in any repository). The one branch (`main`, 25 commits): the author and committer address that was his GitHub account's personal one (48 entries) is now freallyproducts@gmail.com. The site's published copy, freallyproducts.com's own repository (`mikesruthless12.github.io`, 61 commits, 122 entries), was rewritten the same way the same day. The files of every commit are unchanged; every commit id changed. The old history is kept as a verified bundle on the owner's PC (`_rewrite-backups\2026-12-05\address-scrub\`), never published, with a map from old ids to new. Every local copy on his PC was rewritten the same way and checked to carry no address, so nothing pushed later can bring one back. GitHub may keep the old commits reachable by their exact id for a while; nothing links to them, and there are no forks.

## Six products on the page, the rest taken off (2026-12-05)

- **The owner's word:** *"the freallyproducts.com page needs updated with the apps that are supposed to be on there
  and not all 10, … "Freally OS", "Freally Teleprompt", "Freally Sourcerer", "Freally File Manager", "Freally
  Capture" and "Freally Wavelyne" and that is it"* (and of Flipcopy, the same morning: *"just delete the site from
  freallyproducts.com"*). The cards for MIDI Master, Flipcopy, Unloop, Handscore and Takelight are out of this page,
  their strings out of the 18 languages, and their sites are no longer published (Freally Bugs' `publish.py`,
  `RETIRED`). The site's history keeps them; nothing else was removed.
- **Freally OS's card, new:** its icon `freally-os-icon.png` is the OS site's own 96-pixel icon (`favicon-96.png`
  of `freally-os-site`), the owner's own Freally OS icon, cleared there; its line is the OS site's own sentence, in
  the OS site's own 18 translations. **Cleared.**
- **The words that counted the apps** ("ten apps", "six for making music") now say what is there: Freally Wavelyne,
  four apps for the work around it, and Freally OS. Checked against the page itself.

## freallyproducts.com's repository: the former roster's names out of its history (2026-12-05)

- **What was found** (the re-audit of 2026-12-05): the site's repository (`mikesruthless12.github.io`, the
  publisher's output) held, in old versions only, the names of MIDI Master's former roster of real artists and
  producers: 133 files, all in the old pages of three retired sites (MIDI Master's 199 file versions, Takelight's
  94, Unloop's 69). None was on the live site.
- **What was done, at the owner's word** (*"do the github support request and the site history rewrite now"*):
  the three folders (`freally-midi-master/`, `freally-takelight/`, `freally-unloop/`) were taken out of every commit
  with git-filter-repo, after a verified bundle of the whole repository (`_rewrite-backups/2026-12-05/roster-scrub/`,
  kept on his PC, never published, with the map from old commit ids to new). The live site's files are byte for
  byte the same (the same tree, `f1b57f8`); 62 commits became 46 (the 16 that only touched those folders fell
  away); `main` went from `8ed8ca1` to `e0be7a3`, pushed with a lease; the publisher's own clone moved with it.
- **GitHub Support asked to purge the old commits** (and Capture's and Teleprompt's closed pull requests' old
  references): sent from his account on 2026-12-05, at his word, the text he read and approved.

## Local copies removed, 2026-12-06 (at the owner's word)

**What:** `_rewrite-backups/2026-12-01/Freally Home.before-gmail-rewrite.bundle`, `freally-home-all-refs-before-wavelyne-scrub.bundle`, and the website repository's `mikesruthless12.github.io-all-refs-before-wavelyne-scrub.bundle` (328 MB), the pre-scrub histories, not on GitHub. Moved to the Recycle Bin (his to empty), listed to him first and approved item by item. **Why:** a sample maker's terms (read 2026-11-30) allow its sounds inside music only, never in software, a repository or a build; Freally uses only what it makes itself, or makes with AI at his direction, and what is free and clear. The old histories and builds could hold the intro audio once made from such samples, so no copy of them is kept on his machine; what is on his GitHub, or in a repository going public, stays. **His words:** *"keep locally only what is on his GitHub"* (relayed by Sourcerer's session), then in Wavelyne's chat: *"unless you know that you made them as far as samples … if you are unsure, then ask"*; *"i want all repos to do that"*; *"if it can be done by you and me, including samples, it WILL be done by you and me"*; *"if it hasn't been cleared through me as well as you, then we are not going to use it, so ensure that you ask before deleting anything"*. Nothing in this repository's GitHub history was touched; the record of what was removed is this entry.
