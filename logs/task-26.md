---
id: task-26
uid: 5af3788f-2915-44c9-b182-142221287d74
type: task
title: "Restore Pi mdHeading to accent (fern) for Option A (.pi:task-948)"
tags: ["ask"]
accord:
  status: "claimed"
  claimedAt: "2026-12-04T03:20:00Z"
  updatedAt: "2026-12-04T03:33:35Z"
createdAt: "2026-12-04T03:19:39Z"
updatedAt: "2026-12-04T03:33:35Z"
assignee: "pi:restore-fern-headings"
archivedAt: "2026-12-04T03:33:35Z"
resolution:
  outcome: "completed"
  note: "Worker closed without a typed handoff, leaving a clean checkout with ad2c7f5, an exact one-line revert of cream commit 59eb1dd. I independently inspected the diff, ran git diff --check, checked that mdHeading uses accent (#8ec07c), and verified the committed theme loads in a real isolated offline interactive Pi startup with no theme error. Approved Option A; no push or manual reload.; merged 59eb1ddf0f4403db864fdb8149824cd6021693d6..ad2c7f5df2af72db5aeb9cd746a7890168cb72d9; revert: git -C \"/home/algorant/Projects/verdigris\" revert --no-edit 59eb1ddf0f4403db864fdb8149824cd6021693d6..ad2c7f5df2af72db5aeb9cd746a7890168cb72d9"
---

## Description

Algorant picked Option A on .pi:task-948 (underline is reverted in pi-ui and pushed). Set mdHeading to "accent" (fern #8ec07c) in apps/pi/verdigris.json (reverting 59eb1dd restores it) and report back to Herdra when it lands so .pi Ceph can capture the live look for Algorant's final Look.
