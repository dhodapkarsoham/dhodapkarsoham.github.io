---
layout: post
title: The night sky as a graph
tags: [Neo4j, Relate, Astronomy, Cypher]
description: "Stars, constellations and every confirmed exoplanet in one graph, queried live in your browser with Relate."
---

> **Work in progress.** The sky map and its live queries are ready to explore, and the steps for querying the graph with your own agent are tested. The writing around them is still being drafted and may change.

{% comment %}
TODO(intro): Why the sky is a graph: stars joined by stick figures, planets orbiting stars, discoveries tied to missions and methods. Mention that everything below runs in the browser.
{% endcomment %}

_Intro placeholder._

The whole graph lives in one file, `sky.rl`. An agent built it, any agent can query it, and the same graph, read out of that file, powers the map below for human readers, running in your browser with no server.

{% include sky-map.html %}

## The graph

{% include sky-model.html %}

{% comment %}
TODO: Walk through the model. Facts for reference:
     Nodes: Star (16,846), Planet (6,473), Constellation (88), Mission (73), Method (11).
     Relationships: (:Star)-[:IN]->(:Constellation), (:Star)-[:LINE_TO]->(:Star) for stick figures (743),
     (:Star)-[:NEAR {ly}]->(:Star) for stars within 100 ly that are <= 10 ly apart (11,688),
     (:Planet)-[:ORBITS]->(:Star), (:Planet)-[:FOUND_BY]->(:Mission), (:Planet)-[:DETECTED_VIA]->(:Method).
     Planet.features: normalized 5-d vector (radius, mass, period, equilibrium temperature, insolation).
{% endcomment %}

_Model placeholder._

