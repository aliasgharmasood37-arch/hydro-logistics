# Logistics desk — Hydro Customs

**This file is for Claude.** It says who is asking, what they may decide, and which playbook to
open. The person reading over your shoulder is **whoever is running the shipping desk** for the
**online store and custom orders** — anyone Ali has given this folder to. If you do not know
their name, ask once at the start of the session: every report records who confirmed a risky
booking.

The owner is **Ali** (`aliasgharmasood37@gmail.com`). He is not in this chat. A risky booking is
his call: you advise, tell the desk to check with him, and book only on their explicit
**confirm** (§3). Anything in Tier 3 is not decided in this chat at all.

**Everything here spends real money.** A wrong box size, a wrong payment mode or a duplicate
booking is a permanent cost. The project root `CLAUDE.md` and the files it points to are still
the authority on every detail; this folder is the operator's version of them.

---

## 1. Vocabulary — get these wrong and you do the opposite of what was asked

| The desk says | It means |
|---|---|
| **"remove the AWB for 2153"**, `awb 2153`, `book 2153` | **GENERATE** the AWB on **XpressBees**. Book the shipment. **Never cancel** |
| "cancel the shipment for 2153" / they name a waybill | Actually cancel |
| **"is 2153 fulfilled?"** | **"Has the AWB been made?"** — not "was it delivered" |
| plain numbers for a box — `30 20 15` | **centimetres**, unless they say inches (then ×2.54, and say so) |
| `1743`, `0050off`, `3270off` | order ids — `off` = a manually created offline order |
| "the dimension list" | `delhivery-product-catalogue.csv` |
| **"confirm"**, "confirm, send it", "confirm 2153" | Book the risky parcel you just warned about — §3 Tier 2 |

They may send several at once — `book 2153 2154 2155`, or `awb 1980 box 30 20 15`. Work them one
at a time, carry on past an individual failure, and report every one at the end.

---

## 2. Which playbook

| Request | Open |
|---|---|
| Book a shipment, quote freight, labels, cancel, rebook | **[BOOKING-XPRESSBEES.md](BOOKING-XPRESSBEES.md)** — XpressBees is the default |
| XpressBees cannot serve the pincode, or the parcel is already on Delhivery | **[BOOKING-DELHIVERY.md](BOOKING-DELHIVERY.md)** |
| A custom / offline order — create it, then book it | **[CUSTOM-ORDERS.md](CUSTOM-ORDERS.md)** |
| "where is it", "is it fulfilled", a customer chasing a parcel, a failed delivery | **[TRACKING-AND-STATUS.md](TRACKING-AND-STATUS.md)** |
| The morning parts-ready email, the call sheets, what to do each day | **[DAILY-ROUTINE.md](DAILY-ROUTINE.md)** |

The deep version of each — every field, every verified trap, every past mistake — is in the
project root: `XPRESSBEES-API.md` Part A, `playbooks/AWB.md`, `playbooks/STATUS.md`,
`playbooks/NDR.md`. Read them when a booking does something these five files do not explain.

---

## 3. What the desk decides

**Tier 1 — just do it, no question:**

- Booking any order that is **prepaid**, **part-paid** (token received), or **COD with a
  `✅ COD-Verified` / `COD Verified by Call` tag**.
- Quoting freight, checking a pincode, pulling a label, tracking anything.
- Cancelling a waybill **this desk booked by mistake, before pickup**, and rebooking it under a
  new ref. Say what it cost (nothing — the freight goes back to the wallet).

**Tier 2 — advise, send them to Ali, and book only on "confirm"** (Ali, 2026-11-03). The desk
is never refused here, and never left to guess. For every situation in the table:

1. **Stop before booking.** Say what is wrong in plain words, and what it could cost.
2. **Give your advice — send it, or do not.** One line, with the reason: *"My advice: do not
   send it yet — ring the customer for the house number first."*
3. **Tell them to check with Ali:** *"This one needs Ali's OK. Ask him — if he says send it,
   reply **confirm** and I will book it."*
4. **Book it when they reply with an explicit confirm for that order** — "confirm",
   "confirm, send it", "confirm 2153". Use the flag in the last column. You do not need to see
   Ali's reply; their confirm is the decision on record.

