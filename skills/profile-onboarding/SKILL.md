---
name: profile-onboarding
description: "Use when: viewing Monaiq seller profile status, payouts status, retrieving seller ApiKey (owners only) and IssuerClientId, reviewing terms and privacy documents, setting billing rules, or registering the customer sign-in that skips the emailed code on a free claim."
agent: monaiq
auto-invoke:
  - "User wants to view their seller profile or retrieve SDK credentials"
  - "User wants to review terms of service before accepting"
  - "User asks about their onboarding status or account details"
tags: [profile, onboarding, credentials, terms, payouts]
category: onboarding
allowed-tools: [profile, account, monaiq_journal, fetch_step_resources, mcp__plugin_monaiq_monaiq__profile, mcp__plugin_monaiq_monaiq__account, mcp__plugin_monaiq_monaiq__monaiq_journal, mcp__plugin_monaiq_monaiq__fetch_step_resources]
tier: 3
invoked-by: [getting-started]
---

<objective>
Review seller profile status, retrieve seller checkout credentials when requested, and present terms/privacy documents without leaking secret-bearing values. Profile acceptance is a checkpointed tool action, not automatic background work.
</objective>

<input-context>
Receives from getting-started:
- detectedState (optional): { profileComplete, resellerEnabled } — skip viewing if state is known

If invoked without upstream context, checks profile state directly.
</input-context>

<output-context>
Provides to downstream skills:
- profileData: { issuerClientId, profileStatus, resellerStatus, apiKeyAvailable, platformStanding, payoutsState, canSellFree, canSell }

Used by implement-purchase-flow for checkout configuration. Purchased EncodedCredential values come from checkout results, not the seller profile.
</output-context>

<execution_context>
Follows the skill layout and shared workflows in `_shared/protocols.md`. This skill contributes only session/profile status, terms review, credential availability summaries, and checkpointed terms acceptance guidance.
</execution_context>

<monaiq-agent-handoff>
Follow the Direct Invocation Contract in `_shared/protocols.md` (mutation-capable variant — terms acceptance is a checkpointed tool action).
</monaiq-agent-handoff>

