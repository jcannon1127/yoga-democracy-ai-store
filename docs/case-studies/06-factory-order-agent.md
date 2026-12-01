# Drafting factory production orders from live sales

We own our factory in Kenya. Every two to three weeks someone has to decide what it makes
next: which styles, which prints, how many of each size. That used to be a long afternoon with
spreadsheets, and the answer still leaned on gut feel.

## What the agents do

It's a small pipeline. Each stage is a deterministic script; the agent's job is to run them in
order, make the judgment calls between them, and hold the review conversation with me.

1. **Data** — pull 90 days of shipped order lines and the latest stock snapshot. If the stock
   snapshot is stale, say how stale before forecasting anything.
2. **Forecast** — project demand per print, compare against stock plus what's already in
   production, and suggest quantities to cover lead time (21 days) plus six weeks of sales.
3. **Rules** — apply the business rules I've taught it: discontinued styles, seasonal prints,
   prints we're deliberately letting sell out. These live in a "Rules" tab I can edit myself,
   so the next run already knows.
4. **Human gate** — the projection lands in a shared Google Sheet. I fill in an
   **Approved qty** column. Nothing moves until I do.
5. **Drafting** — approved totals are split into sizes XS–3XL from the real historical size mix
   (with fallbacks when a combo is new), rounded so sizes add back up exactly, and written in
   the factory's own packing-slip format with their names for each style and print.
6. **Critic** — a separate review pass before I see it: at-risk SKUs that didn't make the
   draft, suppressed items that still sell, a draft total wildly off past orders, fabric needed
   versus fabric on hand, and any new style the factory has no name for yet.

## What changed

- A production order draft is a review job now, not a build job.
- My corrections turn into rules. "Stop making that print" said once in chat becomes a row in
  the Rules tab, and the forecast respects it every time after.
- The critic step checks what I'd miss when tired: if a draft comes out five to ten times the
  size of a normal order (around 1,700–2,000 units), something upstream is wrong, and it says
  so before I ever see the numbers.

## The rule

The pipeline never sends anything to the factory. It produces a draft; I review it and send it
myself. Real money and real purchase orders always get a human.
