# Reviewer accounts

One user access per store (doc#30, decision 4), like the app stores' `apple@`, `googleplay@` and `amazon@remem.me`:

| Store | User access | Verse accounts |
|---|---|---|
| Claude | anthropic@remem.me | Anthropic Review English, Anthropic Review Deutsch |
| ChatGPT | openai@remem.me | OpenAI Review English, OpenAI Review Deutsch |
| Meta Muse | meta@remem.me | Meta Review English, Meta Review Deutsch |

Verse account names are unique across all of Remember Me, so plain names such as "English" or "Deutsch" are taken; the names above aren't.

The stores reject an account that needs a second factor, an email code or a new sign-up, so the reviewers sign in with email and password only. Keep the passwords in the password manager and enter them only in the stores' private fields, never in this repo.

## Set up (once per user access)

Below, `<Store>` is `Anthropic`, `OpenAI` or `Meta`.

1. **Register** at https://web.remem.me with the address and a strong password. The address must receive mail for the activation link.
2. **Verse accounts.** The activation creates a first verse account named after the address (`anthropic` or `openai`).
   - Rename that one to `<Store> Review English`, with English as the language of the verses and of the references. It has to be the first account: the daily reading uses the oldest account's language. Its translation is the one of the last verse added in the app, or NIV for English when none has been added there (the CSV import doesn't set it).
   - Add a second one, `<Store> Review Deutsch`, with German as the language of the verses and of the references.
3. **Import the verses** in the mobile app; the web app can't import files. Save the two lists under [Reviewer verses](#reviewer-verses) as `reviewer-en.csv` and `reviewer-de.csv` (UTF-8) and copy them to the phone (on Android, into a folder other than Download). In each verse account, open the file menu in the visibility bar on the right and choose "Import from file":
   - `reviewer-en.csv` into the English account: 4 New, 4 Due, 4 Known; labels Peace, Trust, Hope, Gospel and God's Word.
   - `reviewer-de.csv` into the German account: 3 New, 3 Due, 3 Known; labels Frieden, Vertrauen, Evangelium and Gottes Wort.
4. **Check.** The English account shows 4 / 4 / 4 and the German one 3 / 3 / 3 in New / Due / Known. Asked in Claude for "my accounts", `list_accounts` returns exactly these two.
5. **Publish one collection, kept out of Discover.** Publish the English account's label "Peace" as a collection in the app, with the description "Four verses about peace to memorize." The released app has no switch for Discover yet (app#661), so the collection shows there until you hide it. Hide it right away:
   1. Add `https://auth.remem.me/mcp` to Claude as a connector and sign in as the reviewer.
   2. Ask: "Hide my collection Peace from Discover." The assistant calls `update_collection` with `listed: false`. (Or switch Listed off in the Django admin, rm_replication → Decks.)
   3. Check: `https://rpl.remem.me/v1/collections/<id>/` shows `"listed": false`. The id is in the assistant's answer or in `list_accounts`.

6. **Export a backup.** In the mobile app, in each verse account, first turn off "Boxes" in the visibility bar and choose "All verses"; the export takes only the verses on screen. Then file menu → "Export to file". Keep the files next to the password. To restore an account, delete its verses and import its file again.

The Amazon reviewer's collection "Meditate on (ESV)" (436663845892087) was unlisted on 2026-10-06.

## Keeping the accounts usable

- A review in a conversation saves its answers, as the app does: a remembered verse leaves the Due box for the Known box. After a test review, restore the Due box from the backup files.
- The Known verses fall due between 2027-02-06 and 2027-02-10, 128 days after their last review. To keep the boxes as they are after that, delete the verses and import the CSV files again with newer review dates.
- Reviewers may add, edit or delete verses while testing. Deleted verses are in the waste bin at web.remem.me; restore the rest from the backup files.

## Instructions for the reviewers

Paste this into Claude's "Test & launch" step and into ChatGPT's "Review details", with the store's own account names. The email address and the password go into the credentials fields. Meta's portal takes a shorter version in the test user's notes (Integration credentials → Test users).

> **Sign-in.** The connector signs in with OAuth. When the Remember Me sign-in page (auth.remem.me) opens, enter the email address and the password from the credentials field. There is no second factor and no email code.
>
> **Test data.** The test user has two verse accounts, "`<Store>` Review English" and "`<Store>` Review Deutsch" (German). Each holds verses in all three review boxes (New, Due and Known) and several labels. The English account also has a collection of its own, "Peace", which is published but not shown in the public library. When the assistant asks which account to use, answer "`<Store>` Review English".
>
> **What to try.**
> 1. "Help me memorize Philippians 4:6-7." adds the verse to the New box.
> 2. "Quiz me on the Bible verses that are due today." starts a review, one verse at a time. Each answer is saved as in the app: a remembered verse moves to the Known box, and "undo" takes back only the last answer. When the Due box is empty, review the Known box ("Quiz me on my known verses."): that is practice and saves nothing, so it can be repeated.
> 3. "What is today's Bible reading?" returns today's passages from a one-year reading plan.
> 4. "Find a collection of Bible verses about peace that I can memorize." searches the public library.
> 5. "Add the note "Learned for Sunday school" to my verse John 3:16." edits one of the user's verses.
>
> **Limits.** An assistant can send at most 30 requests to change something within five minutes (adding or changing many cards at once counts as one) and add or change 300 cards per day; reading and review answers are not limited. Each account also has a storage limit. Deleted verses go to the waste bin at https://web.remem.me, where they can be restored.
>
> **Help.** support@remem.me