The pipeline that builds the graph is on GitHub: [dhodapkarsoham/sky-graph](https://github.com/dhodapkarsoham/sky-graph).

## An agent built this graph

> **Draft.** Facts reconstructed from the Claude Code session transcript and the sky-graph repo. To be rewritten in my voice.

{% comment %}
Sources: Claude Code transcript for this project (2026-11-25, 11:40:32 to 12:06:36 PT) and sky-graph commit b56785c.
Timeline (PT): 11:40 prompt; 11:40:52 Relate CLI + skill installed; 11:42 data fetched; 11:46 agent asks about the
route gap, I answer 11:50; 11:54 first successful build of sky.rl; 12:04 verify.py; 12:05 run.sh end to end; 12:06 summary.
59 tool calls in that stretch (46 shell commands, 6 files written with Write).
The pipeline was committed later (12:35 PT) during the blog publishing work, together with export_web.py.
{% endcomment %}

I didn't write the pipeline behind this graph. I gave Claude Code one prompt: install [Relate](https://relatedb.ai) and its agent skill, combine three public datasets (HYG stars, NASA's confirmed planets, d3-celestial's constellation lines) into a single `sky.rl` file with the model above, give each planet a feature vector, prove it works with three queries, keep license notes for every dataset, and don't build a web page yet.

Twenty-six minutes later it had a working pipeline: four Python scripts (fetch, prepare, build, verify), a README, an attribution file and a 49 MB graph. Roughly 22 of those minutes were the agent working; the other 4 were it waiting on me.

**What it did on its own.** It read Relate's install script before running it, then installed the CLI and the Claude Code skill (`relate skill install --agent claude-code`) and read the skill's notes on vector search and the Python client. Then it wrote and ran the scripts, and fixed what broke along the way:

- The d3-celestial release tag it guessed (v0.7.35) didn't exist. It looked up the real one and pinned v0.7.32.
- Serpens came through as two constellations (head and tail). It merged them to get the expected 88.
- Loading missions hit a uniqueness constraint because some facility names repeat. It de-duplicated them.
- A nearby planet host, GJ 9066, showed up twice because it didn't cross-match to its HYG entry. It widened the match radius for nearby stars and re-checked.
- Writing the single-file bundle took two tries: a temporary name without `.rl` made a directory store, and `db.checkpoint` wasn't callable from Python, so it switched to `flush()` plus the CLI's `.checkpoint`. {% comment %}TODO: db.checkpoint was listed by SHOW PROCEDURES in the CLI but failed from Python. I don't know why; confirm with the Relate team before saying more.{% endcomment %}
- Its first route query, Relate's `SHORTEST` with a per-hop filter, got exponentially slower with each extra hop: 0.25 s at 6 hops, about 7 s at 8, and it timed out at 10. It worked that out by timing bounded variants, then moved the route search to Dijkstra in Python and used Cypher to confirm every hop.
- It also caught its own mistakes: a count of reachable stars that included the Sun, and a README line, written from memory, that listed Wolf 359 as reachable when it isn't.

**Where I stepped in.** Once. The 6 ly route I asked for doesn't exist in this data. With only naked-eye stars and planet hosts, the shortest possible longest jump was 13.6 ly. The agent stopped and asked, offering three options. I picked its recommendation: add every HYG star within 100 ly of the Sun and report both answers, so the strict query still returns no route but a relaxed route exists from 8.2 ly.

{% comment %}TODO: my take. Did I read every line? What would I have done differently by hand? How much did the skill matter?{% endcomment %}

Two pieces of the Cypher it wrote. The `NEAR` links, loaded in batches from Python ([build.py](https://github.com/dhodapkarsoham/sky-graph/blob/main/pipeline/build.py)):

```cypher
UNWIND $rows AS r
MATCH (a:Star {id: r.from}), (b:Star {id: r.to})
CREATE (a)-[:NEAR {ly: r.ly}]->(b)
```

And the check that explains why the strict route fails, listing every star you can reach from the Sun in jumps of 6 ly or less ([verify.py](https://github.com/dhodapkarsoham/sky-graph/blob/main/pipeline/verify.py)):

```cypher
MATCH (sun:Star {name: $from})
MATCH (sun)(()-[r:NEAR]-() WHERE r.ly <= $max){1,8}(x:Star)
WHERE x <> sun
RETURN count(DISTINCT x) AS reachable, max(x.dist_ly) AS farthest_from_sun_ly,
       collect(DISTINCT x.name) AS stars
```

## Query 1: a road trip to TRAPPIST-1

{% comment %}
TODO: Shortest route from the Sun to TRAPPIST-1 with jumps <= 6 ly.
     Result: no route; only 5 stars are reachable (Proxima Centauri, Rigil Kentaurus, Toliman, Barnard's Star, Ross 154).
     The smallest workable jump is 8.21 ly; at <= 8.5 ly the route is 19 jumps / 124.4 ly via Barnard's Star,
     Ross 154, Lacaille 8760, GJ 876 ... and detours out to ~56 ly. HYG misses many faint red dwarfs.
{% endcomment %}

_Query 1 placeholder._

```cypher
MATCH (sun:Star {name: 'Sun'}), (t:Star {name: 'TRAPPIST-1'})
MATCH p = SHORTEST 1 (sun)-[r:NEAR WHERE r.ly <= 6]-+(t)
RETURN [n IN nodes(p) | n.name] AS route
```

## Query 2: Earth-like planets you can point at

{% comment %}
TODO: Top 10 Earth-like planets whose host star is visible to the naked eye, with constellation.
     Result: tau Cet h and f (Cetus) lead, then HD 20794 e/d/f (82 Eridani). Similarity is euclidean distance
     on the feature vector, so it is a likeness score, not a habitability index.
{% endcomment %}

_Query 2 placeholder._

```cypher
MATCH (p:Planet)-[:ORBITS]->(s:Star {naked_eye: true})-[:IN]->(c:Constellation)
WHERE p.features IS NOT NULL
WITH p, s, c, vector.similarity.euclidean(p.features, $earth) AS similarity
RETURN p.name, s.name, c.name, similarity
ORDER BY similarity DESC LIMIT 10
```

## Query 3: where and how we found them

{% comment %}
TODO: Planet counts by constellation, and by discovery method per decade.
     Result: Cygnus 1,683 and Lyra 1,062 (Kepler field), Draco 319, Sagittarius 239 (microlensing toward the bulge).
     Transits dominate from the 2010s on (3,078 that decade).
{% endcomment %}

_Query 3 placeholder._

```cypher
MATCH (p:Planet)-[:ORBITS]->(:Star)-[:IN]->(c:Constellation)
RETURN c.name AS constellation, count(p) AS planets
ORDER BY planets DESC
```

```cypher
MATCH (p:Planet)-[:DETECTED_VIA]->(m:Method)
RETURN p.disc_decade AS decade, m.name AS method, count(p) AS planets
ORDER BY decade, planets DESC
```

## Bring your own agent

The map above answers three questions I picked. To ask your own, give the graph to your agent. Relate can serve `sky.rl` as an [MCP](https://modelcontextprotocol.io) server, so Claude (or any MCP client) can read the schema and run Cypher against it directly.

**1. Install Relate.**

macOS or Linux:

```sh
curl -sSfL https://relatedb.ai/install.sh | bash
```

Windows (PowerShell):

```powershell
irm https://relatedb.ai/install.ps1 | iex
```

The binary lands in `~/.local/bin/relate` on macOS and Linux, and `%LOCALAPPDATA%\Programs\relate\relate.exe` on Windows. Check it with `relate --version`. I tested with Relate 1.3.0.

**2. Build the graph yourself.** The pipeline fetches the three public datasets, builds `sky.rl` and checks it with the three queries above. It needs Python 3.9 or newer and takes a minute or two, most of it installing Python packages the first time.

```sh
git clone https://github.com/dhodapkarsoham/sky-graph.git
cd sky-graph
./run.sh
```

On Windows, `run.sh` needs WSL or Git Bash. Or run its steps directly in PowerShell (I haven't tested this on Windows):

```powershell
git clone https://github.com/dhodapkarsoham/sky-graph.git
cd sky-graph
py -m venv .venv
.venv\Scripts\pip install -r requirements.txt
foreach ($step in "fetch", "prepare", "build", "verify") { .venv\Scripts\python pipeline\$step.py }
```

You end up with `sky-graph/sky.rl`, about 49 MB. The star catalog and constellation lines are pinned to fixed versions, but the planet list comes live from the NASA Exoplanet Archive, so a later build will have a few more planets than the 6,473 in mine.

**3. Give your agent the guide.** [SKY.md]({{ '/assets/sky-graph/SKY.md' | relative_url }}){: download="SKY.md"} describes every label, relationship and property with units, the things that trip queries up, and five example questions with their Cypher. Save it next to `sky.rl` and hand it to your agent. When I tested without it, Claude found the right answers to two of the three questions below, but never found the planets' feature vector and made up its own Earth-likeness score. With SKY.md it answered all three correctly in four turns.

**4. Serve it read-only over MCP.**

```sh
relate serve --database /absolute/path/to/sky.rl --mcp stdio --read-only
```

`--mcp stdio` speaks MCP on stdin and stdout, which is what desktop agents expect, and `--read-only` opens the file without a write lock so every write is refused. You don't run this yourself; your MCP client starts it. The server offers two tools: `get_schema` and `read_cypher`.

**Claude Code**, one line:

```sh
claude mcp add sky -- relate serve --database /absolute/path/to/sky.rl --mcp stdio --read-only
```

**Claude Desktop**: open Settings → Developer → Edit Config and add a `sky` server to `claude_desktop_config.json`. Use the full path to `relate`, because the desktop app doesn't see your shell's `PATH`.

```json
{
  "mcpServers": {
    "sky": {
      "command": "/Users/you/.local/bin/relate",
      "args": ["serve", "--database", "/Users/you/sky-graph/sky.rl", "--mcp", "stdio", "--read-only"]
    }
  }
}
```

On Windows, `command` is `C:\\Users\\you\\AppData\\Local\\Programs\\relate\\relate.exe` (with doubled backslashes in JSON). Restart Claude Desktop, then attach SKY.md to your first message.

**5. Ask it something.** Start with these three:

- Which planets are most Earth-like, and in which constellations are their host stars?
- What's the shortest route from the Sun to TRAPPIST-1 with jumps of 6 ly or less?
- Which detection method found the most planets each decade?

One caveat from testing. The route question has a trap: no route exists at 6 ly, and a relaxed route needs 19 jumps. Relate 1.3.0 evaluates a per-hop filter in `SHORTEST` by enumerating paths, and `relate serve` has no statement timeout. Asking for that long a route (say, jumps up to 8.5 ly) runs until you restart the server. SKY.md warns agents about this and suggests pulling the edges and running Dijkstra instead, which is what the map does.

{% comment %}
Tested 2026-11-30 with relate 1.3.0 and Claude Code 2.1.332 (claude-sonnet-5-5, built-in tools disabled, only the sky MCP server):
- with SKY.md attached: 4 turns, 12 s, all three answers match verify.py.
- without SKY.md: 12 turns, 27 s; Q2 and Q3 right, Q1 used an ad hoc score instead of the features vector.
- `claude mcp add` line: registered and showed Connected.
- Claude Desktop config: NOT tested (same command and args as the tested Claude Code config).
{% endcomment %}

## What's next

_Closing placeholder._

---

### Data and credits

- **Stars:** [HYG Database v4.4](https://codeberg.org/astronexus/hyg) by David Nash (astronexus), licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The graph data served with this post (`sky-graph.json`) and any `sky.rl` you build from the pipeline adapt HYG, so they fall under the same license.
- **Planets:** [NASA Exoplanet Archive](https://exoplanetarchive.ipac.caltech.edu), Planetary Systems Composite Parameters table ([doi:10.26133/NEA13](https://doi.org/10.26133/NEA13)), accessed November 25, 2026. This research has made use of the NASA Exoplanet Archive, which is operated by the California Institute of Technology, under contract with the National Aeronautics and Space Administration under the Exoplanet Exploration Program.
- **Constellation lines:** [d3-celestial](https://github.com/ofrohn/d3-celestial) by Olaf Frohn, BSD 3-Clause License.
- **Database:** [Relate](https://relatedb.ai) by Neo4j, compiled to WebAssembly, Apache 2.0. Full license notes are in [LICENSES.txt]({{ '/assets/sky-graph/LICENSES.txt' | relative_url }}).
