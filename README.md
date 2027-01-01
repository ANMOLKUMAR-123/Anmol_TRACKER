# Ascent

[Open the live tracker](https://anmolkumar-123.github.io/Anmol_TRACKER/)

Ascent is a personal planner and growth journal for 2027. Pick up to three high-impact priorities each day, track everyday habits, and review which actions made the biggest difference.

## Your first week

1. **Set a goal.** In Goals, choose a measurable outcome, a deadline, and a next step. Update the count as you make progress.
2. **Plan your day.** In Today, edit the starter tasks and habits. Give your most important work an 80/20 priority slot. Put everything else under Other tasks.
3. **Check in.** Mark tasks and habits complete. Use Daily check-in to record sleep, water, focus time, mood, exercise, spending, and more.
4. **Reflect at night.** Write down a win, a lesson, and what matters tomorrow. In Planner, copy unfinished tasks to tomorrow if they still matter.
5. **Review the week.** Open Insights, select 7 days, and write an 80/20 review. Decide what to repeat, drop, or delegate.

Daily progress counts each task and habit equally. Check-in metrics and journal entries do not affect the percentage.

## Growth logs

| Area | What to record |
| --- | --- |
| Learning | Study time, AI and LLM topics, fine-tuning experiments, document ontology, and review dates |
| Communication | A timed 90-second speaking drill, presentations, interviews, and feedback |
| Networking | Conversations, introductions, and follow-up dates |
| Career & projects | Work outcomes, portfolio milestones, applications, and startup experiments |
| Life & sports | Matches watched or played, health, household tasks, finances, relationships, and travel |

Active follow-ups appear on Today when due. Insights summarizes the 7, 30, or 365 days ending on the selected date.

## Data and backups

The website and source code are public. The app stores your entries in localStorage in the current browser profile. It does not send them to GitHub or sync them across devices. Anyone using the same browser profile can access them.

- Use **Settings → Export JSON** weekly and before clearing browser data. Keep the file private and out of this repository.
- To move devices, open the live tracker on the new device and use **Settings → Restore a backup**. Restoring replaces all current records. Export those first if you want to keep them.
- A local copy and the live website use separate storage. Private browsing can discard records when the session ends.

## Run locally

The app is a single index.html file with inline CSS and JavaScript. No package installation, API keys, or build step are required.

```sh
git clone https://github.com/ANMOLKUMAR-123/Anmol_TRACKER.git
cd Anmol_TRACKER
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://127.0.0.1:8000/) and use Ctrl+C to stop the server.

## Deployment

GitHub Pages publishes the root of the main branch. To deploy an update, test index.html locally, commit the changes, and push to main. Check [GitHub Actions](https://github.com/ANMOLKUMAR-123/Anmol_TRACKER/actions) for deployment status.
