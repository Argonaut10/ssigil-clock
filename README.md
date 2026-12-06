# The SSIGIL Clock

Landing page for the SSIGIL Clock, the consensus risk instrument set at **23:35** by
the 2026 cohort of the Summer School on Internet Governance and International Law
(SSIGIL) in Łódź, July 2026.

The page explains what the Clock measures, the accountability gap it was built to
make visible, and how to propose a different time with supporting evidence. It is
the destination for the QR code printed on materials distributed at the 21st
Internet Governance Forum, Nairobi, December 2026.

Published report: *Twenty-Five Minutes to Midnight: The Accountability Gap*.

## Structure

A single static page. No build step, no dependencies, no server-side code.

```
index.html    the whole page
README.md     this file
```

Served by GitHub Pages from the `main` branch, root folder.

## Changing the submission form

The "Propose a time, with evidence" button is a plain link near the bottom of
`index.html`, marked with a comment. Replace its `href` with the current form URL.

**The page address never changes**, which is the point of the arrangement: the QR
code is printed and cannot be recalled, so the form behind the page can be
rebuilt, moved or replaced at any time without invalidating anything already in
circulation.

## What does not belong in this repository

- **Form responses.** Submissions come from identifiable people, some of whom will
  have asked to remain anonymous. Git history is effectively permanent; a file
  deleted in a later commit is still in the history. Keep responses out.
- **The contributor list.** Not every member of the cohort consented to being named
  publicly.

## Resetting the Clock

The cohort proposes that the Clock be reset at each Internet Governance Forum by
the multistakeholder community, so that a sequence of readings shows a trajectory
rather than a snapshot. When the reading changes, update the three places in
`index.html` where the time appears: the `.reading` value, the `.caption` line, and
the hand coordinates in the inline SVG.
