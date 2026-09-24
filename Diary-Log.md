## Log 1 18/09/2026
- First day of project began to brain storm what i should base the data on.
  - decided to use an weather api(open-meteo api) and use ProgeSQL 
  - called it weatherpulse because its cute.
  - began created my documents on my wiki and wiki.md(maybe wont keep could be overkill)
  - decided to keep the project simplistic for time reasons.
  - on vscode i made a repo source route structure and updated the readme with it, also added the wtc verification.
  - gonna add my requirements txt aswell today since began building it from home.
  - Created mirobaord to see wider stretch of my [[Planning]]
## Log 2 21/09/2026
- fixed the annoying nested folder thing, repo structure is clean now 
- trimmed requirements.txt down, don't need alll the extra fluff (no docker, no makefile, keeping it simple)
- had a mini security check-in with myself, made sure .env is gitignored and no sneaky hardcoded passwords
- decided against python-dotenv, just using os.getenv, one less thing to worry about
- python + venv drama on windows, but got it sorted
- installed postgres, psql wasn't in PATH but fixed that too
- finished schema.sql!! 4 tables: dim_city, raw_weather, fact_weather, weather_alert - feeling good about the design
- finished cities.yaml too, tracking 5 SA cities + set my alert thresholds
- locked in my build order so future me doesn't get lost: schema -> config -> load.py -> extract.py -> transform.py -> alerts.py -> scheduler.py
- next up: actually writing load.py, the schema + config are just sitting pretty waiting to be used

## Log 3 22/09/2026
- built out load.py today, this one's basically the backbone for everything else
- wrote get_connection() to pull creds from env vars, no more hardcoded passwords floating around
- made a generic upsert() helper so i'm not repeating the same INSERT...ON CONFLICT logic five times
- wired up the specific helpers on top of it: upsert_city, insert_raw_weather, upsert_fact_weather, insert_alert, mark_raw_processed
- had claude double check it, all queries are parameterized so no sql injection worries
- feeling good, this was the "boring but necessary" file and it's done now
- next: extract.py, transform.py, alerts.py, scheduler.py, the fun part where things actually start running

## Log 4 23/09/2026
- big one today, stubbed out and implemented all four remaining core files
- extract.py: pulls cities from cities.yaml, hits open-meteo, dumps raw response into raw_weather. this was the "does it actually run" milestone
- transform.py: reads unprocessed raw_weather rows, parses out temp/humidity/wind/etc, maps weather codes to actual text conditions, writes to fact_weather
- alerts.py: checks fact_weather readings against my thresholds from the yaml, logs anything that trips extreme heat/cold/wind/rain
- scheduler.py: wires all three together, can run once or on a loop with apscheduler
- ran through it logically end to end: extract -> transform -> alerts, order matters since each one depends on the last
- committed each one separately with proper commit messages instead of one big dump
- next: actually run this thing against a real postgres db and see what breaks 
- also edited and added to my wiki, miro and taskboard ! project is almost on its final leg

## Log 5 24/09/2026
- Yay final sprint for the project now:
- spent today on docs instead of code for once, gotta make the project look as good as it actually is
- went back into WIKI.md and turned the diary section into this casual bullet style instead of the boring formal version, way more "me" and honestly easier to write lol
- finalized README.md — added clear steps for starting postgres, the exact --run-once command for demo mode, and a proper quick start section for anyone opening this cold
- found + fixed a small bug in load.py (id_column thing), small but glad i caught it before recording
- cleaned up analysis.ipynb so it's actually presentable now
- staged and committed everything: README.md, WIKI.md, .gitignore, load.py fix, the cleaned notebook
- feeling like the project is finally "demo ready" and not just "code exists" ready
- next: actually run through the full demo myself before filming, don't wanna find bugs on camera