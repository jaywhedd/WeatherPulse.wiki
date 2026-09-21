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