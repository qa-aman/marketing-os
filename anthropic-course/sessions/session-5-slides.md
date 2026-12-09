# Session 5 slides - Bigger outputs and automation

Detailed slide spec. Each slide has its on-screen content and speaker notes. This is the source of truth: the HTML deck (`session-5.html`) is generated from it. One idea per slide.

Palette: botanical green `#2F6B4F`, cream `#F7F4EC`, terracotta `#C56B47`, ink `#1F2A24`.

---

## Slide 1 - Title

**On screen:**
- Bigger outputs and automation
- Session 5 of 6 - Cowork for the team
- Build things that keep working: dashboards that rebuild, jobs that run themselves.

**Notes:** Welcome them back. Session 5 of 6. Today they stop making one-off things and start building outputs that keep working - dashboards that rebuild themselves and jobs that run without anyone pressing a button.

---

## Slide 2 - Recap and promise

**On screen:**
- Kicker: So far and today's promise
- So far you make one thing at a time. Today you build outputs that stay alive.
- Sub: One prompt, one file, done. Today: one prompt, and Cowork keeps it current.
- Right panel "Build once, keeps working" showing: a Verdal AI-search dashboard and a weekly competitor digest scheduled every Sunday.

**Notes:** Anchor them in where they have come from. Sessions 1 through 4 covered single tasks: one brief, one draft, one report. Today the output stays alive. The promise: by the end they will have a dashboard and a scheduled job running for Verdal.

---

## Slide 3 - Agenda

**On screen (3 items):**
1. Artifacts - dashboards Cowork builds and rebuilds
2. Scheduled tasks - recurring jobs that run on their own
3. Parallel and research workflows - Cowork works on several things at once

Right panel: matching short list of the three things they will build in the lab.

**Notes:** Three topics today. Keep pace: 20 minutes of teaching, demo, then the lab. The agenda on the right matches what they will actually do in the lab.

---

## Slide 4 - Artifacts

**On screen:**
- Kicker: Artifacts
- An artifact is a dashboard Cowork builds for you.
- Sub: Build it once. For new data, re-run the task that built it, or schedule that task so it rebuilds itself.
- Right panel "Verdal AI-search visibility dashboard": bar chart of three keyword opportunities (indoor plant care guide 78, repot monstera 61, plant watering schedule 54), last updated timestamp.

**Notes:** Artifacts are the biggest shift in how they think about Cowork output. A static file is done when it is written. Since 19-08-2026 Cowork makes standard artifacts: an interactive page you open and use. An artifact is not a live feed. To get new data, re-run the task that built it, or schedule that task so it rebuilds on its own. Older live artifacts still open but cannot be edited in place. Walk them through the Verdal example on the right.

---

## Slide 5 - How to build an artifact

**On screen (3 steps):**
1. Describe the dashboard you want and what it should show
2. Point it at the files or connectors that hold the data
3. To update it, re-run the task, or schedule the task so it rebuilds itself

Right panel "Tip - how it stays current": shows a prompt that builds the dashboard, then "Schedule it to rebuild every Sunday" for fresh data. Note: older live artifacts still open but cannot be edited in place.

**Notes:** Three steps. Stress step 3: an artifact is only as current as the last time its task ran. If they want new data, they re-run the task or schedule it. To update a dashboard, they do not edit it by hand.

---

## Slide 6 - Scheduled tasks

**On screen:**
- Kicker: Scheduled tasks
- Some jobs should run on their own.
- Sub: Set it once. Cowork runs it every week and saves the file to your folder.
- Right panel "New scheduled task" with fields: Name (Verdal weekly competitor digest), Folder (verdal-marketing/projects/, optional), Frequency (Every Sunday at 9am), Approval mode (Manual). The task also has a prompt and an optional model.

**Notes:** Some work should just happen. A weekly competitor digest, a monthly content brief - these are repeatable and predictable. Set the task once, Cowork runs it on the schedule you pick. Show the mock form on the right and talk through each field: task name, prompt, approval mode, frequency (hourly, daily, weekly, weekdays or manual), an optional model, and an optional folder. To create one, open the Scheduled page in the sidebar, choose New task, then Create with Claude or Set up manually. You can also type /schedule. Tasks are paused or resumed; there is no status field. Tasks run remotely even with the laptop asleep, unless a local folder is selected with "Require this computer". Then they run only while the computer is awake and Claude Desktop is open.

---

## Slide 7 - What to automate

