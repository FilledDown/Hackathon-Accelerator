<p align="center">
  <img src="docs/images/banner.png" alt="hackathon-accelerator" width="100%">
</p>

# hackathon-accelerator

A Claude Code plugin that works like a whole hackathon team. You give it the event link and it reads the rules, works out what the judges score, helps you pick an idea, plans it, builds it with you, polishes the UI, tests the demo, writes the Devpost and pitch, then runs a fake judging panel on your real repo before you submit.

It's one orchestrator skill plus 43 agents that share project files and argue with each other. You don't call the agents yourself. Ask a quick question and you get a quick answer; ask it to plan or build and it pulls in the agents that job needs. Game jams work too (Roblox, Godot, Unity, Unreal).

```
/plugin marketplace add FilledDown/hackathon-accelerator
/plugin install hackathon-accelerator@hackathon-accelerator
```

Restart Claude Code afterwards. You need Python 3.9+ for the helper scripts (standard library only, nothing to pip install).

## Using it

Make a folder for the project, open Claude Code in it, and start it with the event page:

```
/hackathon-accelerator https://polarhacks.devpost.com
```

Or just talk to it: "I'm doing PolarHacks this weekend with two friends, help me plan" works the same. It asks for the deadline, team size and what everyone's good at, sets up a few memory files, and starts researching. After that every message gets routed on its own.

Some things people actually type:

```
We have 36 hours, 3 people, React and Python. What should we build?
I already have an idea: a piano practice app that flags rushed bars. Score it.
Why is /api/score returning a 500?
Polish the UI on the demo path
Write a 3 minute pitch and the questions judges will ask
Make the demo video
Simulate judging
```

The full command is `/hackathon-accelerator:hackathon-accelerator`. Say "install the hackathon-accelerator shortcut" (or run `python tools/install_shortcut.py`) to get plain `/hackathon-accelerator` and `/hackathon-team`.

To work on the plugin itself, clone it and run `claude --plugin-dir /path/to/hackathon-accelerator` from a test project.

## What it does along the way

It goes through eight phases, but you can jump in anywhere. If you already have an idea and half an app, say so.

1. Recon: rules, rubric, deadline, prizes and past winners go into `HACKATHON_BRIEF.md` with sources. Anything it couldn't confirm is marked `[UNVERIFIED]`.
2. Ideas: 3 to 5 different concepts, each checked by an originality critic and a feasibility estimate, scored against the real rubric weights. You pick.
3. Spec: one core user journey plus one standout feature. Scope freezes here, and it keeps at least 20% of the time for polish and the pitch.
4. Build: builder agents take separate files in parallel, and a coding assistant is around the whole time. Features only count as VERIFIED in `PROGRESS.md` after they actually ran.
5. Design: a UI skill with 10 style directions taken from products like Linear, Stripe, Notion and Teenage Engineering, component animations, and licensed photos with credits.
6. QA: the demo has to run three times in a row from a cold start, and no secrets in the repo.
7. Pitch: Devpost, a pitch timed to your slot, a deck (in Canva if it's connected, HTML otherwise), a recorded ~30 second demo video and a list of judge questions with answers.
8. Judging: 3 or 4 simulated judges score the repo against the rubric and hand you a fix list.

<p align="center"><img src="docs/images/phases.png" alt="the 8 phases" width="100%"></p>

The coding assistant will push back when you ask for something that'll hurt you late in the event. Ask for real-time multiplayer with 9 hours left and it'll tell you it's past the feature freeze, roughly how long it'd take, and offer a cheaper fake for the demo. You still decide.

Before you submit, `validate_submission.py` checks your Devpost against `PROGRESS.md`. A planned feature written up as if it works, a leaked API key, a leftover TODO or a `<link>` placeholder all fail the check.

## The demo video and deck

The `demo-video-producer` agent writes the script and a shot list, then:

```
python skills/hackathon-accelerator/scripts/demo_video.py .
```

drives your actual running app with a cursor, and edits it with a hook card, captions, a push-in on the best moment, crossfades and a music bed. You get a 1080p `submission/demo.mp4`. It needs Node, ffmpeg and Chrome or Edge.

<p align="center"><img src="docs/images/demo.gif" alt="a demo video made by demo_video.py" width="80%"></p>

Tell it your slot ("3 minutes with a live demo") and `time_plan.py` budgets every part in seconds. The demo gets at least half and starts before the 40 second mark. `deck_audit.py` catches empty slides, walls of text and stretched images.

To build decks in Canva, add Canva's server with `claude mcp add --transport http Canva https://mcp.canva.com/mcp` and sign in through `/mcp`.

## Game jams

Say it's a game jam, or name Ludum Dare, GMTK, Roblox, Godot, Unity or Unreal, and a game designer agent takes over: theme ideas scored for fun and scope, the core loop, the first 60 seconds of play, and a game feel checklist. It checks that your engine is hooked up to Claude Code first and tells you how if it isn't. The steps for each engine are in [`references/game-jam.md`](skills/hackathon-accelerator/references/game-jam.md).

## Project files

Everything the agents know lives in your project folder, so a new session picks up where the last one stopped:

```
HACKATHON_BRIEF.md       rules, deadline, criteria, prizes, all sourced
IDEA_SCORECARD.md        the ideas and their scores
PRODUCT_SPEC.md          problem, user, MVP, demo scenario
ARCHITECTURE.md          stack, interfaces, demo mode
BUILD_PLAN.md            tasks, who owns which files, the cut list
PROGRESS.md              what works, what's faked, what's left
DECISION_LOG.md          big decisions and why
submission/              Devpost, pitch, demo script, slides, checklist
```

`brain.py` keeps a ~2,000 token map of the code in `.hackathon/brain/BRAIN.md`, so agents read that instead of crawling the repo every session. `/hackathon-accelerator:team` shows the roster and which agent did what in this project.

All 43 agents are in [`agents/`](agents/) and the helper scripts are in `skills/hackathon-accelerator/scripts/`. Claude runs the scripts for you, but they work fine by hand.

## Limits

Subagents can't start other subagents, so only your main session hands out work. Requirement extraction is pattern matching, so check it against the official rules (the rules-auditor agent does). Pages that need JavaScript to render need Firecrawl, a browser tool or a saved copy. The claim check matches feature names, so a reworded description of a planned feature can slip past it. And it won't win for you. Check your event's rules on AI tools too; some want it disclosed.

## Updating

```
/plugin marketplace update hackathon-accelerator
/plugin update hackathon-accelerator@hackathon-accelerator
```

If a new command doesn't show up, uninstall, remove the marketplace and add it again. Changes are in [CHANGELOG.md](CHANGELOG.md).

## Tests

```
python skills/hackathon-accelerator/scripts/tests/validate_system.py
python -m unittest discover -s skills/hackathon-accelerator/scripts/tests
python -m unittest discover -s skills/hackathon-ui/scripts/tests
claude plugin validate .
```

GitHub Actions runs these on Windows, macOS and Linux. MIT licensed.
