# Ceph docs rebuild

*A proposal to the Ceph documentation team. Emmanuel Ameh, September 2026. Draft for review. Dates revised on 3 December 2026.*

Rendered version: https://eameh-lf.github.io/ceph-docs-rebuild/
Companion: the page-by-page [door map](door-map/).

## In short

Since April I have been on cleanup: 65 defects found, 32 fixed or in review, the rest still in hand. Necessary work, but it fixes pages one at a time and never gets ahead of the problem. The structure itself has to change: stop treating the docs as pages to fix, and rebuild them around what the reader is trying to do. Three moves.

## 1. A new architecture: seven doors, one shape

The top level becomes seven doors, ordered by what the reader is doing. Inside every storage service the same five parts appear in the same order, so once you have learned one section you can find your way around the rest. Nothing is deleted: all 618 pages already have a home, listed page by page in the [companion map](door-map/), and pages only move once the new navigation works.

Parts of the tree already do this. CephFS groups its pages this way but hides the headings, and RADOS is already split by task. This finishes the job and makes it visible everywhere.

Today, 26 sidebar entries on `main`, by component: start, install, cephadm, rados, cephfs, rbd, radosgw, csi, mgr, mgr/dashboard, monitoring, api, architecture, Developer Guide, dev/internals, governance, Technical Charter, foundation, ceph-volume, crimson, releases/general, releases, security, hardware-monitoring, Glossary, Tracing.

Proposed, seven doors, by what the reader is doing:

| Door | Pages today | What it holds |
|---|---:|---|
| 1. Start here | 13 | What Ceph is, choosing a deployment and a release, quick starts |
| 2. Deploy | 21 | cephadm first, Rook and Kubernetes, requirements, and upgrades in one place instead of five |
| 3. Operate | 72 | Running a cluster: pools, CRUSH, monitoring, dashboard, security, maintenance |
| 4. Storage services | 191 | Block, File, Object and Kubernetes, each in the same shape |
| 5. Troubleshoot | 11 | One hub organised by symptom, over the seven pages that exist today plus the ones that are missing |
| 6. Reference | 141 | Options, commands, man pages, APIs, release notes. 37 percent is generated from the code today; the rest follows |
| 7. Develop and contribute | 169 | Developer guide, internals, governance |

The shape inside every service: **Learn, Set up, Operate, Troubleshoot, Reference.**

Page counts are today's pages mapped to each door. About 90 need rewriting; the other 528 need a new home and some metadata. Kubernetes and Django are organised this way, and Canonical and Cloudflare have adopted the same model.

## 2. Modular pages: three types, one template

Every page becomes one of three types and follows one template. Door and section pages follow the same template's fourth shape, the assembly: an intro, the pages grouped by what the reader is doing, then next steps. A procedure covers one task and ends with how to check it worked. Repeated procedures are written once and pulled in wherever they are needed, so they cannot drift apart. Creating a pool for RBD images is written out six times in the Block section today, and only one of those copies tells you how to verify it.

- **Concept.** Explains one idea the reader needs before acting. No commands, no steps.
- **Procedure.** One task, numbered steps, one command per step, expected output, verification.
- **Reference.** Facts to look up, not remember: options, commands, limits. Generated from source where possible.

A procedure page, using "Create an erasure-coded pool" as the example:

| Part | Content |
|---|---|
| Metadata | type: procedure. description: what the page does, in one sentence |
| Prerequisites | Cluster health, permissions, an EC profile chosen |
| Procedure | Numbered. One command each, with the output you should see |
| Verification | The command that proves it worked |
| Troubleshooting | The two or three most common failures and what they mean |
| Next steps, Additional resources | What to do next; the concept behind it and the reference for every option |
| House rules | Cross-link related pages generously. Example values fail safely if pasted (osd.1701, not osd.0) |

