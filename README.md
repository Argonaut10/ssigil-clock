# The SSIGIL Clock

Landing page for the SSIGIL Clock, the consensus risk instrument set at **23:35** by
the 2026 cohort of the Summer School on Internet Governance and International Law
(SSIGIL) at the University of Łódź, July 2026.

The page explains what the Clock measures, the accountability gap it was built to
make visible, and lets a visitor set their own reading and compose a reasoned
proposal. It is the destination for the QR code printed on materials distributed at
the 21st Internet Governance Forum, Nairobi, December 2026.

Source report: *Twenty-Five Minutes to Midnight: The Accountability Gap*. Drafted by
the SSIGIL 26 cohort. Facilitators: Jason Bonsall and Dr Joanna Kulesza.

## Structure

A single static page. No build step, no dependencies, no server-side code.

```
index.html    the whole page, including styles and script
README.md     this file
```

Served by GitHub Pages from the `main` branch, root folder.

## Before it is useful: set the contact address

Near the top of the script block in `index.html`:

```js
var CONTACT = "REPLACE-ME@example.org";
```

This address appears publicly and will be scraped. Use a dedicated or institutional
address, not a personal one.

## The privacy guarantee, and how not to break it

The page states that it collects nothing. That claim is load-bearing: the audience
is internet governance and security professionals, and several of them will read
the source before they type. It is true today because the page makes **no external
requests of any kind**.

Specifically, it must keep all of the following true:

- no webfonts (this is why it uses a system font stack rather than IBM Plex)
- no scripts, stylesheets or images from any other origin
- no analytics, tag managers or embedded media
- no cookies, `localStorage`, `sessionStorage` or IndexedDB
- no form posts to anywhere

Adding a webfont, an embedded video, a visitor counter or a hosted form would each
break it, silently, while the page still appears to work. If you change anything
here, open the network panel and confirm the request list is empty before you
commit.

Neither button transmits anything. **Copy** places the composed submission on the
visitor's clipboard. **Open in my mail app** hands the same text to their own mail
client with the fields filled in, where they can read and edit it before deciding to
send. The visitor remains the only party holding it until they act.

## What does not belong in this repository

- **Submissions.** They come from identifiable people, some of whom will have asked
  not to be quoted. Git history is effectively permanent; a file deleted in a later
  commit is still in the history.
- **The contributor list.** Not every member of the cohort consented to being named
  publicly.

## Resetting the Clock

The cohort advocates that the Clock be set annually at each subsequent Forum by the
multistakeholder community, so that a sequence of readings reveals a trajectory
rather than a snapshot. When the reading changes, update:

1. `.reading` in the hero, and the `.caption` line below it
2. the two hand coordinates in the hero SVG (`x2`/`y2` on the hour and minute lines)
3. `BASELINE` in the script, expressed as minutes to midnight — 23:35 is `25`
4. the dashed baseline hand in the second SVG, and the slider's `value` attribute
5. the two references to 23:35 in the page copy

## Claims and their sources

Everything asserted on the page is drawn from the report. The load-bearing ones:

| Claim | Source |
|---|---|
| The law exists; no venue competent to examine a specific allegation does | Key Finding, §1 |
| Midnight as a threshold past effective control, not the inevitability of war | §1 |
| The two-venue problem | §3.1 |
| Alliance commitments as the likeliest pathway; the 1914 parallel | §3.3 |
| "Not jurisdiction but competence"; mandates can be extended | §3.3, close |
| Opening proposals ranged 23:30 to 23:45 | §3.3 |
| 23:35 as initial baseline, not final verdict | §5 |
| Annual resetting, owned and updated by the multistakeholder community | §5 |

If the page is edited, keep it inside what the report supports. An earlier draft
defined midnight as "a cyber incident that triggers cascading, alliance-driven
escalation," which the report contradicts twice over: midnight is a threshold rather
than an incident, and §1 explicitly disclaims the inevitability reading.
