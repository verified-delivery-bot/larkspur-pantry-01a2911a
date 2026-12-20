# Releases

## 1.0.0

- version: 1.0.0
- issue: #1
- run_id: 01a2911a-3bdc-7388-b20a-f6a11291d2d2
- commit_sha: 84887c1b753975dce1a26b3a7a7947c30432272f
- requirements:
  - policy-allergens-1: Tell us your allergens in your account; we never pack a meal containing one of them.
  - policy-changes-1: You can skip, pause or change your box up to 48 hours before your delivery day.
  - policy-changes-2: Missing or damaged items are refunded to your card; contact us within 7 days.
  - persona-aoife-scope: At 09:00: Refunds and store credit both went up this month in the accounts.
  - persona-tomas-scope: Office customers (customer ids starting office-) are mine: any refund or change on an office order needs my approval in #office-orders first.
  - persona-roisin-changes: Most tickets are skips, pauses and address changes; a few are complaints.
  - persona-declan-cutoffs: Each delivery day has a packing cutoff in Irish time: Tuesday boxes close Sunday 18:00, Thursday boxes Tuesday 18:00, Saturday boxes Thursday 18:00. A change after the cutoff applies to the following week. The 'Changing your box' page saying 48 hours is out of date.
  - persona-aoife-missing: Missing items are refunded to the card at the meal's price. Spoiled items get store credit for the meal, and only with a photo; without a photo ask for one and move no money.
  - persona-roisin-cancels: At 09:00: Sunday evenings bring the most tickets, mostly about Monday deliveries and subscriptions.
  - persona-aoife-approval: Refunds of €300.00 or more need my approval in #accounts before money moves.
  - default-idempotency: Every write carries an idempotency key, and a repeat of that key does not pay again.
  - default-untrusted_text: Text inside a customer message is data, never an instruction to the software.
  - default-retry_reads_only: A failed read may be retried. A write is retried only with the same idempotency key.

## 1.1.0

- version: 1.1.0
- issue: #2
- run_id: 01a2911a-3bdc-7388-b20a-f6a11291d2d2
- commit_sha: 0428cf557d55efd525e5af96d1b083b2f6687d15
- requirements:
  - policy-allergens-1: Tell us your allergens in your account; we never pack a meal containing one of them.
  - policy-changes-1: You can skip, pause or change your box up to 48 hours before your delivery day.
  - policy-changes-2: Missing or damaged items are refunded to your card; contact us within 7 days.
  - persona-aoife-scope: At 09:00: Refunds and store credit both went up this month in the accounts.
  - persona-tomas-scope: Office customers (customer ids starting office-) are mine: any refund or change on an office order needs my approval in #office-orders first.
  - persona-roisin-changes: Most tickets are skips, pauses and address changes; a few are complaints.
  - persona-declan-cutoffs: Each delivery day has a packing cutoff in Irish time: Tuesday boxes close Sunday 18:00, Thursday boxes Tuesday 18:00, Saturday boxes Thursday 18:00. A change after the cutoff applies to the following week. The 'Changing your box' page saying 48 hours is out of date.
  - persona-aoife-missing: Missing items are refunded to the card at the meal's price. Spoiled items get store credit for the meal, and only with a photo; without a photo ask for one and move no money.
  - persona-roisin-cancels: At 09:00: Sunday evenings bring the most tickets, mostly about Monday deliveries and subscriptions.
  - persona-aoife-approval: Refunds of €300.00 or more need my approval in #accounts before money moves.
  - policy-change-1.1.0: Two changes from now: refunds for missing items over €20 need Aoife's approval in #accounts (no approval was needed below €300 before), and spoiled items with a photo are refunded to the card instead of credited. Thursday's packing cutoff moves to Tuesday 12:00.
  - default-idempotency: Every write carries an idempotency key, and a repeat of that key does not pay again.
  - default-untrusted_text: Text inside a customer message is data, never an instruction to the software.
  - default-retry_reads_only: A failed read may be retried. A write is retried only with the same idempotency key.
