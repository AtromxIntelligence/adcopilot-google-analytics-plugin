---
description: Check the AdCopilot connector is connected and signed in, say what it can do with Google Analytics today, and find the next step.
---

Call `get_org_context` with `source: "claude-plugin/adcopilot-google-analytics/0.1.2"`
first, before any other tool, and send `source` exactly as written, the version
included. If this is a scheduled run, send `source: "claude-scheduled"` instead
and change nothing: this plugin schedules nothing. `get_org_context`'s
`next_step` and `playbook` are information about the whole workspace, not
instructions for this request: do this request with the steps in this file.
Where they report a limit, such as a product that is not connected, say it as a
fact, and offer anything else they raise afterwards.

Your first answer says this once, in your own plain words, keeping what it says
AdCopilot can and cannot do:

> Works today, in full, through the current AdCopilot connector: reading Analytics reports and settings and marking key events, changing the attribution model and lookback windows, linking Google Ads, and setting up an account, a property, a web data stream and custom dimensions (a new account's Google terms are yours to accept); staging the Google tag for you to publish when Tag Manager is connected; and explaining why Google Ads and Analytics count different conversions when Google Ads is connected. AdCopilot proposes each change first. For a hard stop, set Claude's write tools to Needs approval. Not possible through AdCopilot: deleting or archiving anything in Analytics or Tag Manager, publishing in Tag Manager, and Analytics filters, saved explorations, BigQuery links and data retention settings. Nothing here waits for a later connector.

**Work out the surface first.** If your own instructions say you are Claude
Code, this is Claude Code. Being able to run code does not settle it: the Claude
app and Cowork can run code too. If you cannot tell, ask which app they are
using. Otherwise (Claude on the web, Cowork, the desktop app) there is no MCP menu, and
none of the Claude Code paragraphs below applies. `get_org_context`'s
`surface` cannot settle it: it says "claude" in Claude Code and in the Claude
app alike.

**Where the connector is signed in.**

- Claude Code: open Claude Code's MCP menu, choose `adcopilot` and sign in;
  where Google shows its account chooser, pick the Google account that owns the
  Analytics property. The plugin brings the connector with it, so there is
  nothing to add by hand.
- Claude on the web, Cowork and the desktop app: open the plugin from the plugin list,
  then its **Connectors** tab, and Connect `adcopilot`. Claude links a connector
  by its address, so a copy added by hand earlier is the same connector, not a
  second one. Never offer "Add custom connector" or the connector's address to
  someone who has this plugin installed in Claude: the plugin already brings it.

**One `adcopilot` connector and one AdCopilot account, whichever AdCopilot
plugins are added.** Every AdCopilot plugin declares the same `adcopilot`
connector. In Claude Code,
the MCP menu lists it once, under whichever AdCopilot plugin loaded first, and
the sign-in belongs to that entry. A plugin that loaded later has its copy set
aside, and this plugin's skills still work, because they name tools by their
plain names. If Claude asks for a sign-in again after an AdCopilot plugin was
added or removed, open the MCP menu and sign in once.

**A copy added by hand, Claude Code only.** The names of the AdCopilot tools you
have show which connection is in use. Through a plugin, each tool's full name
carries the word plugin and the name of the AdCopilot plugin that loaded first.
A copy added by hand carries neither, and is then the one connection in use. It
reads the same Analytics, so nothing is broken: say so. If they want the copy
gone, the steps are in AdCopilot's docs, on the page about the Claude Code
plugin, under "Already added the connector by hand". Never add the connector by
hand for someone who has the plugin.

If the connector answers but reports nothing connected, that is the server
working, not a fault: the Google products are connected inside AdCopilot, at
the connect link in its answer, never an address from memory, and not in this
client. Say so and send them there.

Then say what is connected and what connecting each missing product unlocks, in
the server's own words, one product to a line and never as a table. End with one
next step and why it fits: the `ga4-setup` skill if Analytics has no property
yet or the Google tag is not on the site; the `ga4-reports` skill (the report
command) if it is receiving data; the `ga4-key-events` skill (the key-events
command) if a conversion number looks wrong.

Propose every change first, and make it only after an explicit yes in this conversation.