<workflow>
1. Run `_shared/workflows/startup.md` for `profile-onboarding`.
2. **Response Pattern.** Follow `_shared/protocols.md` § Response Pattern. The gate this skill owns is **profile status + terms acceptance**. Evidence sources, in priority order: `profile` (`ProfileStatus`, `ResellerStatus`, `IssuerClientId`), prior journal decisions, route packet. The recommendation is the next forward action that unblocks catalog/checkout/implementation; the host-native question lets the user proceed, view terms/privacy, or pause.
3. Call `profile` to detect `ProfileStatus`, `ResellerStatus`, `IssuerClientId`, `platformPlan`, `payouts`, `canSellFree`, `canSell`, `attention` and `appProblems`. (Authentication is handled by the MCP client's OAuth flow; on `AuthError`, ask the user to complete the sign-in prompt and retry.)
3a. Read `platformPlan.standing` from the same response — it is the commercial half of "can this account sell", and the status fields do not answer it. Do not skip it because the terms are accepted.
3b. Read `payouts` from the same response — the money half of "can this account sell" — and `attention`, what needs the user now (see What Needs The Seller below). Tell the user the `payouts.line`, how many things are asked (`payouts.outstanding`) and by `payouts.deadline`, and send them to `payouts.portalUrl`. While the plan is missing or payouts were never connected, that is the become-a-seller wizard, the same page as `platformPlan.nextStep.url`: hand it over once. When `payouts.state` is `By invitation`, follow Charging Money Needs An Invitation below instead.
3. Present status in business-readable terms: what the account can do now, what is blocked, and which next action unblocks catalog, checkout, or implementation work.
4. Retrieve seller credentials only when needed for catalog/checkout setup or explicitly requested. Never write raw `ApiKey`, `EncodedCredential`, `.env`, user-secrets, or secret-bearing values into prompts, `.monaiq`, summaries, docs, or generated plugin output.
5. If the user wants to accept terms, stop at `CHECKPOINT-PRE-TERMS-ACCEPTANCE`, follow `_shared/workflows/checkpoint.md`, present the terms/privacy review state, record the user's approval result, then call `profile` step 4 only after approval.
6. Coalesce profile status summaries, checklist progress, and handoff context through `_shared/workflows/completion.md` without secret values, then call `skill_completed` once.
</workflow>

<reference>
## State Routing Reference

- ProfileStatus = NotStarted -> guide full profile setup.
- ProfileStatus = Incomplete -> show missing profile work.
- ResellerStatus = Enabled -> show summary and offer credential retrieval.
- ResellerStatus = Enabled and `platformPlan.standing` is `None` or `Lapsed` -> the account is set up but cannot sell yet. Send the user to `platformPlan.nextStep.url` (the `sellerWizardUri`) and stop; see Platform Standing below.

## View Profile

Call the `profile` tool with `startStep=1` to view the seller profile.

**Key fields:**

| Field | Description |
|-------|-------------|
| `IssuerClientId` | Unique seller identifier — used in SDK configuration and checkout requests |
| `ContactEmail` | Primary contact email for the account |
| `BusinessName` | The name buyers see; required to accept the seller agreement, set by an owner in the Portal |
| `SupportContact` | Where buyers reach the account for help: an email address or an https link, set by an owner in Settings |
| `LegalName` | Legal business name on file |
| `ProfileStatus` | Account completeness: `NotStarted` → `Incomplete` → `Completed` |
| `ResellerStatus` | Onboarding state: `NotStarted`, then `Enabled` on accepting the seller agreement. Any account accepts it, in the Portal (see Accepting Terms below) |
| `platformPlan` | The account's Monaiq platform standing — what it may SELL (see Platform Standing below) |
| `payouts` | Where the seller's payouts stand (see Payouts below) |
| `canSellFree` | True when a free or trial offering can go on sale and be taken now: the seller agreement is accepted and the account holds a plan. `canSellFreeBlockedBy` lists what is missing (`terms`, `plan`, and `paused` when Monaiq paused the account). Neither payouts nor the invitation stand before it |
| `canSell` | True when an offering that charges money can go on sale and be paid for: the account is invited, terms are accepted, the account holds a plan, and payouts are `Connected` or `Needs attention`. `canSellBlockedBy` lists what is missing (`invitation`, `terms`, `plan`, `payouts`) |
| `attention` | What needs the seller, what is coming up and what only informs, in the words their Home says it (see What Needs The Seller below) |
| `appProblems` | Why Monaiq refused an app's license check or usage report in the last 7 days, newest first: relay each `line` with its `next`. Empty when nothing was refused, null when it could not be read: say so, never that there are none |

**Status meanings:**

- **ProfileStatus = NotStarted** — Account created but no profile information submitted
- **ProfileStatus = Incomplete** — Some profile fields are filled but required information is missing
- **ProfileStatus = Completed** — All required profile information is on file
- **ResellerStatus = NotStarted** — Seller terms not accepted; the seller account is not activated. Any account can accept the seller agreement: send an owner to the Portal's start-selling steps (see Accepting Terms below), invited or not
- **ResellerStatus = Enabled** — The seller account is active: the user can create products and offerings (a completed checkout creates each license). That is not the same as being able to sell: a free or trial offering also needs platform standing (`canSellFree`), and an offering that charges money also needs the invitation and payouts that can pay (`canSell`; see Platform Standing, Payouts and Charging Money Needs An Invitation below)

`resellerStatusDescription` says "Seller onboarding is complete: seller terms are accepted and the account is active." only when payouts are `Connected`, `Needs attention`, `By invitation` or `Not available` (where the `payouts` block says why, once). Otherwise it says "Seller terms are accepted and the account is active." followed by the payouts state and what is left. Repeat that sentence; never say onboarding is complete on your own.

The `IssuerClientId` is the primary identifier for the seller account. It is used as the `IssuerClientId` parameter in checkout requests and appears in license metadata.

**Identity is per environment.** One person is a different seller account in each Monaiq environment (production, UAT), and every product, offering and feature id differs between them; an environment reset changes them all. Record the `IssuerClientId` and catalog ids under the environment `profile` names in its `environment` field (`production` or `uat`), never as one value for all environments. Do not copy an id from one environment into another's configuration.

## Platform Standing

`profile` step 1 returns a `platformPlan` block alongside the status fields. Accepted terms and `ResellerStatus = Enabled` establish that the account IS a seller; `platformPlan` establishes whether Monaiq will let it SELL. They are two different facts and an account can hold the first without the second.

**`platformPlan.standing`:**

| Standing | What it means for selling |
|----------|---------------------------|
| `Package` | A paid Monaiq plan (Entry / Growth / Scale) is held. Selling works. |
| `Preview` | The free Preview Monaiq plan is held. Selling works, with the top tier's allowances. |
| `Trial` | A time-limited platform trial is running. Selling works until it ends — `nextStep.daysRemaining` says how long is left. |
| `Lapsed` | A plan was held and is no longer live. New sales are refused; every license already issued keeps validating. |
| `None` | No plan was ever held. New sales are refused. |
| `Unknown` | Standing could not be read this call, with the reason in `platformPlan.error`. Report it; do not treat it as `None`. |

`platformPlan.hasStanding` is the same answer as a boolean, and `platformPlan.allowances` carries what the plan grants (counts, with `Unlimited` spelled out; roadmap items marked `coming`).

**The remedy is always the same, and it is not a tool call.** When standing is `None` or `Lapsed` — or when a `Trial` is close to ending — hand the user `platformPlan.nextStep.url`, which is the `sellerWizardUri` from `monaiq://config/endpoints`. Tell them what it does and stop there.

- **Never attempt to buy a plan through MCP.** No tool acquires one, and none will: acquiring a plan is a commercial act the person performs in the wizard.
- **Never gate your own work on standing.** Catalog CRUD, credential retrieval, SDK guidance, and the marketplace listing all keep working without a plan. No MCP tool refuses on standing; what changes without one is that a BUYER's checkout is refused.
- **Never invent the URL.** Resolve `sellerWizardUri` from `monaiq://config/endpoints`, or use the one `platformPlan.nextStep` handed you.

**What it costs, stated plainly when the user asks:** selling on Monaiq requires a Monaiq plan. The wizard states which plans are open and what each one costs. Do not promise a price, a discount, or a free plan — say what the wizard shows and let the user read it.

## Payouts

A seller is paid through their payment partner, which boards businesses in Canada only. In the Monaiq Portal the seller gives their country first; where Monaiq's seller agreement has an amendment for that partner, an owner accepts it there. Then the payment partner's secure page asks about the seller and their business, and returns to Monaiq. The payment partner takes each buyer's payment and pays the seller; what it asks for and how it pays differ between partners, so say what `payouts.line` says rather than assuming a bank payout. Monaiq keeps its platform fee on each sale, and the partner's own fees are added to it: send the seller to the Fees page on Monaiq's site for them. Whether Monaiq's fee comes back on a refund depends on the partner, so state neither.

`profile` step 1 returns a `payouts` block: `state`, `line`, `outstanding`, `deadline` and `portalUrl`. It also carries `action`, the one thing the user does about it, in the Portal's words. It is Monaiq's own reading of the seller's payouts account, in eight words and never the provider's codes. Say `line` to the user as written.

`sellsWhere` says where a business can be to charge money, and `buyersWhere` where a customer's card can be billed, each in words, or null when they could not be read. Read them to the user when they ask where they can sell, and send them to Monaiq support when they want to sell somewhere else. Neither limits a free or trial offering, which asks for no card.

| `payouts.state` | What it means | canSell |
|-----------------|---------------|---------|
| `By invitation` | Charging money needs an invitation and this account is not invited yet, so there is nothing to set up. `line` is the server's sentence. Free and trial offerings sell. | false |
| `Not available` | No payment partner takes sellers where the business is, so there is nothing to set up and no invitation to ask for. `line` says why, and what still sells. | false |
| `Not started` | Payouts have not been set up. | false |
| `Setting up` | The seller's details are still being given, or are being checked with nothing for the seller to do (`outstanding` is 0). | false |
| `Connected` | The seller sells and is paid. Where their payouts account has no screen for changing details, `line` says they change them through Monaiq support. | true, except while `line` says the account isn't open to buyers yet: Monaiq finishes that, and nothing is needed from the user |
| `Needs attention` | The seller still sells. Something is needed by `deadline` (`outstanding` above 0), or the account is being reviewed and nothing is needed from the seller (`outstanding` is 0); either way being paid may wait. | true |
| `Paused` | Selling is paused: the seller's customers keep access and their renewals wait. The provider wants something (`outstanding` above 0), is reviewing the account, the business is somewhere Monaiq takes no sellers yet, or Monaiq paused it. `line` says which. | false |
| `Stopped` | The payouts account was declined. Licenses already sold run to the end of what was paid for and don't renew. | false |
| `Disconnected` | The payouts account is no longer connected, by the seller's own disconnect, a withdrawn permission at the partner or Monaiq support; the seller sets up payouts again. Licenses already sold run to the end of what was paid for and don't renew. | false |

`outstanding` is how many things are asked of the seller (0 when nothing is); `deadline` is when they are due, or null when there is no date. What the things are is shown on the Payouts page, not here.

**The remedy is a page, not a tool call.** For any state but `Connected`, hand the user `payouts.portalUrl`. While payouts are `By invitation` it is the Portal's support form, where the user asks for an invitation (`invitationRequestUri` in `monaiq://config/endpoints`). While payouts were never connected (`Not started`, `Setting up`) it is the become-a-seller wizard (`sellerWizardUri` in `monaiq://config/endpoints`), which takes the user through the business name, the seller agreement, the plan and payouts in one place; when the plan is missing too, `platformPlan.nextStep.url` is the same page, so hand it over once. Once payouts were connected it is the Payouts page (`payoutsUri`), where an established seller answers what their payouts need. Either page opens the setup screens in the user's own signed-in session.

- **Never set up or fix payouts yourself.** No tool starts onboarding or acts on a payouts account, and no link into those screens is ever handed to an agent or sent in a message.
- **Never gate your own work on payouts.** Products, offerings, credentials and SDK work carry on, and so does publishing: a free or trial offering at any time, and an offering that charges money once the account is invited. Until payouts are connected, buyers cannot pay for a paid offering, and the `offering` and `implement_purchase_flow` tools say so beside each one.
- **Never quote a provider code.** If a user asks, the Payouts page has the detail.

## What Needs The Seller

`attention` is what the seller's Home shows, for you to relay. Each line has a `line`, an `actionPath` on the portal, a `due` when a day is known, a `kind`, a `severity`, and a `count` of how many it stands for.

- `needsAction`: something has stopped, or will unless the seller acts, such as a payment that didn't go through, a customer waiting for an answer or a questionnaire to answer. Relay every line, first to last, with where to act.
- `comingUp`: trials and licenses that end soon. Offer it after; nothing is asked.
- `information`: news, such as payouts being back on. Never present it as something to do.
- `couldNotRead`: a part that could not be checked. Say so. Never tell the user nothing needs them there.

No customer is named: a line gives the plan and the day, and `actionPath` opens the license, where the seller sees whose it is. A line of kind `ReplyLate` or `ReplyWaiting` gives the day the answer is due, and `actionPath` opens the conversation: what the customer wrote is read and answered there, never here. A `needsAction` line of kind `PlanStanding` is the same fact as `platformPlan`: say it once, with `platformPlan.nextStep.url`.

## Charging Money Needs An Invitation

While Monaiq is in preview, an account puts an offering that charges money on sale, and sets up payouts, only once it is invited. Everything else is open to every account: accepting the seller agreement, taking a Monaiq plan, building products and features, creating and drafting offerings of any kind, and putting free and trial offerings on sale for buyers to take.

`canSellBlockedBy` holding `invitation` says exactly that, and `payouts.state` is then `By invitation`. Then:

- Lead with starting free, and carry on with the rest of the work. When `canSellFree` is true, a free or trial offering goes on sale now; when it is false, `canSellFreeBlockedBy` names what is left (the agreement and the plan are both in the become-a-seller wizard).
- Say `payouts.line` to the user once, as written. Do not repeat it on every turn, and do not treat it as a failure.
- Offer `payouts.portalUrl`, where they ask for an invitation, when the user wants to charge money. Starting needs no invitation, so it is never the first thing the user is sent to do.
- Keep an offering that charges money (Recurring, OneTime, PayAsYouGo) in `Draft` until the invitation is granted. Listing one answers `SellerAdmissionRequired` and saves nothing (see `_shared/protocols.md` § Refused For The Invitation).
- Never send the user to set up payouts while the invitation is missing, and never ask for the invitation on their behalf.

## Retrieve Credentials

Call the `profile` tool with `startStep=2` to retrieve seller credentials used for catalog and checkout operations. The step never returns the `ApiKey`: it is shown once, when it is made, on Connect › API key in the portal or in `rotate_api_key`'s response, and Monaiq keeps no copy it can show again. For an owner the step says whether a key exists (`hasApiKey`) and its last characters (`apiKeyEnding`); a member is told neither, and its `troubleshooting` block says so. Ask the user for the key they stored. If it is lost, an owner can approve `rotate_api_key`; a member asks an owner for the key, or has an owner run `provision_api_key_config`. Use the `account` tool to see which account, and which role, this connection acts as.

**Credential fields:**

| Credential | Purpose | Where Used |
|-----------|---------|------------|
| `ApiKey` | Authenticates SERVER-SIDE checkout API calls; it is the whole ACCOUNT, including what that account sells with | `CreateCheckoutSession` and `GetCheckoutResult` API key parameter |
| `IssuerClientId` | Seller identity for checkout requests | `CheckoutRequest.IssuerClientId` |

EncodedCredential is not a seller profile credential. It belongs to a SEAT of a license: it is produced when an offering is purchased and returned by checkout-result retrieval, or issued on the seat page by the account that bought it. It carries a seat-scoped runtime token, so it authorizes and meters that one seat and reaches nothing else — which is exactly why it, and never the `ApiKey`, is what a distributed application configures.

**Security:** Do not persist the `ApiKey` to disk or commit it to source control. Use environment variables or a secrets manager for production deployments. Never ship it inside an application a buyer runs.
Do not write raw `ApiKey`, `IssuerClientId` plus secret context, `EncodedCredential`, `.env`, or user-secret values into prompts, `.monaiq`, summaries, or generated plugin output.

**How credentials connect to checkout setup:**

- `ApiKey` → Used when calling `ICheckoutService` methods (see the `implement-purchase-flow` skill)
- `IssuerClientId` → Used in `CheckoutRequest` for embedded purchases

## Read Terms

Call the `profile` tool with `startStep=3` to read the Terms of Service and Privacy Policy.

Both documents must be presented to the user before acceptance. Step 3 also returns the Seller Agreement as `sellerAgreement` when it is published: present it, and tell the user an owner of the account accepts it in the Portal. The terms cover:

- **Terms of Service** — Account registration, use of services, intellectual property, data processing, limitation of liability
- **Privacy Policy** — Data collection, usage, storage practices, user rights under applicable privacy laws

Review both documents carefully before proceeding to accept terms.

## Accepting Terms (Step 4)

**Important:** Accepting terms is NOT part of this skill workflow. It is a **tool action** that modifies state.

To accept the customer terms, call the `profile` tool directly with `startStep=4` and `data={"customerTerms": true}`. They complete the profile (`ProfileStatus = Completed`). This action records the user's agreement and updates the profile status.

The seller agreement, which makes the account a seller (`ResellerStatus = Enabled`), is never accepted through this tool. An owner of the account accepts it in the Portal, in the start-selling steps (`sellerWizardUri` in `monaiq://config/endpoints`) or in Settings when a new version asks again, where the acceptance records who accepted it, the address and the browser. `resellerTerms: true` writes nothing and answers `AcceptInPortal` with `sellerAgreement.url`, the page to send the user to; sent with `customerTerms`, the customer terms are accepted and the answer carries the same `sellerAgreement`. The business name buyers see is given on the same page, before the agreement. An account whose business address is where Monaiq takes no sellers cannot accept it, and a seller cannot set up payouts without a business address on their profile.

## Billing Rules (Step 5)

A seller's rules for the customers they bill live on the account, not on offerings. Call the `profile` tool with `startStep=5` and `data` holding only the settings to change: `suspensionGraceHours` (0 to 168, the seven days a failed payment is retried; how long after a failed card payment a customer who has not paid keeps access before the license is suspended; 48 by default; 0 suspends at once), and `remindBeforeTrialEnds` (emails the customer 2 days before a trial ends; on by default). `remindBeforeRenewal` reads true and cannot be switched off: the law and the card networks require every subscriber to be emailed 7 days before each renewal of a plan of 45 days or shorter, 30 days before each renewal of a longer plan, and once a year on a monthly or shorter plan. Step 5 with no `data` reads the current values. Only an owner can change them; a member's call answers `OwnerOnly`.

## Customer Sign-in (Step 6)

When the seller's app already signs its customers in with OpenID Connect (Microsoft Entra, Google, Auth0 and the like), registering that sign-in lets a customer the app signed in claim a free license or a trial with one confirm instead of an emailed code. The app sends the customer's ID token as `BuyerIdToken` on the checkout (see the `implement-purchase-flow` skill). Paid checkouts go through the hosted checkout page and do not use it.

Call the `profile` tool with `startStep=6` and `data={"issuer": "...", "clientId": "..."}` to register or replace the pair, or both `null` to clear it. With no `data` it reads the current pair; step 1 shows it as `customerSignIn` too.

- `issuer` is compared character for character with the token's `iss`, trailing slash included. Take it from a real ID token the app received; never type it from memory. It must be an `https://` URL on a public host name.
- `clientId` is the client id of the seller's own sign-in app, the token's `aud`. It is not the `IssuerClientId`.
- A refusal answers `ValidationError` with the same sentence the portal's Customer sign-in form (Settings → Store → Advanced) shows, and writes nothing. Only an owner can change the pair; a member's call answers `OwnerOnly`.

## Related Tools

- OAuth sign-in — handled by the MCP client (prerequisite for all profile operations; no tool call)
- `profile` — The tool that executes each step of this workflow
- `implement_base` — SDK integration (configures where purchased credentials are supplied at runtime)
- `implement_purchase_flow` — Checkout integration (the buyer-bearer path needs only IssuerClientId; the server-side key path also needs the ApiKey from step 2)
- `account` — Which of the user's accounts this connection acts as, and the role held there

## Utility Workflows

- **Credential recovery**: Re-retrieve seller checkout credentials from your profile. Use purchase-flow checkout results or your application storage for purchased `EncodedCredential` values.
- **View terms**: Review Terms of Service and Privacy Policy before accepting.
- **Check seller status**: See current ResellerStatus and what to expect next.
- **Check selling readiness**: Read `canSellFree` for free and trial offerings and `canSell` for offerings that charge money. When one is false, its blocked-by list names what is missing: for `invitation`, say `payouts.line` once, lead with what goes on sale free, and offer `payouts.portalUrl`, where the user asks for an invitation, when they want to charge money; for `terms` or `plan`, hand the user `platformPlan.nextStep.url`; for `payouts`, hand them `payouts.portalUrl`. When both are the become-a-seller wizard, hand it over once.
- **Billing rules**: Read or change the grace before suspension and the two reminder switches with `profile` step 5.
- **Customer sign-in**: Register, read or clear the issuer and client id behind the one-confirm free claim with `profile` step 6.

</reference>

<success_criteria>
- Profile information is visible including `IssuerClientId`, `ProfileStatus`, `ResellerStatus`, `platformPlan.standing`, `payouts.state`, `canSellFree` and `canSell`
- When `canSellBlockedBy` holds `invitation`, the user hears `payouts.line` once and is led to start free; they get `payouts.portalUrl` to ask when they want to charge money, free and trial offerings carry on and no payouts setup is suggested
- When `canSell` is false for `payouts`, the user is told the `payouts.line` and pointed at `payouts.portalUrl`; payouts are never set up for them and no onboarding is said to be complete
- When `platformPlan.standing` is `None` or `Lapsed`, the user is pointed at the `sellerWizardUri` and no purchase is attempted through MCP
- Seller credentials are retrieved: `IssuerClientId` always, `ApiKey` for an owner (a member is told to ask an owner)
- Terms of Service and Privacy Policy are presented for review
- Step 4 (terms acceptance) is understood as a separate tool action with `startStep=4`
- No raw `ApiKey`, `EncodedCredential`, `.env`, or user-secret values are written into prompts, `.monaiq`, summaries, or generated plugin output
</success_criteria>
