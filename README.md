# Kitty6 Playability

The page at https://kitty-core.github.io: how close
[Kitty6](https://github.com/kitty-core/Kitty6) is to playable, from our own probe
runs (frame rate, frame times, RAM, paging). Plain HTML, CSS and d3; no build step.

## Refreshing the data

`data/probe-runs.csv` holds one row per saved probe run: each run's medians over
its last 45 s in the world. To refresh it, in a Kitty6 checkout:

    python tools/charts/site_csv.py -o path/to/this/repo/data/probe-runs.csv

(add the probes folder as the first argument if it isn't `%LOCALAPPDATA%\victory\probes`).
`site_csv.py` reuses `tools/charts/probe_table.py`, which prints the same table as
markdown. Columns:

    order,run,saved,world_s,fps,ms_p95,prep_ms,gpu_ms,private_mb,avail_ram_mb,sys_pages_in_per_s,vram_used_mb,focused

`saved` is `YYYY-MM-DDTHH:MM`; `focused` is the percent of those 45 s with the game
window in front (blank if not recorded). The footer date comes from the newest `saved`.

The issues table, tools and the "Open picture bugs" count are written by hand in
`index.html`.

The previous site is kept on the `old-site` branch.
