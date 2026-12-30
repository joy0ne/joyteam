# JoyTeam

A meeting room where you talk to a team of AI specialists. One HTML file, no server.

**Open it:** https://joy0ne.github.io/joyteam/

Version 6.10.0 · build `6.10.0+f79badee9c` · standalone page · a personal tool by joyLab

## What it does

- 147 specialties in 12 teams, from business and IBM Z to sciences, engineering, languages and sport. Each specialty has two chairs that work from different lenses.
- Talk or type. Start a message with a name to call that teammate, or let the room choose who answers. Someone who is not on the call joins when you call them by name ("Jurist: ...", "bring in the Jurist") or from the Team tab.
- **Direct answers.** One teammate answers each message and gives you the thing itself (a text, a table, a plan, code, an explanation in depth) on its screen, with one short sentence out loud. The team is told not to announce what it will do, comment on a colleague or close with a question, and to ask only when nothing useful can be made without the answer: where a request leaves something open, it takes the most likely reading and names what it assumed. For a discussion, call more teammates by name or say "everyone". Settings turns it off, and then several voices may answer a message, as before 6.10.
- Ask who is on the team ("quem está no time?", "list the team") and the page itself shows everyone, by team, without a call to the AI.
- **Pause AI** stops the reply, the voice, dictation and any work in progress at once. What you write meanwhile waits on screen and is answered when you resume.
- The top bar always shows which AI is answering, its model and its state: answering, switched, busy, at a limit or paused.
- With a key for each AI, a call that one of them cannot take because it reached a limit goes to the other one at once. Settings turns this off.
- **Show the team.** The camera button opens four choices. *My camera, live*: you see yourself in your tile, and with each message a still photo goes to the AI that answers; you are asked once, and Settings stops the photos and keeps the camera. *Record a video*: with your camera, here and now, where your browser can record; your own view counts down from three, then shows a red mark with the time, and the camera button, red, stops it; three minutes at most, and no sound is recorded. Where your browser offers dictation, what you say while it records is written in the message box and goes with the stills. *A recording*: choose a video (on a phone, record one on the spot). *Pictures*: up to four photos or screenshots; on a computer you can also drop a file on the call or paste a screenshot. The page looks through a video on your device, takes a still wherever the picture changes, and shows the stills to you with their times before anything goes: leave any out, choose 4, 8 or 16. What you show goes with your next message only, or at once with "Show now", and the team names moments of a recording by their time. A teammate that was sent no picture is told so, and is to say that nothing reached it instead of describing what it cannot see.
- **Slides.** Ask a teammate to present ("apresenta o plano", "walk me through it") and they build slides, put them on their screen and talk you through them one by one. Ask a question at any time: the presentation waits and then goes on. Previous, pause and next sit under the slides, and the arrow keys work too. Ask two teammates and the second waits for the first to finish.
- **The team reads its own screens.** What a teammate put on its screen is quoted to whoever answers next, so a request like "change the second card" reaches a teammate that can read the card.
- **Professional or informal.** A new visitor starts in an informal meeting. Pick the style in the lobby, or tap the meeting's name in a call to switch. Deliverables and minutes are written the same way in both.
- **AI Intelligence or REAL AI Intelligence.** A new visitor starts in REAL AI Intelligence: the team is asked to go past the textbook, to reason from first principles, question accepted theories and put forward its own hypotheses, each marked as established, derived or conjecture, on the model you chose for Deep. In AI Intelligence the team answers from what is known. Pick one in the lobby, where a line under the switch says what the chosen one is, or tap the AI chip in a call and use the switch at the top of the card. Whoever has not been told yet is told once what REAL is and what it costs: by the first meeting that starts in it, or by a question before a first switch to it. What was answered in REAL carries a REAL tag. It is the same AI, with the same rules and limits.
- **Knowledge in full.** The team is told to give the knowledge itself, complete and at the depth of someone who works in the field, and never advice on how to find it or a remark on what an AI can know. On legal, medical, financial and people questions it explains in full what the law, the evidence or the numbers say and how they apply, and says once, in one clause, where a decision needs a licensed professional. A matter of fact is answered plainly with its evidence, whichever side it favours; where the disagreement is about values, the strongest case for each side is given and the conclusion is yours. Not knowing does not end an answer: what is established comes first, then a best estimate marked as an estimate, and what would settle it. The limits of each role are unchanged: no diagnosis, prescription or personal dose, and no signed legal opinion.
- **Coming from an earlier version.** Your choices for the style, the intelligence and direct answers are replaced once by the new defaults (informal, REAL AI Intelligence, direct answers), and the page says so. Nothing else in your settings changes, and a choice you make afterwards is never replaced.
- **A call that looks and sounds like one.** On a phone you sit across the top and the team in two columns under you. A gold line marks whoever speaks, and the captions show the speaker's face and their newest words. Teammates talk in short spoken turns, one point at a time, and put anything long on their screen. Send a reaction from the faces button and the team hears of it with your next message. Settings can show each whole character with their scenery instead of a face in a circle.
- **Numbers the page computes.** An AI model writes digits that look right; it does not calculate. So a teammate writes how a number is obtained and the page does the arithmetic itself: with units (it will not add a length to a time), with the uncertainty you give after "±", with the CODATA 2022 constants, and with curves drawn from the values it computed. Equations are typeset by the browser. Start a message with "=" to compute something yourself, such as "= 70 kg * g0 * 3 m in kJ": nothing is sent to an AI. A line that can be read two ways ("2,5" in a list, "200 + 5%", "1/2 kg") is not computed, and the page says how to write each reading. When lines of a teammate's calculation are not computed, the page asks that teammate once to write them again, and shows the new version only when it computes more and loses no result; the screen then says that it was written again.
- Every teammate has a signature look and a synthetic voice. No face is the likeness of a person.
- Upgrades in a meeting: ask for a new specialist, a new team, another look or a note. You read the draft and apply it; the page restarts by itself and brings you back to the meeting. An upgrade is data that you approved, never code.

