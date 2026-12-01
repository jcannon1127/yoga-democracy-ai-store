# From phone photos of box slips to a warehouse receiving notice

When boxes arrive from our factory, our third-party warehouse needs an advance shipping notice
(ASN): every SKU and quantity coming in. They can only receive a SKU that already exists in
their product master. Our source of truth was a paper slip taped to each box.

## How it works now

1. I photograph the slip on each box.
2. The agent reads the slips. The factory's style column already encodes style + size + print,
   so it's used directly as the SKU; other columns sometimes shift a row in the printout.
3. **Every box reconciles against its printed total.** A mismatch means a misread, and the agent
   rereads before going on. When the quantity column is unreadable, it derives quantity from
   total cost ÷ unit cost.
4. Every SKU is checked against the warehouse's product master. **Missing SKUs are added first**,
   with weight, dimensions, price and tariff code learned from sibling products already on the
   sheet, and highlighted so the warehouse can see what's new.
5. Then the ASN is written as a new dated tab, and I OK it before the warehouse is told.

First run: **9 boxes, 194 SKU lines, 855 units**, and **92 SKUs** that would have been refused
at the dock because the warehouse had never heard of them.

## Mistakes that became rules

- **Zero-padding.** We once sent `1117L1` where the warehouse expected `1117L001`. They created
  ~312 duplicate products. Now SKUs are always padded and duplicates are checked before
  appending.
- **Trust the paper.** The factory's digital box summary under-reported contents. The physical
  slip wins.
- **Woven vs knit.** Factory invoices carried woven-fabric tariff codes; our goods are knit. The
  correct codes are now documented and used everywhere.
- **Snapshot first.** Before any bulk edit to a sheet the warehouse relies on, take a backup.

Each of these cost us something once. Writing them into the agent's brief means they cost us
only once.
