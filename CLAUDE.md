# Daily News Brief: instructions for Claude

## Where this project is worked on
- Only on the MacBook Air (or in a cloud session started from claude.ai/code). It is not checked out on the other MacBook anymore.
- GitHub (`flaviocaduff/daily_news_claude`, branch `main`) is the source of truth. The daily build always uses `main` on GitHub.

## Always push
- Every change is committed and pushed before a session ends. Nothing is left only on the local disk.
- Work on a branch is pushed too. When a change is finished and tested, merge it into `main` and push (ask first if the user has not approved the merge).
- Before saying "done", check that `git status` is clean and `git log origin/main..HEAD` is empty.

## How the daily run works
- At 06:30 Zurich, the Claude cloud routine `trig_01Bz7v24esyFoVRdGBahrbu4` (claude.ai/code/routines) pushes an empty commit to `claude/brief-YYYY-MM-DD`. That push starts `.github/workflows/daily-brief.yml`, which builds, publishes to GitHub Pages and sends the ntfy push (priority high). The workflow deletes the branch afterwards.
- Any branch named `claude/brief-*` starts a build, so never use that name for feature branches. `claude/brief-test-*` forces a full test build.
- To test end to end: run the routine by hand (Run now) outside 06:20–08:59 Zurich.
- GitHub's own cron in the workflow is only a late backup. If the routine fails (for example usage limit reached), start a build with `gh workflow run daily-brief.yml -R flaviocaduff/daily_news_claude`.
- Nothing runs on any Mac. Don't add a launchd job or other local scheduler.