## Reviewer verses

The lists are kept here rather than as `.csv` files: Anthropic's plugin directory refuses `.csv` files from organizations it hasn't Verified.

`reviewer-en.csv`:

```csv
Reference,Passage,Source,Topic,Commit date,Review date,Level,Labels,Image URL,Note
Isaiah 26:3,"You will keep whoever's mind is steadfast in perfect peace, because he trusts in you.",WEB,,,,,Peace,,
Matthew 11:28,"Come to me, all you who labor and are heavily burdened, and I will give you rest.",WEB,,,,,Peace,,
Psalm 46:10,"Be still, and know that I am God. I will be exalted among the nations. I will be exalted in the earth.",WEB,,,,,Peace,,
Romans 15:13,"Now may the God of hope fill you with all joy and peace in believing, that you may abound in hope in the power of the Holy Spirit.",WEB,,,,,Hope,,Pray this for the small group.
John 3:16,"For God so loved the world, that he gave his only born Son, that whoever believes in him should not perish, but have eternal life.",WEB,God's love,2026-08-03,2026-09-20,3,Gospel,,
Psalm 119:105,"Your word is a lamp to my feet, and a light for my path.",WEB,,2026-08-17,2026-09-28,2,God's Word,,
Proverbs 3:5-6,"Trust in Yahweh with all your heart, and don't lean on your own understanding. In all your ways acknowledge him, and he will make your paths straight.",WEB,,2026-07-06,2026-09-14,4,Trust,,
Romans 8:28,"We know that all things work together for good for those who love God, for those who are called according to his purpose.",WEB,,2026-09-07,2026-10-01,1,Trust,,
Psalm 23:1,"Yahweh is my shepherd; I shall lack nothing.",WEB,,2026-04-06,2026-10-01,8,Trust,,
John 14:27,"Peace I leave with you. My peace I give to you; not as the world gives, I give to you. Don't let your heart be troubled, neither let it be fearful.",WEB,,2026-05-04,2026-10-02,8,Peace,,
Joshua 1:9,"Haven't I commanded you? Be strong and courageous. Don't be afraid. Don't be dismayed, for Yahweh your God is with you wherever you go.",WEB,,2026-05-18,2026-10-03,8,Trust,,Memory verse from the youth camp.
Philippians 4:13,"I can do all things through Christ who strengthens me.",WEB,,2026-06-01,2026-10-05,8,Trust,,
```

`reviewer-de.csv`:

```csv
Reference,Passage,Source,Topic,Commit date,Review date,Level,Labels,Image URL,Note
"Jesaja 26,3","Du erhältst stets Frieden nach gewisser Zusage; denn man verläßt sich auf dich.",LUT12,,,,,Frieden,,
"Matthäus 11,28","Kommet her zu mir alle, die ihr mühselig und beladen seid; ich will euch erquicken.",LUT12,,,,,Frieden,,
"Psalm 46,11","Seid stille und erkennet, daß ich Gott bin. Ich will Ehre einlegen unter den Heiden; ich will Ehre einlegen auf Erden.",LUT12,,,,,Frieden,,
"Johannes 3,16","Also hat Gott die Welt geliebt, daß er seinen eingeborenen Sohn gab, auf daß alle, die an ihn glauben, nicht verloren werden, sondern das ewige Leben haben.",LUT12,Gottes Liebe,2026-08-03,2026-09-20,3,Evangelium,,
"Psalm 119,105",Dein Wort ist meines Fußes Leuchte und ein Licht auf meinem Wege.,LUT12,,2026-08-17,2026-09-28,2,Gottes Wort,,
"Römer 8,28","Wir wissen aber, daß denen, die Gott lieben, alle Dinge zum Besten dienen, denen, die nach dem Vorsatz berufen sind.",LUT12,,2026-09-07,2026-10-01,1,Vertrauen,,
"Psalm 23,1",Der HERR ist mein Hirte; mir wird nichts mangeln.,LUT12,,2026-04-06,2026-10-01,8,Vertrauen,,
"Johannes 14,27","Den Frieden lasse ich euch, meinen Frieden gebe ich euch. Nicht gebe ich euch, wie die Welt gibt. Euer Herz erschrecke nicht und fürchte sich nicht.",LUT12,,2026-05-04,2026-10-02,8,Frieden,,
"Josua 1,9","Siehe, ich habe dir geboten, daß du getrost und freudig seist. Laß dir nicht grauen und entsetze dich nicht; denn der HERR, dein Gott, ist mit dir in allem, was du tun wirst.",LUT12,,2026-05-18,2026-10-03,8,Vertrauen,,
```
