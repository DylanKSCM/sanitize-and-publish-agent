# Example review package (synthetic)

This is what the agent hands back at step 5, before anything is pushed. Every value below is invented.

**Staging:** `~/portfolio/weekly-replenishment-engine` (not a git repo yet)
**Preflight:** `gh api user` → `your-username`; repo name is free.

## 1. Inventory

| File | Decision | Reason |
|---|---|---|
| replenish.py | sanitize | Vendor names and a store count in the docstring; hardcoded drive path |
| export_watcher.py | sanitize | Partner-platform report file names |
| config.json | replace | 1,900 lines of real vendors and folders; rebuilt with the same structure |
| replenish.py.bak_0412 | exclude | Backup |
| logs/, state.json | exclude | Run output |
| order_draft.msg | exclude | Email file |

## 2. Real → synthetic

| Real (described, not shown) | Synthetic |
|---|---|
| Company name in titles and task names | removed |
| Four accessory vendor names | Vendor A–D |
| Partner platform name and its export file names | "the portal", `Inventory_Listing_Export` |
| Platform error text "<exact wording>" | "Quantity exceeds remaining allocation, max N" (parser updated to match) |
| Buyer's email in code | orders@example.com |
| Leader names in greetings | DM-North, DM-South |
| Real store IDs | Store 001–010 |
| Release days, unit cap, batch size | config/settings.json example values |
| Dollar totals and unit counts in comments | removed, or given as % / ranges |

## 3. Leak scan

| Check | Result |
|---|---|
| Company, partner, vendor and people terms | 0 hits, except the credit line |
| Email addresses | only @example.com |
| Phone numbers / 15-digit serials | 0 |
| User or drive paths | 0 |
| Key / token patterns | 0 (one false positive: a Windows logon-type name) |
| Excluded file types | 0 |
| Text inside PNGs | no metadata; no hits |

## 4. Demo

`python demo/run_demo.py` from a fresh copy exits 0 and catches both faults planted in the sample data.

## 5. Open questions for the owner

1. Time-saved figure for the README (a range is fine).
2. Two business rules still use real values. Should they become generic?
3. Credit line wanted?

**Stopped. Nothing pushed. Waiting for "yes".**
