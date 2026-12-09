# Lesson 5 - Artifacts

> Use case 5 of 8 · ~20 min · Builds on Lesson 4

## What you'll build

An AI-search-visibility dashboard artifact for Verdal, built from connected analytics tools to surface weekly priorities, keyword opportunities, and emerging niche queries, all in brand colors with one-click CSV and PDF export. You regenerate it each week by re-running the task.

## Why it matters

Most AI output is a static block of text. You get it, you use it, it goes stale. An artifact is different: it is a persistent, interactive page that Claude builds from your connected data sources. You build it once, and when you want updated numbers you re-run the same task (or schedule it, see Lesson 8) and Claude regenerates the artifact with fresh data, with no need to re-enter any context.

For metrics you want to watch week over week, like SEO rankings or keyword gaps, this is the difference between a one-time report and a reusable tool.

Note: in Cowork, live artifacts were replaced by standard artifacts on 19-08-2026. Artifacts made before 19-08-2026 are legacy live artifacts: you can still view and share them, but you cannot edit them in place. To change one, republish it via Share.

## Connect this first

An artifact is only as useful as the data behind it. Before you build, connect at least one analytics source:

- **Google Search Console** (free, if your site is verified)
- **Ahrefs** (optional, needs a plan, for richer keyword data)

Connection steps and tips are in [connectors-setup.md](../connectors-setup.md#module-1-tools). Connect your source, confirm it under Customize > Connectors, then continue. No connector means no live data to show.

## Step by step

1. **Enable the required capability.** Go to Settings > Capabilities and turn on "Create and edit files" (formerly "Cloud code execution and file creation"). That is the only toggle you need. "Artifacts that use Claude" (formerly "AI-powered artifacts") only matters for legacy artifacts.

2. **Connect your analytics tools first.** An artifact is only as useful as the data behind it. Before building, connect the tools you want it to pull from. For Verdal's AI-search-visibility dashboard, connect Ahrefs and Google Search Console. Do this in Customize > Connectors. Without a live connector, Claude has no data source and will produce a placeholder.

3. **Load the project folder.** Open Claude and load the `verdal-marketing/` folder. This gives Claude access to brand context, templates, and existing projects so the dashboard reflects Verdal's actual positioning and colors.

4. **Ask for an artifact in your prompt.** Say plainly that you want an artifact (a dashboard page), and say what data it should use. No special phrase is needed. See the prompt section below for the wording to use.

5. **Iterate if the first version is incomplete.** If data is missing on the first version, for example if a section shows no results or a connector has not fully synced, do not start over. Simply tell Claude what is missing and ask it to fix that section. Artifacts are designed to be built in a few passes.

6. **Save the task that builds it.** Once you are happy with the result, keep the prompt that produced it (or save it as a skill, see Lesson 6) so you can run it again.

7. **Regenerate anytime.** To update the numbers, re-run the task, or schedule it in Lesson 8 so Claude rebuilds the artifact from your connected tools on a set day.

## The prompt

```
I have loaded the verdal-marketing/ project folder. Using the connected Ahrefs and Google Search Console data sources, build an artifact: an AI search visibility radar for Verdal.

The artifact should have three sections:
1. Weekly priority brief - where the site is losing clicks this week and where to focus effort
2. Keyword opportunities - sortable table of long-tail keywords Verdal ranks for between positions 5 and 20, with search volume and difficulty
3. New niche queries - emerging searches in indoor plant care that Verdal does not yet rank for

Use Verdal's brand colors: deep botanical green as the primary, with cream and terracotta accents. Include one-click export buttons for CSV and PDF.

Keep the structure the same each time so I can re-run this task every week and get an updated version.
```

## What good looks like

- Brand-colored page in botanical green, cream, and terracotta that matches Verdal's visual identity
- Weekly priority summary at the top, written as a plain-language brief, not raw data
- Sortable keyword opportunities table with search volume, keyword difficulty, and current ranking position
- New niche queries section showing searches Verdal is not yet capturing
- One-click CSV and PDF export available on each section
- A saved prompt you can re-run each week
- Re-running the task pulls updated data from Ahrefs and Google Search Console into a fresh version of the artifact

## Your turn

**Exercise 1 - Verdal scenario.** Pick a second metric set relevant to Verdal, for example email performance (open rate, click rate, unsubscribe trend) or Instagram engagement. Connect the relevant tool (Klaviyo, later, or Meta), then build a second artifact for that channel. Practice iterating: if the first version is incomplete, prompt Claude to fix one specific section before moving on.

**Exercise 2 - Your brand.** Repeat the same process for your own brand. Identify one set of metrics you check manually every week, connect the tool that holds that data, and build an artifact for it. Re-run it weekly for two weeks before deciding whether to refine it.

## Common mistakes

- Expecting the artifact to refresh itself - it does not. Re-run or schedule the task that regenerates it
- Skipping the "Create and edit files" toggle - Claude cannot create the artifact without it
- Running the prompt before connecting a data source - Claude will build the structure but fill it with placeholder text because there is no live data to pull
- Giving up after the first version - artifacts rarely look perfect on the first pass; one or two follow-up prompts to fix a missing section or adjust the layout is normal and expected

## What you just learned

You built a dashboard artifact from a project folder and a prompt you can re-run whenever you want fresh numbers. Next: [Lesson 6 - Skills and plugins](06-skills-and-plugins.md), where you package a repeatable workflow into a one-click reusable skill.
