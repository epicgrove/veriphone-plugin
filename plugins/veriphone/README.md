# Veriphone for Claude

Check phone numbers from Claude: valid or not, mobile, landline or VoIP, carrier and country, for 243 countries.

- **The Veriphone MCP server** at `https://mcp.veriphone.io`: verify one number or up to 50 at a time, see your credits, see which countries have the current carrier lookup.
- **A skill** that teaches Claude which lookup answers which question, what each costs, and how to clean a list without wasting credits.

## Install

```
claude plugin marketplace add epicgrove/veriphone-plugin
claude plugin install veriphone@veriphone
```

Then type `/mcp` in Claude Code, choose **veriphone** and sign in. New to Veriphone? Create an account on the same page: 1,000 standard lookups every month are free, no card.

## Ask

- Is +1 416 967 0000 a mobile or a landline?
- Which numbers in leads.csv are VoIP?
- Who is the carrier of this number today, and was it ported?
- Add phone validation to the sign-up form.

## Cost

| Lookup | Credits |
|---|---|
| Standard: valid or not, line type, carrier, country | 1 |
| Current carrier: adds the carrier serving the number today | 10, or 1 when it cannot be resolved; needs a plan or a credit pack |
| Credits, coverage, example numbers | free |

## Your data

- The plugin sends Veriphone only the numbers you ask about, and holds no key or password.
- The connection has its own key on your account, "Claude Code (connected)". Revoke it on your [API page](https://app.veriphone.io/app/api) to disconnect.
- Lookups are processed in memory and never written to a database; request addresses stay in server logs for 30 days. See [security and data retention](https://veriphone.io/security) and the [privacy policy](https://veriphone.io/privacy).

Help: support@veriphone.io or [veriphone.io/contact](https://veriphone.io/contact). License: MIT.
