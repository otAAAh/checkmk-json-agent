<!-- Paste this as a REPLY in the existing forum.checkmk.com topic (the one the
     0.12.0 announcement started), so everyone following it is notified. If you
     also post it as a new topic, add the H1 below back in:

     # Generic JSON API is moving into Checkmk — this extension goes into maintenance mode
-->

**Big news for this plugin:** the Generic JSON API special agent is **moving into
Checkmk itself**, starting with **Checkmk 3.0**. Thank you to everyone who used it,
reported bugs and asked for features here — that feedback is what made it ready for
this step.

## 🏁 What this means

- **On Checkmk 3.0 and later**, the JSON API agent ships with Checkmk. You no
  longer need this extension package. Use the built-in agent instead.
- **This repository goes into maintenance mode.** No new features will be added
  to the extension package. New work happens in Checkmk itself.
- **Checkmk 2.4 and 2.5 stay supported.** They get bug fixes and security fixes
  for as long as Checkmk maintains these lines. If you run 2.4 or 2.5, nothing
  changes for you: keep using the MKP from the
  [Releases](https://github.com/otAAAh/checkmk-json-agent/releases) page.

## ⬆️ Upgrading to Checkmk 3.0

<!-- TODO: fill in once the migration path is final:
     - Are existing rules (the "JSON API" rule set) taken over automatically,
       or does the rule have to be recreated?
     - Do service names and metric history stay the same?
     - Must the json_api / json_api_explorer MKPs be removed before or after
       the update?
     - Is the Explorer wizard part of the built-in version? -->

Before you update a site to 3.0, read the upgrade notes in
[UPGRADING.md](https://github.com/otAAAh/checkmk-json-agent/blob/main/UPGRADING.md).
They explain what happens to your existing rules, and when to remove the
extension packages.

## 🐛 Bugs and questions

- **On 2.4 or 2.5:** report bugs as before, as an
  [issue on GitHub](https://github.com/otAAAh/checkmk-json-agent/issues) or here in
  this thread.
- **On 3.0 and later:** the agent is part of Checkmk now, so please use the usual
  Checkmk channels — this forum, or Checkmk support if you have a subscription.
- **Feature requests:** post them here in the forum. They will be considered for
  the built-in agent, not for this package.

Thanks again for all the feedback over the last releases — see you in Checkmk 3.0! 🚀
