---
id: task-25
uid: 09c5e123-5927-4344-b855-1959976c1c66
type: task
title: "Change Pi mdHeading to warning (ochre) for Option B (.pi:task-948)"
tags: ["ask"]
accord:
  status: "claimed"
  claimedAt: "2026-12-04T01:36:47Z"
  updatedAt: "2026-12-04T01:39:01Z"
createdAt: "2026-12-04T01:36:31Z"
updatedAt: "2026-12-04T01:39:01Z"
assignee: "pi:ochre-pi-headings"
archivedAt: "2026-12-04T01:39:01Z"
resolution:
  outcome: "completed"
  note: "Corrected mdHeading to the existing ochre variable and amended the unintegrated commit to 36bb7b8; the real Pi CLI accepted the theme offline without a model prompt.; merged bfb2a8c5adbd0b93289ddc044851b1b26cca6f98..36bb7b80a54999cccb462d5fbf256375d5519131; revert: git -C \"/home/algorant/Projects/verdigris\" revert --no-edit bfb2a8c5adbd0b93289ddc044851b1b26cca6f98..36bb7b80a54999cccb462d5fbf256375d5519131"
---

## Description

Algorant picked Option B (Aqua bold, ochre headings) on .pi:task-948 ("Explore more colorful Verdigris text output mockups for Pi").

Your part in ~/Projects/verdigris:
- Change "mdHeading" in apps/pi/verdigris.json from "white" to "warning" (ochre #e6bf86) in one revertible commit.
- Note from .pi Ceph: verdigris main is currently 2 commits ahead of origin with prior work; preserve that work and do not push.
- Verify the theme change cleanly and report back to Herdra when landed so .pi Ceph can show Algorant the combined live result for his final look.