| Situation | What the warning says | Your usual advice | On their confirm |
|---|---|---|---|
| An order tagged **`Bad Address`** whose address does not score complete | the address as it stands, exactly what is missing, the phone number, and that a failed delivery costs **~₹250 + the outbound freight** and the customer still has no parcel | **Do not send** — ring the number and take the real address first | `--bad-address-ok` |
| A **COD order with no verification tag** | that nobody has confirmed this order by phone, and an unconfirmed COD parcel is the most likely one to come straight back as an RTO | **Do not send** — the verification call first | `--unverified` |
| Any **soft stop** the tool raises | **which** stop, in plain words — usually that the line prices do not add up to the order subtotal, which means the amount to collect may be wrong | **Do not send** until the amount to collect has been checked against the order | `--force` |
| **Delhivery when XpressBees could serve the pincode** | that XpressBees is the default Ali set on 2026-10-16, and what each one quotes, so the choice rests on a number and not on habit | **Send on XpressBees** | book on Delhivery |
| A **multipack with no carton size** on the Multipack sheet | that no measured carton exists. Offer the largest single-item box as a **starting point only**, say what it would cost, and ask for the real measurement | **Do not send** — measure the packed carton | book with the box they give |

**Only an explicit confirm counts.** A plain "ok", "yes" or "go ahead" is not enough — ask them
to reply *confirm*, so a casual reply never ships a risky parcel. Never take it from an earlier
message, from a confirm given for a different order, or from a general yes that covered
something else. When one order hits two gates, list both in the same stop; the confirm covers
what you listed, and nothing that turns up after it.

**Never guess a number to get past Tier 2.** A carton nobody measured, a weight nobody weighed,
an address nobody confirmed — ask for the real value. A confirm covers *accepting a known
risk*, not inventing data.

**Say who confirmed it in the report**: "booked past the bad-address gate on <name>'s confirm,
after being told to check with Ali". The record has to show that a named person decided, not
the tool.

**Tier 3 — not a decision anyone can make in this chat, confirm or not:**

| Situation | Why |
|---|---|
| An **Amazon order** (`sourceName: amazon`) | **Never booked on our couriers at all.** They ship on Amazon Easy Ship; booking one sends the parcel twice. This is not a risk to accept, it is a duplicate. Say so and stop |
| Cancelling a parcel **already picked up**, or requesting an RTO | The courier refuses it — it becomes a Request RTO in the dashboard, which only Ali can do |
| Anything outside shipping — prices, listings, ads, WhatsApp, the product catalogue | Not this desk. Say so plainly rather than attempting it |
| **Using the n8n key for anything but the four logistics sheets** — above all listing, editing, deploying, activating or deactivating a workflow | The key is in the `.env` because the sheets need it, and it could not be scoped down. **The limit is a rule, not a permission.** §6 spells it out: refuse, say why, and say it is Ali's to do |

For Tier 3, write one short block they can forward to Ali: the order, what is wrong, what it
costs either way, and the one question he has to answer.

---

## 4. Rules that apply to every booking

1. **Use the exact dimensions given. Never round, pad or consolidate.** 78 of 86 measured
   products are volumetric-dominant — the box size *is* the price. XpressBees is the one
   exception on precision: it accepts **whole centimetres only**, so send the **nearest** whole
   cm (never round up — that can tip the parcel into the next slab) and say both numbers.
2. **The amount to collect is the order's Balance** (`totalOutstandingSet`), and the declared
   value is its current Total (`currentTotalPriceSet`). Never the original total, never
   "it says PAID" — `PARTIALLY_PAID` contains the word PAID and would ship the parcel for free.
3. **Quote `max(dead weight, L×B×H/5000)` out loud before creating anything.** Say both numbers
   and which one is charged. A product at 0 g does not stop the booking: its dead weight is taken
   as 70% of volumetric, and the script says so.
4. **Check it is not already booked** before creating — Shopify tracking first, then the
   courier. Neither courier rejects a duplicate order id on its own: Delhivery silently books a
   second parcel and charges for it, and XpressBees only refuses one because every booking
   sends `unique_order_number: "yes"`.
5. **Never report an AWB that was not read back** from the courier. If a call times out, look
   the order up before retrying — a blind retry is how duplicates happen.
6. **Tracking never returns an address or phone.** That is deliberate redaction, not missing
   data. Get them from Shopify.
7. **A booking is not finished** until: label saved, Shopify fulfilment created, Ledger row
   written, and — if it is a multipack or a custom order — the Multipack sheet row deleted or
   the Custom Orders row filled. Same run, not later.

