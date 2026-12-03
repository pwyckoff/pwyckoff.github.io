# Building the full coast path

`build_coast_path.py` assembles the whole estimated coast path of England and Wales
and writes `coastal-path/coast-path-full.geojson`, which the log page loads. It is
built once (and again whenever you choose, or monthly), so visitors never wait for
anything to be fetched or guessed.

## How it fills the path

In order of authority, each source only adding ground the earlier ones don't cover:

1. Natural England's approved England Coast Path, and Defra's copy of it
2. The Wales Coast Path, from OpenStreetMap
3. OpenStreetMap's England Coast Path routes, including stretches mapped before opening
4. Existing trails for stretches not yet approved (see `GAP_RESEARCH.md`)
5. Guesses for what's left: footpaths near the shore (walking routes preferred),
   short straight links for crossings, otherwise the shoreline itself

Every piece in the output says where it came from: `source` is `official`, `other`
(mapped path that isn't the official line) or `guess`, and `via` names the dataset,
trail or guessing method.

## Running it on GitHub (recommended)

The workflow in `.github/workflows/build-coast-path.yml` runs on the 3rd of each
month, or when you open the repository's **Actions** tab, choose **Build coast
path** and press **Run workflow**. It commits the new file and `report.md` only if
something changed. The first run takes longest (an hour or two, mostly polite
pauses between requests); later runs reuse cached data.

## Running it yourself

```
cd coastal-path/build
pip install -r requirements.txt
python build_coast_path.py
```

Options: `--refresh` ignores the cache; `--mock tests/essex` runs on sample data with
no network (handy for checking a change).

## Checking the result

Read `report.md`. It lists miles from each source, every guessed gap with its
method, and the places where the path still stops (Berwick and Gretna are its true
ends). The "England ... of about 2,689 miles" line is the quick completeness check.

## Reviewing the map by hand

Open `coastal-path/review.html` on the live site (it's linked from the logbook's Data
tab). It goes round the coast section by section, between neighbouring towns. Each
section shows its official sources: how much of it the official line covers and from
which Natural England stretch, or that there's no official line yet, with links to
Natural England's page for the stretch (its report has a map for each part of the
route), their progress map, and the National Trails map; Welsh sections link to the
Wales Coast Path map and Natural Resources Wales' data.

For every extra (anything that isn't the official route) choose Keep or Remove. Where
the approved route goes elsewhere, use Draw a section and choose **Proposed route**,
with a note of the map you used; choose **My own guess** where there's no official
route at all. Tick "This section is reviewed" as you go. Decisions are saved in your
browser; press Download decisions and put `decisions.json` in `coastal-path/build`,
and every build from then on applies it: proposed routes show on the public map in the
official green with long dashes, your own guesses as guesses, removed extras are taken
out after the guessing, and the official route is never touched.

## Official data

Natural England's England Coast Path and Natural Resources Wales' Wales Coast Path are
fetched fresh on every run, so newly published stretches appear as soon as they're out.
If either can't be fetched, the build uses the copy saved from the last run. Wherever an
official line exists, it replaces anything guessed or borrowed there.

## Kinds of line

The built map distinguishes: **official** (Natural England's and Natural Resources Wales'
lines); **approved** and **proposed** (traced by hand from Natural England's report maps,
for stretches not yet in the open data; a traced line retires itself wherever the official
line later covers it); **other** (existing trails and OpenStreetMap); **guess**; **ferry**
(including the train links at Ravenglass and the low-tide ford on the Erme); and, in Wales,
**alternative** routes (high-tide, firing-range and links), drawn but not counted. Where
Natural England has an approved route that isn't published yet (listed in TO_TRACE), gaps
aren't guessed: they're left for tracing.

## Tracing from Natural England's maps

In review.html, each section lists the Natural England stretches around it, with links to
their reports and the map numbers. Use "Map overlay" to load a screenshot of a report map,
line it up with two pairs of points, and trace over it with Draw a section.
