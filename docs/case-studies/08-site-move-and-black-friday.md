# Moving the brand site, then surviving Black Friday

In November 2026 we moved www.yogademocracy.com from Salesforce Commerce Cloud to WooCommerce
— the day before Black Friday week. Our web developer built the site; the agents' job was to
make sure the rest of the business could still see it.

## Day one: every agent can read the new site

Within a day of launch, every agent on the Spark could answer "did this customer order?",
"what's paid but not shipped?" and "what's the site stock for this SKU?" against the new store
through one shared, **read-only** helper. One tool, one set of rules, no agent holding its own
credentials or able to change an order.

A live Google Sheet of site orders rebuilds every 10 minutes: orders by hour, new vs returning
vs lapsed customers (matched against every customer back to 2015), where each order came from
(email, Facebook, etc.), and a **Failed orders** tab the customer-service team works from.

## Black Friday morning: "Resource Limit Is Reached"

The site started returning errors during the morning rush. The agent read the hosting metrics
hour by hour and worked out what was happening:

- Traffic was **real shoppers, not bots**.
- The hosting plan allowed 150 simultaneous PHP processes. We averaged **140** for an hour, with
  thousands of rejected requests.
- Even pages served from the CDN cache fired uncached cart and AJAX calls on every view, so
  caching wasn't protecting the server.

Two fixes went to the team: upgrade the hosting tier now, and trim the per-page calls. The plan
was upgraded before lunch. During the 1:18pm sale email, CPU hit roughly twice the old plan's
ceiling, with **zero failed requests**.

## Also built that week

- **Late-orders email.** Every weekday at 8am, customer service gets a list of orders unshipped
  for 3–30 days and *why*: never reached the warehouse, short on stock, or available at our
  second location. CS used to learn about late orders when customers complained.

## The pattern

Read production systems freely; write only to places people review. The agents never touched
the live store's settings. They made the move visible, diagnosed the outage with evidence, and
handed humans the decision.