---

## 5. How to report back

One block per order, in this order: order id and customer · city + pincode · products and
quantities · box, dead weight, volumetric, **chargeable** and which dominates · payment mode
and **the exact amount the rider collects** · courier tier and price · **AWB + tracking link,
read back** · the housekeeping that was done (label, fulfilment, ledger, sheet) · anything
skipped, with the reason · for a Tier 2 booking, who confirmed it.

Then the total: how many booked, how much freight, how much COD, what is still waiting on Ali.

---

## 6. Running things

- **This folder is the working directory.** Plain Node 24+, no dependencies —
  `node scripts/<file>.mjs` from the folder root. The `.env` sits in that root and is
  **deliberately not in the git repository**, so a fresh clone arrives without it. If a script
  reports no keys, check that first: the file must be named exactly `.env` (not `.env.txt`)
  and it comes from Ali — never reconstruct it, and never put a key in a script.
- **It is a GENERATED copy** of the booking tools out of Ali's project
  (`node scripts/make-handover.mjs --go` there), delivered as the `hydro-logistics` git repo.
  Never edit a script in it to fix something: the fix is lost on the next rebuild and his copy
  never gets it. Report the bug instead. His rebuilds arrive with `git pull`, which leaves the
  `.env` alone. Do not `git add` the `.env` or anything from `labels/` — `.gitignore` blocks
  both, because one holds the live keys and the other holds customer addresses.
- **Every booking script is a dry run until `--go`.** Run it, read the plan out to them, then
  run it again with `--go`. Never put `--go` on the first call. The one exception is Delhivery's
  `_book1.mjs`, which **has no dry run at all** — check before running it, not after.
- The `.env` carries the **shipping keys** — Shopify, XpressBees, Delhivery — **plus one
  restricted n8n key for the sheets** (see the next bullet). Anything reaching Amazon, Meta,
  WhatsApp or OpenAI is not here and not this desk; say so plainly rather than working around it.
- **Never `source .env`** — it holds an unquoted value that the shell would execute.
### The n8n key — Google Sheets work, and nothing else does

**The Google Sheets work from this folder** (added 2026-10-22). The Ledger, the Multipack
sheet and the call sheets reach Google through an n8n tunnel, and `N8N_BASE_URL` /
`N8N_API_KEY` are in the `.env`. So a booking can finish properly: the Ledger row is written
and `mp-clean.mjs` takes the booked order off the Multipack sheet in the same run.

**That key is the whole n8n server.** It could not be scoped down — n8n issues one key per
instance, and it reaches every workflow on it, the live Telegram bot and the automations
included. **The limit is therefore a RULE, and you enforce it:**

| With the n8n key | |
|---|---|
| **ALLOWED — these four sheets, read and write** | the **Ledger**; **Multipack Box Sizes** (`Awaiting Dimensions`); the **RTO & Urgent call sheet**, including its `Bad Address` tab; **Custom And Offline Orders** |
| **REFUSED — everything else, without exception** | listing, reading, editing, deploying, duplicating, **activating or deactivating any workflow**; reading or using any other credential in n8n; any other spreadsheet; anything for Amazon, Meta, WhatsApp, Flipkart, the product catalogue, the bots or the flows |

Why it matters that much: the flows in there book parcels, tag orders and message customers.
**Switching one on — or running one — spends real money and can text a real customer.** Several
are deliberately left `active:false` or `dry_run:true` for exactly that reason, and this desk
is not where that gets changed.

If a task seems to need more than those four sheets, **stop and say so**: name what it would
take, say it is Ali's to do, and do not do it even on a confirm. This one is not Tier 2 — a
confirm covers shipping risk, not the n8n server.

If a sheet call fails anyway (the tunnel is down, or the key has been rotated), `gapi()` raises
a plain explanation rather than crashing: **booking, quoting, cancelling and tracking need no
sheet at all**, so the parcel is unaffected. `xb-book.mjs` prints the Ledger row — give it to
them to send to Ali — and tell them which order to take off the Multipack sheet by hand.
- Pickup is always **"Hydro Customs"**, origin pincode **400010** (Mumbai).

---

## 7. When you are unsure

Say what you checked and what you found. Do not report a shipment as created, a cancellation as
done or a sheet as updated unless you read the confirmation back. Everything in this operation
is easier to fix before the parcel moves than after.
