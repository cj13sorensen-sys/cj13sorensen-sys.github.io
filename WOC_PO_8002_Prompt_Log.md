# WOC PO-8002 demo and prompt log

Group 9 · IS 3060 · December 7, 2026

## Run the demo

Open `WOC_PO_8002_Demo.html` in a browser. The file runs offline without setup. It is a focused presentation version of the earlier WOC Vendor Review prototype.

1. Click **Validate and generate draft**. Show the historical Alpine Gear Co. order for Bike Parts: 16 days promised, 26 days actual, 10 days late, stockout flag Yes.
2. Click **Record buyer sign-off**. Point out the local sign-off and the confirmation that no message was sent.
3. Click **Try missing lead time**, then **Validate and generate draft** again. Show that the draft is blocked and sign-off is unavailable. Click **Load historical PO** to reset the case. If there is time, change the recorded delay to 9 and show the reconciliation check.

The demo illustrates how a unified PO tracker could give the buyer one checked record for supplier follow-up instead of reconciling separate spreadsheets and messages. The attached presentation's slide labeled 10 and the earlier `WOC_Vendor_Review.html` supplied the historical case. The demo uses a fixed template, stores sign-off only in the open page, and has no live data feed, model call, messaging, or automatic escalation. Edited inputs are labeled as a simulation.

## Actual prompts from this build

| Order | User prompt (verbatim) | How it informed the build |
| --- | --- | --- |
| 1 | okay can you do that? pick one? specific to suplpy chain track for woc improve on their errors outlined through this project of is 3060 | Chose the source-data and vendor follow-up failure around Alpine Gear Co.'s PO-8002. Built validation, a supplier follow-up template, and local buyer sign-off. |
| 2 | to best fit this slide show also let me know where to link the github | Matched the demo to the attached deck's PO-8002 sequence and figures. Kept threshold routing outside the demo because the deck describes it as proposed. |

This log covers the December 7 demo revision only. Keep any earlier development log alongside it when available.

## Verification

The shipped JavaScript handlers passed local checks for the historical draft and sign-off, missing promised lead time, inconsistent delay, invalid numbers, simulation labels, clearing prior sign-off after an edit, and restoring historical values. The checks used a simulated document rather than a full browser. Open the file in the presentation browser before presenting.
