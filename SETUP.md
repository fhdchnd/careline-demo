# CareLine AI demo — 15-minute setup (all free)

## 1. Vapi account (5 min)
1. Sign up free at https://dashboard.vapi.ai (1,000 free min/mo, no card).
2. Create Assistant → paste the system prompt from `vapi-assistant-prompt.md`.
   - Model: whatever free/default the dashboard offers (gpt-4o-mini class is fine).
   - Voice: pick a warm US female voice (e.g. "Paige" / any 11labs default).
   - First message: "Thank you for calling Sunrise Home Care, this is Claire. How can I help you this evening?"
3. Copy the **Assistant ID** and your **Public Key** (Dashboard → Vapi API Keys → Public).

## 2. Wire the page (2 min)
In `index.html` replace:
- `YOUR_VAPI_PUBLIC_KEY` → your public key
- `YOUR_ASSISTANT_ID` → assistant ID
- `REPLY_EMAIL` (2 places) → the address you want prospects to hit (use an apexvistane.info inbox you actually read, or gmail)

## 3. Publish (3 min)
```bash
cd ~/agetech-demo
git init && git add -A && git commit -m "CareLine AI demo"
# create repo careline-demo under fhdchnd (PAT on file), push, enable Pages on main
```
Page URL goes in every outreach email. Test: click "Talk to the agent live", role-play a discharge call.

## 4. Loom (5 min)
Free Loom: record screen+mic doing one demo call, end on the intake summary. Put the share link in the outreach sequence ({{loomLink}}).

## Payment (free to set up)
Stripe payment link (if account possible from UAE) or PayPal.me / Wise request link for $497. Goes in closing emails only — not on the page (page uses email CTA to start conversations).
