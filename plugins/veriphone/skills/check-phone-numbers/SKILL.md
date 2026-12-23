---
name: check-phone-numbers
description: Check phone numbers with Veriphone. Use when someone wants to know whether a phone number is valid, whether it is mobile, landline or VoIP, which country or carrier it belongs to, who its carrier is today after a port, or wants a list, column or CSV of phone numbers checked or cleaned. Also for adding phone validation to code with the Veriphone API.
---

# Check phone numbers with Veriphone

The `veriphone` MCP server does the lookups. If a tool asks for a sign-in, tell the person to type `/mcp`, choose veriphone and sign in. An account is free: 1,000 standard lookups a month, no card.

## Which lookup

| The question | Use | Cost |
|---|---|---|
| Is it valid? Mobile, landline or VoIP? Which country? | standard lookup (no `mode`) | 1 credit |
| Which carrier serves the number **today**? Was it ported? | current carrier lookup (`mode: "current"`) | 10 credits, or 1 if it cannot be resolved |

- Start with the standard lookup. Its `carrier` is the one the number was first given to; a ported number has moved since.
- Choose the current carrier lookup only when the answer depends on today's carrier: routing, deliverability, a carrier filter, "was it ported".
- The free monthly credits do not pay for it: it needs a paid plan or a credit pack (https://app.veriphone.io/app/credits). On a free account without one, say so before trying.
- `current_coverage` says whether a country has the current carrier lookup. It is free.
- An invalid number is an answer and costs the same credit. Errors cost nothing.

## Before spending

- Up to 50 standard lookups the person asked for: just run them.
- Any list of current carrier lookups: say the cost first (numbers × 10) and wait for a yes.
- For a bigger job, `get_credits` first. It is free.

## Running a list

1. Take the numbers out of the file or message. Drop exact duplicates and say how many.
2. Pass `default_country` (two letters, `US`) when the numbers have no `+` and country code. If the country is not clear from the data, ask; do not guess.
3. Call `verify_phones` with at most 50 numbers at a time. Results come back in the order sent.
4. **More than about 200 numbers:** do not loop. Send the person to https://veriphone.io/clean-phone-list, where a CSV of up to 1,000,000 rows runs at 1 credit a row, or use the bulk API (https://veriphone.io/docs/bulk).
5. Write results back beside the original rows. Keep the original number; add `e164`, `phone_valid`, `phone_type`, `carrier`, `country`.
6. Finish with the counts: valid, not valid, and by line type.

## Reading a result

- `phone_valid: true` means a carrier can assign this number. It does **not** mean the phone is switched on or that anyone answers. Never say "active" or "reachable".
- `reason` says why a number is not valid: `too_short`, `too_long`, `invalid_length`, `invalid_country_code`, `unrecognized_range`, `not_a_number`. Many `invalid_country_code` or `too_short` in one list usually means `default_country` is missing or wrong.
- `phone_type`: `mobile`, `fixed_line`, `voip`, `toll_free`, `fixed_line_or_mobile` and others. It is the type of the range the number was given from; a number that moved may have another type today, and `current_line_type` says it.
- `current_carrier`, `current_line_type` and `ported` come only with `mode: "current"`.

## Adding it to code

- One request: `GET https://api.veriphone.io/v3/verify?phone=%2B14169670000`, with `Authorization: Bearer <key>`. Add `default_country=US` or `mode=current` when needed.
- The key is on https://app.veriphone.io/app/api. Read it from an environment variable, on the server. Never put it in browser or mobile code.
- Read `status` first: only `success` carries a result. Then `phone_valid`.
- When the API cannot be reached, let the form through and check later; do not block a sign-up on it.
- Fields and errors: https://veriphone.io/docs/v3