Command reference stays in the man pages, so it still works offline. Prose pages pull the entry from there when the docs are built, rather than repeating it. The first trial is already up as [PR 71609](https://github.com/ceph/ceph/pull/71609).

The headings are the ones Red Hat Ceph Storage guides already use, so contributors who know those guides need nothing new. Every page is also cut to what the reader needs to act, following the four minimalism principles (action oriented, anchored in the task, error recovery, reading to do or to look up). Worked examples in reStructuredText are in the [templates](templates/) folder.

## 3. Machine-readable, as a byproduct

This is not a workstream and needs no budget. It falls out of moves 1 and 2: one build change, plus the two metadata fields the template already adds, a one-line description and the page type. More people now ask an AI assistant about Ceph, and those assistants read docs.ceph.com. Today they get HTML with no index, and most pages carry no one-line summary of what they cover. Review of the first door led me to drop the release, review-date and owner fields: fields kept by hand go stale, and wrong data is worse than none. The release branches already say which version a page belongs to, and CODEOWNERS records who owns a page. The source stays reStructuredText; these outputs are generated by the build, exactly as the HTML is.

| What AI assistants need | Today | After the rebuild |
|---|---|---|
| An index of the docs | Missing: the standard index file, `llms.txt`, is not there | Generated by the build and served at the site root |
| A plain-text copy of each page | Hidden: one exists, but nothing links to it | A Markdown copy of every page, linked and listed in the index |
| What a page is for | Partial: only the first door's pages carry a one-line description and a page type | A one-line description and a page type on every page |
| Options and commands as data | Unpublished: the build already reads them, but only to make HTML | Published as data beside the pages |

Two smaller things follow: stable anchors, so a page or a single procedure can be cited, and as a stretch a service that lets an assistant query the docs directly. `llms.txt` is already served by Anthropic, Cloudflare, GitHub, AWS and 87 of the top 1,000 sites.

## 4. Rollout: what you will see, and when

**Dates revised on 3 December 2026.** The work fell well behind the dates I proposed in September. The new dates are three or four months later for steps 1, 2 and 4, and about 22 months later for the long rewrites in step 3. The main reason is mine. From mid-October I set out to check and correct every page in Operate and Block before reshaping any of them. That was a second pass this plan did not have. I also rewrote pages that needed only a new home and some metadata. From now on I keep to the split set out above, and work in one pass. I take the pages the door map marks for rewriting, about 90 still to do, a group at a time, and check, correct and reshape each group in one PR. Every other page gains its door, its page type and a one-line description, in batches. On 15 February 2027 I measure what the Block description batch and the first Block group took, and reset the later dates once, in either direction. The [progress page](status/) has the detail.

Each step ends with something visible on docs.ceph.com. Dates are proposals, to confirm with the team.

### Step 1, Sep 2026 to Feb 2027: the new front door

Change the front of the site. Move nothing. Done by 28 February 2027.

- Done: the landing page with seven ways in, and all 13 Start Here pages plus six new ones. Two of the seven door pages exist, Start Here and Deploy, and 14 of Deploy's 21 pages are in the new shape. The first door's review settled the page header: a one-line description and a page type.
- December: my two Deploy drafts, on deploying a new cluster and converting a cluster, checked and put up for review. Converting a cluster is not on the marked list, but I wrote it in full before this change, so it stays a full rewrite.
- January: door pages for Operate, Storage services, Reference and Develop. Each lists the pages behind it where they already sit, grouped by what the reader is doing. Storage services points at the four service pages, and Reference and Develop link their existing hubs rather than every page.
- Early February: the Troubleshoot door page, which is also the troubleshooting hub. It takes a reader from a symptom to the page that deals with it.
- A walk-through of the door map, the marked pages and these dates with the docs team, in December or early January.
- Changed: each service's pages are grouped by what the reader is doing, then Learn and Look Up, as on the Block page, instead of under five fixed headings. The build change for the index and the plain-text copies moves to step 4, and the sidebar keeps its 25 entries until then. The hardware survey is dropped, and the hardware split stays as merged.

**You will see:** by 28 February 2027, each of the seven ways in on docs.ceph.com opens a door page, and Troubleshoot opens one page that takes you from a symptom to the page that deals with it. The pages on deploying a new cluster and converting a cluster are in the new shape. Every existing link still works.

**Risk:** December is short, and the two Deploy pages have been in draft since October. If either is not ready by mid-January, it moves to step 3 with Deploy's last pages. Since 30 November the docs build fails on any warning, so each door page must build cleanly while the sidebar stays as it is. The hub maps symptoms across five sections and is the largest piece. Margin: about four weeks.

### Step 2, Nov 2026 to Mar 2027: first service rebuilt, Block

Rebuild one section completely, as the model for the rest. Done by 31 March 2027.

- Done: all 43 Block pages in the door map checked against the source and corrected, in 10 PRs merged between 23 November and 3 December. Three of the four worked examples are on main: the Block page, exclusive locks and the librbd settings. The 12 iSCSI pages carry a shared deprecation warning.
- December: the fourth worked example, the kernel module page. I wrote it in full before this change, so it stays a full rewrite.
- December: the other 29 Block pages gain their page type and a one-line description in one batch, with their text unchanged. Among them are the 12 iSCSI pages, the eight NVMe-oF pages (two of them added since September) and the four integration pages.
- December to March: the 12 Block pages marked for rewriting, in three groups. Basic commands and snapshots, with the two hub pages folded into the Block page. Mirroring, live migration and encryption. The two cache pages, Windows, and the Kubernetes and Nomad pages, which are listed under Kubernetes. Eight of them are written and checked, and go up in December.
- Pool creation (six copies today) and the client user steps (eight) are each written once, in the first group, and included in the pages that are rewritten. The copies on the integration and iSCSI pages stay as they are for now.
- A Block troubleshooting page, built from the 22 failures recorded on 23 November with their exact error text. The checklist for a page in the new shape, published in the contributor guide.
- Changed: the marked pages are rewritten and the rest are described, as this proposal planned. That replaces what I wrote on the progress page on 26 November, that the other 39 Block pages would follow in the same shape. The iSCSI pages keep their warning and are described, not retired. One retirement page replaces them when the gateway leaves the code. No page moves, and a page that splits keeps its old address as a short page listing its parts, so no redirects are needed.

**You will see:** by 31 March 2027, every Block page is listed on the Block page with a line on what it is for, and carries that line as its description. The long ones are split, one task per page, each ending with how to check it worked. Block has a troubleshooting page for the first time, and the contributor guide carries a checklist anyone can follow to write a page the same way.

**Risk:** the corrections took most of the first window, and the groups are the first test of one pass on a service section. On 8 December I dropped my limit of four open PRs on main, because pages that were written and checked were waiting for a free place. The kernel module page and the eight Block pages already written are checked and go up in December, and each description batch goes up as soon as it is checked. More of my PRs are then open at once, so reviewers have more to read and I rebase more often. Live migration goes in once another author's approved change to that page has landed. Before I split the Windows pages, I will let their maintainers know. The 22 failures need checking against the code. Old links to a section of a page that splits land at the top of its short page, as on the hardware page. Margin: about two and a half weeks.

### Step 3, Apr 2027 to Jan 2029: the rest of the services and Operate

Repeat for the other user-facing sections. Pages described, and File and Object scanned, by 31 May 2027. The marked pages rewritten from October 2027, done by 31 January 2029.

- Done: Operate was mapped page by page on 14 October. Of the 72 Operate pages in the door map, 54 are checked against the source, with at least 490 errors found, at least 104 of them harmful. Of its 31 correction PRs, 28 have merged, two were closed and the last is in review. No Operate page is in the new shape yet. File, Object and Troubleshoot have had spot fixes only, and Kubernetes none.
- April and May 2027: File and Object, which were never checked, each get one short scan for harmful errors only, meaning a command or step that fails or does damage. The fixes go up as one small PR per section.
- April and May 2027: every other user-facing page not marked for rewriting gains its page type and a one-line description, in batches of about 30, with its text unchanged. That is 179 pages on main today, in Operate, File, Object, Kubernetes, Troubleshoot and Deploy. Deploy and Operate start early, in December 2026, and the other four sections follow in April and May 2027. File and Object then open on contents pages grouped by what the reader is doing, like the Block page. Upgrades get one entry on the Deploy page that lists the five places they live today.
- From October 2027, once step 4 is done: the marked pages, checked, corrected and reshaped in one pass, a group at a time. Troubleshoot comes first, as its long pages were never checked: Monitors, OSDs, placement groups and the health checks page, which keeps its anchors because the alert rules link to them. Then Operate's 18 marked pages, data placement first, with the OSD service page becoming the OSD management guide and cache tiering retired. Then File's 20, then Object's remaining 19, and Crimson, which I will plan with its maintainers.
- Changed: Troubleshoot and Operate come before CephFS. The separate check of the last 18 Operate pages is dropped: five of them are marked and are checked when rewritten, and the rest are described. On 8 December I brought the Deploy and Operate descriptions forward. They start in December 2026, not in April and May 2027. Merging the upgrade steps is deferred. If the docs team would like it sooner, the upgrade page can join the marked list. Reference generated from the code, which RGW was to lead on, is also deferred.

**You will see:** by 31 May 2027, every page in Deploy, Operate, Block, File, Object, Kubernetes and Troubleshoot is listed on its door or service page with a line on what it is for. All but the pages waiting to be rewritten also carry that line as their description. File and Object each open on a page grouped by what the reader is doing, and the harmful errors the scans find are fixed. Then the long pages become one task per page, door by door, and each procedure ends with how to check it worked. The troubleshooting pages are done by 31 December 2027 and Operate by 30 June 2028, with an OSD management guide. File follows by 31 October 2028 and Object by 31 January 2029.

**Risk:** the rewriting dates rest on thin evidence: one month of rewriting short front-door pages, while the pages left are more than three times as long and mostly never checked. The description batches and the scans have never been timed. At half the pace I assume for the batches, the first part ends about three and a half weeks late, around 24 June 2027. File and Object get a scan for harmful errors only, not a full check. If a scan finds more than one small PR can carry, the fixes that can lose data or break a cluster go first and the rest follow in a second PR. The longest pages, such as health checks, SMB, FS volumes and the dashboard, take three to four weeks each and could take longer. Other people have many open PRs on these sections, so groups are planned around them and rebased often. CephFS and RGW need subject-matter reviewers, and none is named yet. Margin: about two weeks for the first part, and two to five weeks for each rewrite date.

### Step 4, Jun to Oct 2027: finish and lock it in

Finish, retire the old navigation, add checks so it stays this way. Done by 31 October 2027. This step no longer waits for the rewrites in step 3.

- Done: nothing of mine yet, apart from one Develop page rewritten with Start Here. Related work by another contributor merged on 30 November: the docs build now fails on any warning, and a link check runs.
- Reference and Develop: their 309 pages not marked for rewriting gain a page type and a one-line description, in batches of about 30, with their text unchanged. The man page batches are also checked in the manual page build.
- Their 12 marked pages are rewritten. The three overlapping guides to writing the docs become one, the librados tutorial and the control commands page are reshaped, and the hub and stub pages become short lists. The operator pages that sit in the developer docs are listed on their user doors without moving.
- Old navigation retired on main: the sidebar switches from 25 component entries to the seven doors. Release branches keep theirs until end of life.
- Pages added since their door's batch gain a page type and a description in one last batch.
- A build check that stops a new page without a page type or description. The build change for an index of every page and a plain-text copy of each, moved from step 1.
- Changed: this step no longer waits for step 3, as the sidebar, the check and the index need pages described, not rewritten. The check covers page type and description, not page shape, as most pages keep their text. Options and commands published as data leave the dated plan. Nothing else depends on them, and they can follow once every page has a description.

**You will see:** by 31 October 2027, docs.ceph.com shows seven doors in its sidebar instead of 25 entries. Every page carries a page type and a one-line description, apart from about 60 that wait to be rewritten in step 3. The site serves an index of every page and a plain-text copy of each, and the build stops a new page that has no type or description.

**Risk:** describing pages has never been timed. At half the pace I assume, this step ends in early February 2028. The index and plain-text copies need a new build extension and the docs team's agreement, so I will propose the extension with a preview build first. The sidebar switch touches every index page and can clash with open PRs, so it needs a quiet week and a merge test against the open queue. The build check will stop any PR that adds a page without a type or description, so the public checklist and a clear message come first. Margin: about three and a half weeks.

In the background throughout: errors found in a group are fixed in that group's PR, and a harmful error found on any other page gets its own small PR.

## 5. What I need from the team

1. **Approve the direction.** The seven doors and the three page types. The [companion map](door-map/) places all 618 pages and lists the twenty or so calls that need the team's view.
2. **Pick the first service.** Block is my proposal, CephFS next. cephadm instead, if deployment matters more to you.
3. **One subject-matter reviewer per section.** For the roughly 90 pages that get rewritten. The docs team reviews the rest, batched per section so nobody gets a trickle.
4. **A comment period on the template.** Then it is frozen until the first section ships.
5. **Keep the developer path easy.** Developers write most new content and keep writing where they do today. The docs team handles placement. The template is a checklist, not a gate, until the first sections prove it.

*The cleanup showed me how the docs break. The rebuild is how they stop breaking.*

Figures verified 14 September 2026 against tracker.ceph.com, ceph/ceph `main` at commit `481c3130957`, ceph/ceph.io, and the live docs.ceph.com site.

Sources: [Red Hat modular documentation reference guide](https://redhat-documentation.github.io/modular-docs/); [Red Hat Ceph Storage 8 installation guide](https://docs.redhat.com/en/documentation/red_hat_ceph_storage/8/html-single/installation_guide/index); [Canonical on Diataxis](https://canonical.com/blog/diataxis-a-new-foundation-for-canonical-documentation); [Kubernetes documentation](https://kubernetes.io/docs/home/); [llms.txt adoption, June 2026](https://www.rankability.com/data/llms-txt-adoption/); [Cloudflare, Markdown for agents](https://blog.cloudflare.com/markdown-for-agents/).
