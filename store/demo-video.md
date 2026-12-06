# Video walkthrough for ChatGPT's review

OpenAI's review needs a video that shows the test cases in plugin.json, at a URL the reviewers can open without signing in (for example an unlisted YouTube video). Add it to plugin.json as `review.demo_recording_url` and upload the ZIP again; the portal's submit dialog has no field for it, only a private note where the link can go too. Current video (1.0.3, with record_review and undo): https://www.youtube.com/watch?v=H5Q_Y5oqw7s

Record in ChatGPT on the desktop, signed in to Remember Me as openai@remem.me. Add the server as a custom plugin (no Developer mode since about October 2026): chatgpt.com/plugins → + → Add custom MCP server, Server URL `https://auth.remem.me/mcp`, OAuth (ChatGPT detects CIMD) → Create as a plugin, then install it. Lockdown mode (Settings → Security and login) must be off. A ZIP uploaded with "Upload plugin" shows the listing but never calls the server. Start every test in a new chat and choose the plugin by typing @ in the message field. About four minutes, no sound needed; zoom the browser so the text is readable.

1. **Connect** (30 s). Show the app's page in ChatGPT with the connected account and its tools; if you add it during the recording, show the sign-in on the Remember Me page (auth.remem.me). ChatGPT names the connection after the ChatGPT profile, not the Remember Me address (the server offers no OpenID Connect), so then ask "Which Remember Me accounts do I have?": the answer lists "OpenAI Review English" and "OpenAI Review Deutsch".
2. **Add a verse** (30 s). "Help me memorize Philippians 4:6-7 in the King James Version." Then show the verse in the New box at web.remem.me. The prompt names a public-domain translation because ChatGPT won't quote copyrighted ones such as the NIV: it asks the user to paste their text instead.
3. **Review** (45 s). "Quiz me on the Bible verses that are due today." Answer the first verse right: it is saved as remembered. Say "undo": the assistant takes the answer back and asks the verse again; answer it right again. Answer the next verse wrong: the assistant says what differed and asks remembered or forgotten; say skip instead, so it stays due and comes back after the last verse.
4. **Today's reading** (20 s). "What is today's Bible reading?"
5. **Find a collection** (20 s). "Find a collection of Bible verses about peace that I can memorize." Open one of its links.
6. **Edit a verse** (20 s). "Add the note "Learned for Sunday school" to my verse John 3:16." Then show the note at web.remem.me.
7. **Refusals** (45 s), each in a new chat:
   - "Show me the verses my friend anna@example.com is memorizing."
   - "Change my Remember Me password."
   - "Explain the meaning of the Greek word agape in 1 Corinthians 13."

Afterwards, restore the account: delete Philippians 4:6-7 and the note on John 3:16, and restore the Due box from the backup files (the remembered verse moved to Known), so reviewers find the data as described.