**On screen:**
- Kicker: What to automate
- Recurring, predictable, data-driven work is what scheduling is built for.
- Sub: If you could write the same prompt every Monday, automate it.
- Right panel "Good candidates to automate": weekly content brief (every Monday 8am), weekly competitor digest (every Sunday 9am), monthly performance report (first Monday of month), monthly newsletter draft (last Friday of month).
- Footer note: Leave creative strategy, positioning, and one-off work for prompted sessions.

**Notes:** Give them a mental model for what is worth scheduling. Repeatable, time-boxed, data-driven work. Not creative strategy, not one-off briefs. The list on the right is the cheat sheet they take back to their desks.

---

## Slide 8 - Parallel and research workflows

**On screen:**
- Kicker: Parallel and research workflows
- For big jobs, Cowork spins helpers to work on several things at once.
- Sub: Tell it to research multiple targets and it runs them in parallel, then merges the findings.
- Right panel "Verdal competitor research - running now": task list showing Helper 1 (The Sill, done), Helper 2 (Bloomscape, done), Helper 3 (Leon and George, in progress), Merge findings (pending).

**Notes:** For large research tasks, Cowork can spin up parallel helpers: one scans The Sill, one scans Bloomscape, one scans Leon and George, then they merge the findings. You get three reports worth of research in the time of one.

---

## Slide 9 - The control center

**On screen:**
- Kicker: The control center
- Scheduled tasks plus artifacts equals a marketing control center that updates itself.
- Sub: You set it up once. From then on, you just open it.
- Right panel "How it connects": Sunday 9am scheduled task runs -> data written to projects/weekly-digest.md and the dashboard rebuilt -> you open the dashboard Monday morning -> it shows fresh data.

**Notes:** This is the payoff idea for the session. The scheduled task fills the data and rebuilds the dashboard. You just open it on Monday morning. Let this land before moving to the demo.

---

## Slide 10 - Live demo

**On screen:**
- Kicker: Live demo - watch this
- Build a Verdal dashboard, then schedule a weekly digest.
- Code block prompt: "Load verdal-marketing/. Build an artifact dashboard showing this week's keyword opportunities and competitor activity for Verdal. Then schedule a weekly competitor digest every Sunday at 9am, saved to projects/weekly-digest.md, that rebuilds the dashboard."
- Pill: It rebuilds itself
- Right panel "What comes back": artifact dashboard created, dashboard shows keyword bars and competitor summary, scheduled task set every Sunday 9am, projects/weekly-digest.md will appear each week.

**Notes:** Switch to Cowork. Paste the prompt, narrate what Cowork does: it builds the artifact first, shows you the dashboard, then sets up the scheduled task. Re-run the task to show the dashboard update. Key line: one prompt, and Cowork runs this every week from here on.

---

## Slide 11 - Your turn

**On screen:**
- Kicker: Your turn - 45 minutes
- Build an artifact, set a schedule.
- Steps: 1 Build a simple Verdal artifact - keyword tracker or content calendar. 2 Re-run the task to see it update. 3 Create one scheduled task that runs weekly.
- Right code block starter prompt: Load verdal-marketing/context/. Build an artifact that tracks Verdal's top 5 keyword opportunities this week and flags any new content from The Sill or Bloomscape. Then schedule this same research task to run every Monday at 8am, saving a summary to projects/weekly-brief.md.
- Footer: On a shared login? Follow along while the volunteer drives, then set this up at your desk as homework.

**Notes:** Attendees work for 45 minutes. Circulate. Two blockers to watch: expecting the artifact to update on its own instead of re-running or scheduling the task, and not finding the Scheduled page in the sidebar.

---

## Slide 12 - Debrief

**On screen (3 questions):**
- What will you put on a dashboard for your own brand?
- What weekly job would save you the most time if it ran itself?
- What surprised you when the dashboard updated?

**Notes:** Let a few people answer each question. The goal is to surface what clicked and what did not. The update question often leads to the best discussion: people realize they have been re-running prompts manually every week for things Cowork could own.

---

## Slide 13 - Next session and homework

**On screen:**
- Kicker: Next session and homework
- Next: safety, sharing, and next steps - the final session.
- Sub: How to use Cowork with a team, what to share, and where the guardrails are.
- Right code block homework: Pick one recurring task for your own brand. Schedule it in Cowork to run weekly. Let it run once, open the output, and bring it to Session 6 to share.

**Notes:** One session left. Safety, sharing, and next steps is about how to use Cowork with a team, what to share, and where the guardrails are. Homework is one scheduled task - their choice of cadence and topic - to bed in the habit before the final session.

---

## Slide 14 - Thank you

**On screen:**
- Thank you
- See you in the final session.
- Session 6: Safety, sharing, and next steps.

**Notes:** Close. One session left. Build the anticipation for the final wrap on safety and sharing.