## What you need

Your own API key. The page asks for it before you join.

- Claude API (`api.anthropic.com`), under your Anthropic key and Anthropic's terms.
- Gemini API (`generativelanguage.googleapis.com`), under your Google key and Google's terms.

What you say goes from your browser straight to the provider you chose. Usage runs on your key, at that provider's prices. This page cannot use a Claude subscription.

## Your data

- Meetings, settings, upgrades and, if you choose, the keys are saved only in your browser.
- A meeting goes to the second provider only if you saved a key for it and the automatic switch is on; the conversation says so the first time it happens, with the company whose terms then apply.
- What you show the team (a camera photo, pictures you choose, stills the page takes from a recording) goes, with one message, only to the AI that answers it. A recording itself and its sound never leave your device. Nothing of it is saved in the browser, in the meeting, in the minutes or in an export, where only the fact that something was shown is kept; a picture is drawn again before it goes, which leaves behind what its file said about place and device; and the team is told never to comment on how anyone looks or to guess who anyone is. If what you show holds other people or their information, showing it is your responsibility. A video you record in the call has no sound; it stays in the page's memory until you empty the tray or leave the call, and only the stills you were shown leave.
- A reaction goes, as one line, only with your next message to the teammates who answer it. It is never saved.
- A message that starts with "=" is worked out in your browser and goes to no AI. It stays in the conversation, so the team reads the result with your next message.
- No analytics, no advertising, no cookies, no fonts or scripts from other sites, and no server of ours.
- Dictation and device voices come from your browser or operating system, which may process audio on their own servers. "Record a video" starts dictation with the recording where your browser offers it; the words are held in the message box until the stills are ready.
- In the app, "About, privacy and terms" has the full text, a download of everything saved and a delete of everything.

## Security

- The page carries its own Content-Security-Policy: scripts are locked to the hash of the page's one script and the network to the two APIs above, with no outside frames, no workers and no form posts.
- It will not use an API key when it is embedded inside another site.
- It asks search engines not to index it (`noindex,nofollow`). Anyone with the link can still open it.
- **Shared storage.** Every project page under `joy0ne.github.io` shares one browser storage area. A key kept "On this device" can be read by anyone using that browser profile and by other pages served from the same address. Keep it "Until I close this tab" (the default) or "Only until I reload this page", create a key just for this page and set a monthly spend limit in the provider's console.
- `index.html` is a build output. Do not edit it by hand: the browser runs the script only while it matches the hash in the policy, so a changed script leaves a page that does nothing.
- To check that the page is the audited build: `sha256(index.html)` is `005d22d0e28e5cd1d1d3d23167a3c429b9c852a76a06f77ecdbd67f63ffe8cc7`.

