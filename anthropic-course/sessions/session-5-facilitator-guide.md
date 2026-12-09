# Session 5 facilitator guide - Bigger outputs and automation

**Length:** 2 hours. **Audience:** non-technical marketers. **Example:** Verdal. **You need:** the Verdal folder on the demo machine, Cowork installed and signed in, this guide, and the slides.

Goal for the room: by the end, every attendee has an artifact dashboard showing Verdal data and at least one scheduled task set to run weekly. They leave understanding that Cowork can maintain outputs without anyone re-prompting.

Capabilities covered: artifacts, scheduled tasks, parallel and research workflows, combining scheduled tasks with artifacts as a marketing control center.

---

## Run of show

| Segment | Time | Slide |
|---|---|---|
| Recap and promise | 0:00 - 0:05 | 1-2 |
| Teach: artifacts, scheduled tasks, parallel workflows | 0:05 - 0:30 | 3-9 |
| Demo: Verdal dashboard and scheduled digest | 0:30 - 0:55 | 10 |
| Break | 0:55 - 1:00 | - |
| Lab: build an artifact, set a schedule | 1:00 - 1:45 | 11 |
| Debrief and Q&A | 1:45 - 1:55 | 12 |
| Preview and homework | 1:55 - 2:00 | 13-14 |

---

## 0:00 - 0:05  Recap and promise

Say: "Sessions 1 through 4 you made one thing at a time - a brief, a draft, a report. Each one was useful but it was done the moment it was finished. Today is different. Today you build outputs that stay alive."

Name the two things they will leave with: an artifact dashboard that shows Verdal keyword and competitor data, and a scheduled task that refills that data and rebuilds the dashboard every week without them asking.

Set the expectation: the teaching section is short and practical. The demo shows both features in one prompt. The lab is where they build it.

---

## 0:05 - 0:30  Teach - artifacts, scheduled tasks, parallel workflows

Keep this plain and tight. Cover in order:

