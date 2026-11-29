# Examples

Real requests and the commands an agent runs for them with the OpenSilk CRM Kit. Run from the kit folder; `../my-app` is your project.

## Furniture retailer CRM

```bash
node tools/opensilk.mjs install-skill --project ../my-app
node tools/opensilk.mjs plan --project ../my-app --need contacts,omnichannel-inbox,sales-pipeline
```

Then in `my-app`:

```text
Build our CRM with the opensilk-crm skill. We sell furniture online and in two showrooms; customers reach us by chat and phone. Plan first, reuse what the kit pins, ask before changing anything.
```

## Customer care desk

```bash
node tools/opensilk.mjs install-skill --project ../my-app
node tools/opensilk.mjs plan --project ../my-app --need contacts,customer-care
```

Then in `my-app`:

```text
Use the opensilk-crm skill to add a customer-care queue: every message from any channel lands on one contact, agents reply and the touch log keeps everything.
```

## Link a shop to CRM

```bash
node tools/opensilk.mjs install-skill --project ../my-app
node tools/opensilk.mjs plan --project ../my-app --need contacts,link-other-apps
```

Then in `my-app`:

```text
Use the opensilk-crm skill to link our online shop customers to CRM contacts by phone/email without creating duplicates.
```

## What to expect

1. A plan: what is reused (with status), what is not available yet, what will be written for you, blockers.
2. A request for approval before `fetch`, dependency installs or any change.
3. Only the files the plan lists are read from the vendored sources.
4. `verify` and your tests at the end.
