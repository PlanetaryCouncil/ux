---
number: 36
micro: true
micro_line: "≈1 lifetime / year"
title: "Search \"benchmark\", miss \"artbenchmark\": GitHub only finds the start of a word"
tagline: "Your repo is called artbenchmark.org. You search your own organisation for \"benchmark\". GitHub says: No repositories matched your search. It only matches the beginning of words — the second half of a name is invisible."
difficulty: easy
platforms: [GitHub]
facts:
  - label: "Developers on GitHub"
    value: "180 million+"
    source: "GitHub Octoverse, 2025"
    url: "https://blog.github.com/news-insights/octoverse/octoverse-a-new-developer-joins-github-every-second-as-ai-leads-typescript-to-1/"
  - label: "Org filter: \"art\" / \"benchmark\""
    value: "finds it / 0 results"
    source: "tested on github.com/PlanetaryCouncil, December 2026"
  - label: "Org filter: \"poem\" / \"rating\" (repo: poemrating.com)"
    value: "finds it / 0 results"
    source: "tested on github.com/PlanetaryCouncil, December 2026"
  - label: "Search API: benchmark org:PlanetaryCouncil"
    value: "total_count 0"
    source: "api.github.com/search/repositories — same rule, second surface"
  - label: "Global life expectancy"
    value: "73 years"
    source: "World Bank, 2023"
    url: "https://data.worldbank.org/indicator/SP.DYN.LE00.IN"
assumptions:
  - label: "People who search for a repo by the middle or end of its name"
    low: "2M"
    headline: "10M"
    high: "40M"
    note: "Anyone whose names are compounds — projectapi, myfrontend, artbenchmark — rather than hyphenated."
  - label: "Times a year"
    low: "2"
    headline: "6"
    high: "20"
  - label: "Seconds lost each time"
    low: "20s"
    headline: "45s"
    high: "120s"
    note: "The cost isn't retyping. It's believing the answer — wondering if the repo was renamed, deleted, or lives in another org, then scrolling the full list by hand."
owner: "GitHub (repository search)"
channel: "github.com/orgs/community/discussions — Search"
---

You have a repository called **artbenchmark.org**. You go to your organisation's page and type the
part of the name you remember: **benchmark**.

![Searching the organisation for "artbenchmark" finds two repositories](/images/036-search-artbenchmark.png)

![Searching the same organisation for "benchmark" finds nothing: "No repositories matched your search."](/images/036-search-benchmark.png)

*No repositories matched your search.* The repository is there. The word is in its name — and in
another repository's description too. GitHub found neither.

## The rule, worked out by poking at it

GitHub's repository search matches the **start of a word**, and nothing else:

| Query | Repo | Found? |
|---|---|---|
| `art` | artbenchmark.org | yes |
| `benchmark` | artbenchmark.org | **no** |
| `poem` | poemrating.com | yes |
| `rating` | poemrating.com | **no** |

The name is split on punctuation — `artbenchmark.org` becomes `artbenchmark` and `org` — and a
query only matches if a piece *starts* with it. Hyphenate a name and every part is findable. Join
the words, as people constantly do, and everything after the first one disappears from search.

It's not just the organisation page. The search API, given `benchmark org:PlanetaryCouncil`,
returns `total_count: 0` as well. Same rule, two surfaces.

## The empty state is the expensive part

A search that doesn't find something is a mild inconvenience. A search that says **"No
repositories matched your search"** — flatly, about a repository that matches — is a false
negative stated as fact, and people believe facts.

So the cost isn't retyping the query. It's the next five minutes: was it renamed? Did it move to a
personal account? Did someone delete it? You scroll the whole list by hand, or ask a colleague, or
go looking in bookmarks — all to find a thing the search box was one substring check away from
showing you.

For the place where the world keeps its code, the find-a-string problem is an odd one to fail.
`grep` has done this since 1973.

## The math

<p class="equation">10M people <span class="op">×</span> 6 searches/year <span class="op">×</span> 45s <span class="eq">=</span> <span class="out">~1 lifetime / year</span></p>

Filed as a micro case: small in total, because most searches are for the first word of a name. But
for anyone who names things the way people talk — *artbenchmark*, *poemrating*,
*laughterscale* — a large share of their own repositories can't be found by most of their name.

## The fix

For a list of 48 repositories — or 4,800 — match **substrings**. The whole list fits in memory; the
filter on an organisation page is a client-side problem wearing a server-side rule.

At minimum, the empty state should stop asserting what it doesn't know. *"No repository name starts
with 'benchmark' — showing names that contain it:"* turns the false negative into the answer.

## Difficulty to fix: easy

> The repository is called artbenchmark. You typed benchmark. GitHub, of all places, told you it
> doesn't exist.