**Artifacts.**
Since 19-08-2026 Cowork makes standard artifacts (https://claude.com/changelog/cowork-artifacts-replace-live-artifacts): a dashboard Cowork builds and you open and use. It is not a live feed. To get new data, re-run the task that built it, or schedule that task so it rebuilds on its own. Older live artifacts still open but cannot be edited in place.

Walk through the Verdal example: a dashboard showing this week's keyword opportunities (indoor plant care guide, repot monstera, plant watering schedule) with a bar chart and a "last updated" timestamp. Ask: how often do you manually pull this kind of data? With a scheduled task behind the dashboard, you never re-prompt - you just open it.

**Scheduled tasks.**
Scheduled tasks are recurring jobs you configure once. Cowork runs them on the schedule you set and saves the output to your folder. Walk through the fields: task name, prompt, approval mode, frequency (hourly, daily, weekly, weekdays or manual), an optional model, and an optional folder. Create a task from the Scheduled page in the sidebar: New task, then Create with Claude or Set up manually. You can also type /schedule. Tasks are paused or resumed, so there is no status field. Tasks run remotely, even with the laptop asleep, unless you select a local folder with "Require this computer". Then they run only while the computer is awake and Claude Desktop is open. The Verdal example: a weekly competitor digest every Sunday at 9am, saved to projects/weekly-digest.md.

Clarify what is worth scheduling: repeatable, predictable, data-driven work - weekly content briefs, weekly competitor digests, monthly performance reports, monthly newsletter drafts. Not creative strategy or one-off work; those belong in prompted sessions.

**Parallel and research workflows.**
For big research tasks, use the phrase "research [targets] in parallel" in the prompt. Cowork spins helpers for each target and merges the findings. The Verdal example: one helper researches The Sill, one researches Bloomscape, one researches Leon and George, then they merge into a single digest. You get three competitive reports in the time of one.

**The control center idea.**
Connect all three. A scheduled task runs on Sunday morning and updates a file in your projects folder. The same task rebuilds the dashboard from that file. You open the dashboard on Monday morning and it is already current. Say: "That is a marketing control center that updates itself. You set it up in one session and it runs from there."

---

## 0:30 - 0:55  Demo - Verdal dashboard and scheduled digest

**Lead with this:** the dashboard that rebuilds itself is the "build once, it stays" moment, open with it.

This is the headline demonstration. One prompt, two outcomes.

1. Open Cowork on the demo machine.
2. Load the verdal-marketing folder. Grant access if prompted.
3. Paste the demo prompt:

   > Load verdal-marketing/. Build an artifact dashboard showing this week's keyword opportunities and competitor activity for Verdal. Then schedule a weekly competitor digest every Sunday at 9am, saved to projects/weekly-digest.md, that rebuilds the dashboard.

4. Narrate as it runs: "It is building the artifact first - see it creating the keyword bars and the competitor section. Now it is setting up the scheduled task."
5. When the artifact appears, open it and show the keyword bars and the competitor section.
6. Re-run the task. Point out the "last updated" timestamp changing. Say: "Same dashboard, new data. I did not re-type anything."
7. Open the Scheduled page in the sidebar and show the Verdal weekly competitor digest entry - name, prompt, approval mode, frequency, folder.

Key line to say: "One prompt. A dashboard that rebuilds itself, and a job that runs every Sunday. The data fills itself in and the dashboard shows it. You just open it on Monday."

If the demo is slow, keep narrating the task loop. If the artifact fails to build, fall back to showing the scheduled task setup alone and explain the artifact separately using the slide. If both fail, switch to the backup recording.

---

## 0:55 - 1:00  Break

---

## 1:00 - 1:45  Lab - build an artifact, set a schedule

Attendees work on their own machines with their own copy of the Verdal folder.

The three steps:
1. Build a simple Verdal artifact - keyword tracker or content calendar. They use the starter prompt from slide 11 or write their own.
2. Re-run the task. Confirm the timestamp updates.
3. Create one scheduled task from the Scheduled page. Their choice of name and frequency, but save to projects/.

Starter prompt (also on slide 11):

> Load verdal-marketing/context/. Build an artifact that tracks Verdal's top 5 keyword opportunities this week and flags any new content from The Sill or Bloomscape. Then schedule this same research task to run every Monday at 8am, saving a summary to projects/weekly-brief.md.

Pick one dashboard to build, so everyone's output is different:
(a) a keyword-opportunities radar from data/keyword-opportunities.csv
(b) a competitor-engagement dashboard from data/competitor-posts.csv
(c) a channel-performance snapshot from data/last-month-metrics.csv
Then schedule one weekly job.

Login note: attendees on a shared login follow along while the volunteer drives and complete the task as homework. Confirm this before the session.

**Common blockers to watch for:**

- Expecting the artifact to update on its own. Fix: re-run the task, or schedule it so it rebuilds.
- Cannot find where to schedule a task. Fix: open the Scheduled page in the sidebar and choose New task, or type /schedule.
- An older live artifact opens but will not edit. Fix: older live artifacts cannot be edited in place, so ask Cowork to build a new artifact.
- Scheduled task not showing in the panel - sometimes a page refresh is needed. Fix: close and reopen the project in Cowork.

Circulate every 8-10 minutes. Ask: "Can you open your dashboard? Can you see your task on the Scheduled page?" Those two questions surface most issues quickly.

---

## 1:45 - 1:55  Debrief and Q&A

Showcase and vote (about 2 minutes): ask 2 or 3 volunteers to share their screen, put their output up, and let the room vote or clap for the favorite. Name a table favorite. This turns solo lab work into a shared moment, and it is where the energy is.

Ask three questions. Let a few people answer each.

1. What will you put on a dashboard for your own brand?
2. What weekly job would save you the most time if it ran itself?
3. What surprised you when the dashboard updated?

The third question tends to generate the best conversation. Many people expect they will have to re-prompt every time they want new data. When they see the same dashboard update from a re-run, the value clicks. If no one answers, prompt with: "Did you expect to have to re-type the prompt each week?"

Take 3-4 minutes for open questions before moving on.

---

## 1:55 - 2:00  Preview and homework

Preview Session 6: "The final session covers safety, sharing, and next steps - how to use Cowork with a team, what is safe to share, and where the guardrails are."

Homework: pick one recurring task for their own brand, schedule it in Cowork to run weekly, let it run once, open the output, and bring it to Session 6 to share. Keep it simple - a weekly content brief or a weekly competitor check is enough.

Cowork MVP: give a quick shout-out to the best output of the session, or to anyone who used Cowork for something real outside the lab. Keep a running MVP across the six sessions if the room enjoys it.

---

## Knowledge check (send 1-2 days after the session)

- Q: How do you get new data into an artifact dashboard? A: Re-run the task that built it, or schedule that task so it rebuilds on its own.
- Q: What defines a scheduled task? A: A task name, a prompt, an approval mode and a frequency (hourly, daily, weekly, weekdays or manual), plus an optional model and an optional folder. There is no status field: tasks are paused or resumed.
- Q: What does asking Cowork to "research in parallel" do? A: It spins up separate helpers for each target and merges their findings into one result.

Send these by message or a quick form 1-2 days after the session. Retrieval a day or two later is what makes it stick.

---

## Facilitator prep checklist

- [ ] Cowork installed and signed in on the demo machine
- [ ] Scheduled page in the sidebar opens and New task works
- [ ] Verdal folder present and openable
- [ ] Demo prompt tested end to end this morning - artifact builds, scheduled task appears
- [ ] Re-run flow tested: the dashboard updates after the task re-runs
- [ ] Create with Claude, Set up manually and /schedule confirmed in current Cowork version
- [ ] Slides open
- [ ] Backup recording ready in case the live demo fails
- [ ] Confirmed who is on individual vs common logins
- [ ] FAQ sheet printed or shared in the room chat
