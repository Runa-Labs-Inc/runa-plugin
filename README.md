# Runa

Runa brings your meetings into Claude. Prepare for what's next, recap what was decided and who owes what, draft the follow-up, and find exactly what was said, with every answer linked back to its meeting in Runa.

## What you can ask

- "Prep me for my next meeting."
- "What did we decide on the Acme call, and what do I owe them?"
- "Write the follow-up for this morning's meeting."
- "Did Riley actually agree to the October 1 date?"
- "What did I miss this week?"

## What's included

**Skills**

- **Meeting prep**: a one-screen brief before a meeting, covering who's coming, where things stand, what's owed in each direction, and what to raise.
- **Meeting recap**: decisions, action items, and open questions for one meeting, a person, a topic, or a stretch of time.
- **Follow-up email**: a draft built from the meeting's decisions and action items. You send it; Runa never does.
- **Find what was said**: the verbatim quote, speaker, and timestamp behind a claim, and whether a decision was later changed.

**The Runa connector** (`https://mcp.joinruna.com/mcp`) searches and reads your meetings, transcripts, summaries, action items, and documents in Runa, the people and companies you meet with, your upcoming meetings, and the apps you've connected to Runa: HubSpot, Salesforce, Gmail, Outlook, Google Drive, Slack, Linear, Notion, and Basecamp.

## Get started

1. Add Runa from Claude's directory.
2. On the plugin's Connectors tab, connect Runa and sign in with Google or Microsoft. Your first sign-in creates your Runa account.
3. Ask about a meeting. Runa records meetings with its desktop app, available at [downloads.joinruna.com](https://downloads.joinruna.com), so a new account has nothing to search until its first recording.

The plugin follows your Claude account into Cowork and Claude Code. To add it to Claude Code on its own, run:

```
/plugin install runa --marketplace Runa-Labs-Inc/runa-plugin
```

## Data and privacy

The plugin is read-only. Claude reads your Runa data through the Runa connector, signed in as you, and sees only what you can already open in Runa, within your organization's policy for AI assistants. It can't record or join meetings, send messages, or change anything in Runa or in your connected apps. Audio recordings and voice profiles are never shared. The plugin stores nothing and sends nothing anywhere else.

**Recording and consent.** The plugin never records: it only reads meetings already in your Runa account. Recording happens in the Runa app on your own device, never as a bot in the call. Before you record, tell everyone in the meeting and get the consent the law requires where you and they are. Runa's [Terms](https://docs.joinruna.com/legal/terms#6-recording-voiceprints-and-consent) (section 6) require it.

To disconnect, switch off Claude in Runa under Settings → Connectors → AI assistants, or remove the connector in Claude.

[Privacy policy](https://docs.joinruna.com/legal/privacy) · [Terms](https://docs.joinruna.com/legal/terms) · Help: [admin@joinruna.com](mailto:admin@joinruna.com)