## Limits

- The teammates are not people. Their faces are illustrations, their voices are synthetic and their words are written by AI models, which can be wrong. Check anything that matters.
- Medical, legal, financial, career, engineering, training and nutrition answers are analysis and education, not advice from a licensed professional.
- "Elon" is a fictional archetype of first-principles engineering. It is not Elon Musk, does not speak for him and is not endorsed by him.
- The line "In the tradition of" names people of the past whose work a field builds on; the teammates are not those people and do not speak for them.
- A specialist added by an upgrade was written by an AI during a meeting and has not been audited like the built-in ones.
- The page computes what is written. Whether the formula is the right one for the question is still a judgement: the teammate's, and yours. A number a teammate gives without a calculation is an estimate.
- A calculation that is written again costs one more call, on the quick model, of a few hundred tokens on your key. A value with more than one reading (rpm, a currency, a word after a count) is not computed.
- REAL AI Intelligence is a way of asking, not another AI. It does not know what nobody knows, a conjecture is an idea to test and not a finding, and its replies are slower and cost more on your key. New visitors start in it; AI Intelligence is one tap away in the lobby.
- With the camera on, every teammate who answers a message also receives its photo: on Claude that is about 640 more input tokens per reply, on your key. What you show from a recording or as pictures costs up to 1,600 tokens a picture and 6,400 a reply; the page says how much before you send.
- The team sees stills, not motion, and never hears a recording. A long recording is seen coarsely (96 places at most). With 16 stills of a large screen, small text can be misread: 8 or 4 show it larger. A recording in a format your browser does not play (HEVC in some browsers) is refused with a message.
- A video recorded in the call is held in memory, about 56 MB for three minutes, and stops by itself at three minutes. With "Send automatically when I pause speaking" on (the default), a recording you narrated goes about two seconds after its stills appear; to look at the stills first, type instead of talking, or turn that switch off. Recording was run in Chromium and Firefox; what Safari records was not tried.
- Direct answers, knowledge in full and a team that says when it sees nothing are instructions to an AI model. A model can still answer at length, ask, hold back or claim to see. What a real model does with them was not measured.
- A limit is shown only as the provider reports it. Whether your browser may read how much is left in the current window depends on the provider; when it may not, the page says so.
- A tool for adults at work and study. It is not directed to children.

## Checks

On 2026-12-30 this build passed nine consecutive clean rounds of its audit pipeline, seven audit prompts per round: 2,880 scripted user journeys, 47.4 million fuzz checks and 40,779 deterministic checks, with 18 performance runs inside their budgets (on a shared machine a time is judged on its fastest sample), in headless Chromium, with the main flows also on WebKit and Firefox in every round. Three earlier rounds of this same build stopped on faults of the test kit itself (a name used twice in the tests, a press that landed on a notice sliding over a button, and a stand-in for a slow browser that kept the frame of another moment); each was corrected and the count began again, and the page was not changed. In those tests the provider APIs are simulated; no test spends a real key. The reading of recordings was tried with a real model at 6.9.0, in 19 calls on a private page running the same reader: text of 14 px on a recorded screen was quoted exactly at one and two stills to a picture, and with errors of single characters at four. What 6.10 added was not measured with a real model.

## Not in this repository

The source, the tests, the Claude Code agent pack and the chat skill.

## Names and marks

Independent project, not affiliated with, sponsored or endorsed by Anthropic, Google or IBM. Claude is a trademark of Anthropic. Gemini is a trademark of Google LLC. IBM, IBM Z, z/OS, Db2, CICS, IMS and Redbooks are trademarks of IBM. Other names belong to their owners. The Cortex Ville roles work from that company's public pages and profiles and from what you tell them; they are not a product or a statement of Cortex Ville.

Questions or removal requests: open an issue in this repository.

© 2026 joyLab. No license has been chosen yet.
