# NDIMBAL — fairness log (simulated data only)

This file is appended automatically by the [`fairness.yml`](./.github/workflows/fairness.yml)
GitHub Action. Each row is one run of the fairness harness
([`test/verify-draw.test.js`](./test/verify-draw.test.js)) over **200 simulated draws**, confirming
that (1) every round has **exactly three winners** (the top-3) and (2) a bigger deposit lands in the
top-3 **more often** — while no balance, pool total or ticket is ever revealed.

> Rows dated before 2026-08-10 recorded the earlier **single-winner** draw; from the top-3 upgrade on,
> the harness (and each new row) verifies **exactly three winners** per round.

> **Guard-rail:** these results come exclusively from **synthetic test accounts** on the fhEVM mock.
> The workflow never reads or publishes any real depositor's balance, ticket, or the real pool total.
> It proves the *mechanism* is fair by re-playing it on simulated data — never by touching production data.

| Timestamp (UTC) | Rounds | Outcome | Result | Run |
|---|---|---|---|---|
| _first automated run will appear here_ | 200 | — | seeded on first schedule/dispatch | — |
| 2026-08-04T14:02:25Z | 200 | success | PASS — exactly one winner every round; bigger deposit won more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/30916755267) |
| 2026-08-05T02:06:52Z | 200 | success | PASS — exactly one winner every round; bigger deposit won more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/30968356222) |
| 2026-08-05T13:59:48Z | 200 | success | PASS — exactly one winner every round; bigger deposit won more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/31012852394) |
| 2026-08-06T02:10:30Z | 200 | success | PASS — exactly one winner every round; bigger deposit won more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/31064808556) |
| 2026-08-06T13:57:43Z | 200 | success | PASS — exactly one winner every round; bigger deposit won more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/31108353821) |
| 2026-08-07T02:29:00Z | 200 | success | PASS — exactly one winner every round; bigger deposit won more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/31141296978) |
| 2026-08-07T12:54:50Z | 200 | success | PASS — exactly one winner every round; bigger deposit won more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/31180166384) |
| 2026-08-08T01:16:25Z | 200 | success | PASS — exactly one winner every round; bigger deposit won more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/31232214887) |
| 2026-08-08T12:39:17Z | 200 | success | PASS — exactly one winner every round; bigger deposit won more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/31257696125) |
| 2026-08-09T01:21:35Z | 200 | success | PASS — exactly one winner every round; bigger deposit won more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/31288079563) |
| 2026-08-09T12:41:19Z | 200 | success | PASS — exactly one winner every round; bigger deposit won more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/31313873361) |
| 2026-08-10T01:23:10Z | 200 | success | PASS — exactly one winner every round; bigger deposit won more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/31346903057) |
| 2026-08-10T12:58:43Z | 200 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/31390511501) |
| 2026-08-11T01:20:43Z | 200 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/31448981581) |
| 2026-08-11T08:06:32Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/31471710325) |
| 2026-08-11T08:26:40Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/31473152864) |
| 2026-08-11T12:55:18Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/31493471839) |
| 2026-08-12T01:30:02Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/31553737051) |
| 2026-08-12T13:00:18Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/31599139397) |
| 2026-08-13T01:39:55Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/31658363130) |
| 2026-08-13T13:01:16Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/31702747887) |
| 2026-08-14T01:38:47Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/31761204656) |
| 2026-08-14T12:57:35Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/31802492982) |
| 2026-08-15T00:59:59Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/31855226906) |
| 2026-08-15T12:29:29Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/31884693845) |
| 2026-08-16T01:03:25Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/31918655297) |
| 2026-08-16T12:31:26Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/31947253487) |
| 2026-08-17T01:01:31Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/31983668825) |
| 2026-08-17T12:35:48Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/32030556662) |
| 2026-08-18T00:59:24Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/32086515193) |
| 2026-08-18T12:37:24Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/32137727494) |
| 2026-08-19T01:00:23Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/32203301026) |
| 2026-08-19T12:38:44Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/32253639527) |
| 2026-08-20T01:00:06Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/32319340786) |
| 2026-08-20T12:39:36Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/32369914903) |
| 2026-08-21T01:03:47Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/32434900579) |
| 2026-08-21T12:38:44Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/32482793945) |
| 2026-08-22T01:00:16Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/32542067013) |
| 2026-08-22T12:31:14Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/32573167283) |
| 2026-08-23T01:05:10Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/32609454389) |
| 2026-08-23T12:31:58Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/32639619063) |
| 2026-08-24T01:02:33Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/32678476176) |
| 2026-08-24T12:41:04Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/32728313762) |
| 2026-08-25T01:02:04Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/32795907078) |
| 2026-08-25T12:39:56Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/32848759279) |
| 2026-08-26T01:03:39Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/32917465606) |
| 2026-08-26T12:43:14Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/32970002384) |
| 2026-08-27T07:01:27Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/33047981227) |
| 2026-08-27T21:40:47Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/33119178407) |
| 2026-08-28T08:49:21Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/33156803303) |
| 2026-08-28T21:41:43Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/33213600239) |
| 2026-08-29T05:25:53Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/33236111418) |
| 2026-08-29T16:08:28Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/33262106491) |
| 2026-08-30T03:21:58Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/33290057565) |
| 2026-08-30T15:57:53Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/33321061255) |
| 2026-08-31T03:18:21Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/33353368756) |
| 2026-08-31T18:41:45Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/33426352964) |
| 2026-09-01T03:20:54Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/33465817023) |
| 2026-09-01T16:00:18Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/33529093935) |
| 2026-09-02T02:38:52Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/33583930977) |
| 2026-09-02T15:53:54Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/33651418446) |
| 2026-09-03T02:45:03Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/33708741824) |
| 2026-09-03T15:43:18Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/33774184453) |
| 2026-09-04T02:49:07Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/33830446631) |
| 2026-09-04T15:41:41Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/33890857320) |
| 2026-09-05T02:43:50Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/33939856651) |
| 2026-09-05T14:29:41Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/33971931664) |
| 2026-09-06T02:41:28Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/34007086811) |
| 2026-09-06T14:51:24Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/34040430318) |
| 2026-09-07T02:39:18Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/34076949588) |
| 2026-09-07T17:09:46Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/34146335174) |
| 2026-09-08T02:51:37Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/34181462770) |
| 2026-09-08T15:55:25Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/34247753732) |
| 2026-09-09T02:51:31Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/34304810537) |
| 2026-09-09T15:51:02Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/34372851429) |
| 2026-09-10T02:52:49Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/34431094870) |
| 2026-09-10T15:46:13Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/34497692028) |
| 2026-09-11T02:46:42Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/34555861158) |
| 2026-09-11T15:48:01Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/34618169822) |
| 2026-09-12T02:55:44Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/34668951620) |
| 2026-09-12T14:55:41Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/34700656442) |
| 2026-09-13T02:54:57Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/34734168058) |
| 2026-09-13T15:32:46Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/34765876443) |
| 2026-09-14T03:08:46Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/34801503167) |
| 2026-09-14T17:34:18Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/34875460057) |
| 2026-09-15T03:10:37Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/34923927528) |
| 2026-09-15T16:09:26Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/34993082912) |
| 2026-09-16T03:07:34Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/35050543942) |
| 2026-09-16T16:02:40Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/35119191870) |
| 2026-09-17T03:11:25Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/35177170287) |
| 2026-09-17T16:09:23Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/35244716324) |
| 2026-09-18T02:58:29Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/35301370758) |
| 2026-09-18T15:44:55Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/35364209331) |
| 2026-09-19T02:56:27Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/35417078822) |
| 2026-09-19T15:16:36Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/35451256673) |
| 2026-09-20T03:09:29Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/35485804323) |
| 2026-09-20T15:21:37Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/35519275781) |
| 2026-09-21T03:06:24Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/35556285677) |
| 2026-09-21T17:47:24Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/35634136654) |
| 2026-09-22T03:05:31Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/35681813012) |
| 2026-09-22T16:11:34Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/35752343553) |
| 2026-09-23T03:05:24Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/35812880581) |
| 2026-09-23T16:00:42Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/35885597267) |
| 2026-09-24T02:56:49Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/35949314240) |
| 2026-09-24T16:25:26Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/36027131202) |
| 2026-09-25T03:13:16Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/36089407004) |
| 2026-09-25T16:25:35Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/36160565829) |
| 2026-09-26T03:17:26Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/36214295941) |
| 2026-09-26T15:40:34Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/36252703571) |
| 2026-09-27T03:25:22Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/36291308363) |
| 2026-09-27T16:19:15Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/36332742108) |
| 2026-09-28T03:22:41Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/36373424377) |
| 2026-09-28T19:10:55Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/36470338963) |
| 2026-09-29T03:59:26Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/36519519268) |
| 2026-09-29T17:32:46Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/36605592987) |
| 2026-09-30T03:46:44Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/36665861629) |
| 2026-09-30T17:32:02Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/36751937450) |
| 2026-10-01T03:53:37Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/36812521912) |
| 2026-10-01T17:57:01Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/36903050950) |
| 2026-10-02T03:51:14Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/36961906640) |
| 2026-10-02T17:22:24Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/37040147945) |
| 2026-10-03T03:35:38Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/37093671176) |
| 2026-10-03T15:38:59Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/37133941083) |
| 2026-10-04T04:05:24Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/37175923098) |
| 2026-10-04T16:22:59Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/37216490610) |
| 2026-10-05T03:49:53Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/37260926170) |
| 2026-10-05T20:08:59Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/37367843749) |
| 2026-10-06T04:37:59Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/37414550768) |
| 2026-10-06T17:51:10Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/37506632859) |
| 2026-10-07T04:04:00Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/37569587583) |
| 2026-10-07T18:22:30Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/37666212312) |
| 2026-10-08T04:16:12Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/37726611339) |
| 2026-10-08T18:22:08Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/37823604139) |
| 2026-10-09T04:21:28Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/37883437363) |
| 2026-10-09T17:55:13Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/37969541525) |
| 2026-10-10T04:06:41Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/38022865154) |
| 2026-10-10T16:53:27Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/38069420345) |
| 2026-10-11T03:43:06Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/38109236014) |
| 2026-10-11T17:16:28Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/38158872200) |
| 2026-10-12T04:06:15Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/38202357663) |
| 2026-10-12T20:51:06Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/38306773003) |
| 2026-10-13T05:15:19Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/38350380598) |
| 2026-10-13T18:50:07Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/38449744634) |
| 2026-10-14T03:21:10Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/38505714814) |
| 2026-10-14T16:25:37Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/38597831956) |
| 2026-10-15T02:59:24Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/38673819575) |
| 2026-10-15T16:13:40Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/38767047544) |
| 2026-10-16T02:57:12Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/38842971526) |
| 2026-10-16T16:00:15Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/38928336355) |
| 2026-10-17T02:48:29Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/38996299632) |
| 2026-10-17T14:53:24Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/39042600019) |
| 2026-10-18T02:49:57Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/39091427585) |
| 2026-10-18T15:18:59Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/39139858526) |
| 2026-10-19T03:03:21Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/39192758640) |
| 2026-10-19T18:16:51Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/39301056567) |
| 2026-10-20T03:12:34Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/39362997036) |
| 2026-10-20T16:17:14Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/39455953249) |
| 2026-10-21T03:07:51Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/39536763944) |
| 2026-10-21T16:32:08Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/39635513802) |
| 2026-10-22T03:13:09Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/39714925309) |
| 2026-10-22T16:33:10Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/39814902225) |
| 2026-10-23T03:10:59Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/39893534672) |
| 2026-10-23T16:23:06Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/39986196868) |
| 2026-10-24T03:05:40Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/40056837325) |
| 2026-10-24T15:19:26Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/40106367639) |
| 2026-10-25T03:00:01Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/40156506984) |
| 2026-10-25T15:29:03Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/40207070204) |
| 2026-10-26T02:59:01Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/40261704460) |
| 2026-10-26T18:10:27Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/40375225561) |
| 2026-10-27T03:31:36Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/40444566703) |
| 2026-10-27T17:22:54Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/40549911873) |
| 2026-10-28T03:47:16Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/40628567511) |
| 2026-10-28T17:50:55Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/40739418840) |
| 2026-10-29T04:09:39Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/40816094620) |
| 2026-10-29T17:58:33Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/40926253120) |
| 2026-10-30T04:09:46Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/41001265057) |
| 2026-10-30T17:40:27Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/41100608108) |
| 2026-10-31T03:52:50Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/41166170529) |
| 2026-10-31T16:45:39Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/41221146314) |
| 2026-11-01T04:04:01Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/41271533116) |
| 2026-11-01T17:34:33Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/41332096753) |
| 2026-11-02T04:08:27Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/41386708216) |
| 2026-11-02T21:20:49Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/41527360712) |
| 2026-11-03T05:08:28Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/41582045602) |
| 2026-11-03T18:59:11Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/41698814091) |
| 2026-11-04T04:40:01Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/41774488508) |
| 2026-11-04T19:17:50Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/41895416145) |
| 2026-11-05T04:55:18Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/41970653310) |
| 2026-11-05T19:26:22Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/42093774406) |
| 2026-11-06T04:54:37Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/42165165335) |
| 2026-11-06T18:49:41Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/42274073195) |
| 2026-11-07T04:26:27Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/42338414232) |
| 2026-11-07T17:21:35Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/42395837418) |
| 2026-11-08T04:10:21Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/42445653539) |
| 2026-11-08T17:33:42Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/42505499159) |
| 2026-11-09T04:25:13Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/42561625587) |
| 2026-11-09T21:53:33Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/42706625934) |
| 2026-11-10T05:47:59Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/42764270206) |
| 2026-11-10T19:15:38Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/42883307234) |
| 2026-11-11T04:30:04Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/42959539543) |
| 2026-11-11T19:12:12Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/43084848571) |
| 2026-11-12T05:34:40Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/43162213481) |
| 2026-11-12T19:29:49Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/43290572686) |
| 2026-11-13T04:51:55Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/43368165339) |
| 2026-11-13T19:08:48Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/43489267939) |
| 2026-11-14T04:45:26Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/43558126619) |
| 2026-11-14T17:37:51Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/43622063055) |
| 2026-11-15T04:37:26Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/43677512927) |
| 2026-11-15T18:26:55Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/43746739972) |
| 2026-11-16T04:33:12Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/43804702950) |
| 2026-11-16T21:35:32Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/43961470873) |
| 2026-11-17T06:19:22Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/44030224796) |
| 2026-11-17T20:25:13Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/44168965789) |
| 2026-11-18T05:44:55Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/44246281274) |
| 2026-11-18T19:54:44Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/44385265725) |
| 2026-11-19T05:43:55Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/44467072812) |
| 2026-11-19T19:54:33Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/44603011915) |
| 2026-11-20T05:32:12Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/44681589063) |
| 2026-11-20T19:34:03Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/44803199463) |
| 2026-11-21T05:26:42Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/44870852931) |
| 2026-11-21T18:39:10Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/44936626883) |
| 2026-11-22T04:51:53Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/44986835302) |
| 2026-11-22T18:59:14Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/45058063975) |
| 2026-11-23T05:32:06Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/45118290208) |
| 2026-11-23T23:19:19Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/45287645055) |
| 2026-11-24T08:10:25Z | 40 | success | PASS — exactly three winners (top-3) every round; bigger deposit lands in the top-3 more | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/45353686035) |
| 2026-11-24T21:52:50Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/45495393012) |
| 2026-11-25T06:47:08Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/45563119874) |
| 2026-11-25T20:59:28Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/45700067461) |
| 2026-11-26T06:38:49Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/45769574096) |
| 2026-11-26T20:52:27Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/45894088049) |
| 2026-11-27T06:29:12Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/45952107465) |
| 2026-11-27T20:37:46Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/46064879366) |
| 2026-11-28T06:04:15Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/46114867327) |
| 2026-11-28T19:29:26Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/46181389482) |
| 2026-11-29T05:22:52Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/46228856569) |
| 2026-11-29T19:53:03Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/46303311443) |
| 2026-11-30T05:56:04Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/46362812576) |
| 2026-12-01T00:54:47Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/46548991695) |
| 2026-12-02T10:01:05Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/46856769783) |
| 2026-12-03T14:24:00Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/47126116607) |
| 2026-12-04T12:45:54Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/47337195656) |
| 2026-12-05T05:50:43Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/47485838144) |
| 2026-12-05T19:49:44Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/47561764675) |
| 2026-12-06T05:36:47Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/47613879310) |
| 2026-12-06T19:49:18Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/47693725755) |
| 2026-12-07T05:57:47Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/47760051986) |
| 2026-12-08T01:10:21Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/47960166308) |
| 2026-12-08T23:00:38Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/48182240082) |
| 2026-12-09T09:22:19Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/48269929974) |
| 2026-12-10T02:17:43Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/48455256175) |
| 2026-12-11T05:11:46Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/48718764729) |
| 2026-12-12T05:00:27Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/48933764164) |
| 2026-12-13T03:50:59Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/49063564021) |
| 2026-12-14T03:08:37Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/49203175267) |
| 2026-12-15T09:24:41Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/49507258662) |
| 2026-12-16T05:31:08Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/49727025430) |
| 2026-12-16T20:44:09Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/49900357639) |
| 2026-12-17T04:30:19Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/49976102973) |
| 2026-12-17T17:36:11Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/50115600525) |
| 2026-12-18T03:47:30Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/50219746446) |
| 2026-12-18T17:20:03Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/50347993490) |
| 2026-12-19T03:42:55Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/50439111109) |
| 2026-12-19T16:28:08Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/50511076595) |
| 2026-12-20T03:29:28Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/50575794879) |
| 2026-12-20T16:45:29Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/50652165747) |
| 2026-12-21T03:48:16Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/50723599199) |
| 2026-12-21T20:44:35Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/50894854902) |
| 2026-12-22T05:22:46Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/50980310109) |
| 2026-12-22T18:41:49Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/51139072749) |
| 2026-12-23T04:38:46Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/51248717335) |
| 2026-12-23T18:36:51Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/51408558450) |
| 2026-12-24T04:44:15Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/51511505945) |
| 2026-12-24T18:14:57Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/51641724718) |
| 2026-12-25T04:27:37Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/51724422839) |
| 2026-12-25T18:15:56Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/51827651794) |
| 2026-12-26T04:25:51Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/51896444345) |
| 2026-12-26T17:16:12Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/51981076963) |
| 2026-12-27T04:04:11Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/52054268598) |
| 2026-12-27T17:45:08Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/52147101051) |
| 2026-12-28T04:33:51Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/52224989843) |
| 2026-12-28T21:56:16Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/52393869059) |
| 2026-12-29T05:46:24Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/52458956956) |
| 2026-12-29T19:34:22Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/52597571878) |
| 2026-12-30T04:46:52Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/52681494962) |
| 2026-12-30T18:59:10Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/52818419471) |
| 2026-12-31T04:52:32Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/52904342145) |
| 2026-12-31T19:28:07Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/53025306174) |
| 2027-01-01T05:10:55Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/53092708664) |
| 2027-01-01T19:23:58Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/53187353296) |
| 2027-01-02T04:41:55Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/53249547555) |
| 2027-01-02T17:51:38Z | 40 | failure | FAIL — see run log | [run](https://github.com/elhadjipapealaminesarr-creator/ndimbal/actions/runs/53334744624) |
