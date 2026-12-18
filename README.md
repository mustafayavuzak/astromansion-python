![Astro Mansion, Official Python SDK](https://api.astromansion.com/v1/sky/banner.svg?sdk=python)

# AstroMansion

[![PyPI](https://img.shields.io/pypi/v/astromansion)](https://pypi.org/project/astromansion/)
[![Python](https://img.shields.io/pypi/pyversions/astromansion)](https://pypi.org/project/astromansion/)
[![License](https://img.shields.io/pypi/l/astromansion)](LICENSE)

Official Python client for the [AstroMansion](https://astromansion.com) astrology API.

Nothing is computed locally. Every call reaches `https://api.astromansion.com`,
which owns the ephemeris, your plan, your quota and your rate limit. The
package never opens a feature the server did not grant.

The server runs AstroMansion's own engine and uses no Swiss Ephemeris, so no
AGPL terms reach your code. This package is MIT licensed, and you may use the
results in your own product within your plan.

## Accuracy

The server computes the planets' and the Moon's positions from NASA JPL data.
We compared them with NASA JPL Horizons every three months from 1900 to 2100.

| Measure                                                          | Result |
| ---------------------------------------------------------------- | ------ |
| Largest RMS deviation of any body, same Terrestrial Time instant | 0.19″  |
| Largest single deviation, same Terrestrial Time instant          | 0.44″  |
| Largest single deviation in Universal Time, 1900 to 2026         | 0.44″  |

One arcsecond (″) is a 3600th of a degree. The figures were measured on
22 August 2026. The method, each body's figures and the time-scale comparison
are on the [accuracy page](https://astromansion.com/en/accuracy).

## Install

```bash
pip install astromansion
```

Python 3.10 or newer. The only dependency is `httpx`, installed with its SOCKS
support so the client still works behind a corporate proxy, a local SOCKS
proxy or Tor without anything further to install.

## Try it without an account

The natal chart endpoint also answers visitors, under the API's
[visitor limits](https://astromansion.com/en/docs#limits), which are counted
per IP address. Ask for that explicitly:

```python
from astromansion import AstroMansion

client = AstroMansion(require_key=False)

chart = client.natal(
    date="2000-01-01",
    time="12:00",
    lat=51.4779,
    lon=0.0,
    timezone="Europe/London",
)

print(chart.summary.Sun.sign)
```

Without `require_key=False` a missing key is still an error, so an application
that lost its key fails at once instead of quietly running on visitor limits.

## Get an API key

[Create a free account](https://astromansion.com/en/developers?ref=python-sdk#register),
confirm your email address, then open your account page and generate a key.
The Free plan costs nothing. Requests made with the key count against that
account, under the plan it already has.

## First chart

Put the key in the environment rather than in your source.

macOS and Linux:

```bash
export ASTROMANSION_API_KEY="your key"
```

Windows PowerShell:

```powershell
$env:ASTROMANSION_API_KEY = "your key"
```

Windows Command Prompt:

```bat
set ASTROMANSION_API_KEY=your key
```

Each of these lasts for the current terminal. On Windows,
`setx ASTROMANSION_API_KEY "your key"` keeps it for every terminal opened
afterwards.

```python
from astromansion import AstroMansion

client = AstroMansion()

chart = client.natal(
    date="2000-01-01",
    time="12:00",
    lat=51.4779,
    lon=0.0,
    timezone="Europe/London",
)

print(chart.summary.Sun.sign)
print(chart.planets[0].house)
```

Birth data is passed flat. The API nests it under `birth`; the client does
that for you.

Fields: `date` as `YYYY-MM-DD`, `time` as `HH:MM` (omit if unknown), `lat` and
`lon` in decimal degrees, `timezone` as an hour offset or an IANA zone name,
`houses` for a house system.

Without a `time` the chart is cast at local noon, and the natal answer says so
with `time_known` set to `False`. Only the time decides the Ascendant, the
Midheaven and the houses, so that answer leaves them out, along with every
aspect to the two angles. `summary` then holds the Sun and the Moon alone, and
no planet has a `house`. Never show a rising sign for a birth whose time is
unknown.

`chart` and `bodies` read a birth without a time the same way. Their answer
leaves out the axes and the Arabic lots, which are reckoned from the
Ascendant, and every body's `house` is `None`. Asking them for the
`arabic_lots` category or an axis by name without a time is refused.

A technique whose answer the time decides refuses a birth without one rather
than guessing. Houses, the angles, the lots, the sect and directions all
depend on it, so `transits`, `progression`, `solar_arc`, `profection`,
`vedic_chart`, `synastry` and the rest of that kind raise `ValidationError`
with `error_code` `time_required`. Ask for the time instead of sending noon.

A birth date runs from the year 1 to 2999, the reach of the ephemeris.

You can pass a mapping instead of keywords, but not both at once:

```python
chart = client.natal({"date": "2000-01-01", "lat": 51.4779, "lon": 0.0})
```

## Where the key comes from

In order: the `api_key` argument, then `astromansion.set_api_key(...)`, then
`ASTROMANSION_API_KEY`. With none of them the constructor raises
`AuthenticationError`, before a connection is opened and before the proxy
environment is read, so a forgotten key is reported as a forgotten key.

```python
client = AstroMansion(api_key="your key")
```

`AstroMansion(require_key=False)` lifts that check. A key found in any of the
three places is still sent, and without one the request goes out as a
visitor's.

`astromansion.reset()` drops the module key and the shared client, which is
what a test wants between cases.

## Quick use

For a notebook or a one-file script:

```python
import astromansion as am

am.set_api_key("your key")  # or rely on the environment
chart = am.natal(date="2000-01-01", lat=51.4779, lon=0.0)
```

Applications should build a client instead: it holds a connection pool, and
two of them can carry two different keys.

## Practical examples

The repository includes a complete, runnable natal-chart program and a
cookbook for the main API workflows:

- [`examples/natal_chart.py`](https://github.com/mustafayavuzak/astromansion-python/blob/main/examples/natal_chart.py)
  prints a chart, its aspects, and Arabic lots.
- [`EXAMPLES.md`](https://github.com/mustafayavuzak/astromansion-python/blob/main/EXAMPLES.md)
  covers async requests, extended bodies,
  synastry, predictive techniques, MansionSQL, rendered files, batch jobs,
  and error handling.

Three common calls use the same birth mapping:

```python
from astromansion import AstroMansion

birth = {
    "date": "2000-01-01",
    "time": "12:00",
    "lat": 51.4779,
    "lon": 0.0,
    "timezone": "Europe/London",
}

with AstroMansion() as client:
    natal = client.natal(birth)
    transits = client.transits(birth, options={"year": 2027})
    client.render_svg(birth, output="birth-chart.svg")

print(natal.summary.Sun.sign)
print(len(transits.data))
```

Methods accept either the mapping shown above or flat keyword arguments. Keep
one style per call; mixing both is rejected before a request is sent.

## Async

```python
from astromansion import AsyncAstroMansion

async with AsyncAstroMansion() as client:
    chart = await client.natal(
        date="2000-01-01",
        time="12:00",
        lat=51.4779,
        lon=0.0,
        timezone="Europe/London",
    )
```

Same method names, same arguments, same exceptions. Python cannot make one
class serve both, so the bare name is synchronous and `Async` marks the other,
as in `httpx` and `openai`.

## Reading a response

The response is the server's own JSON, readable either way:

```python
chart.summary.Sun.sign
chart["summary"]["Sun"]["sign"]
chart.to_dict()
```

Nothing is remodelled, so a field the API adds reaches you instead of being
dropped, and no field it did not send is invented.

Some endpoints answer with the data itself and some wrap it as
`{"technique": ..., "result": ...}`. The client opens that wrapper, so every
response reads the same way and you never have to remember which kind you
called:

```python
chart = client.vedic_chart(
    date="2000-01-01",
    time="12:00",
    lat=51.4779,
    lon=0.0,
    timezone="Europe/London",
)

chart.data  # the payload, wrapper removed
chart.technique  # what the server called it, when it said
chart.raw  # the untouched body, wrapper included
```

A body that carries a real `result` field of its own is left alone. The
wrapper is recognised by the shape the API publishes for it rather than by
the presence of a name that data is allowed to use.

A technique's wrapper also carries notes beside its result, which stay in
`raw`. `raw["defaults"]` names each option you left out and the value the
technique chose for it, such as `{"body": "Venus"}`. `raw["birth_clock"]` is
set when the birth's local time came twice because the clocks went back that
night. It gives the offset the answer read the time with and the other one,
and sending `other_offset` as the birth's `timezone` reads the second pass.
A two-chart technique notes the partner's in `raw["partner_clock"]`.

Every date an answer writes as `DD-MM-YYYY` also comes as `YYYY-MM-DD`, in a
field of the same name with `_iso` added, so `date` has `date_iso` beside it.
A time a technique writes carries its zone beside it in `timezone`.

## Arabic lots, fixed stars and the rest of the catalog

`natal` answers with the chart proper. Anything beyond it is named on `chart`,
through `options.categories`:

```python
lots = client.chart(
    date="2000-01-01",
    time="12:00",
    lat=51.4779,
    lon=0.0,
    timezone="Europe/London",
    options={"categories": ["arabic_lots"]},
)

for lot in lots.data["bodies"]["arabic_lots"]:
    print(lot["name"], lot["sign"], lot["dms"], lot["house"])
```

Bodies come back grouped under the category that produced them, so read the
group you asked for. The catalog publishes 38 Arabic lots and 908 named
fixed-star entries, along with `planets`, `dwarfs`, `asteroids`, `centaurs`,
`comets`,
`hypotheticals`, `points`, `advanced_points`, `lilith`,
`planetary_nodes`,
`exoplanets`, `antiscia` and `eclipses`. The API still accepts the retired
`moons` selector as an input alias, but responses use `antiscia`.

White Moon is filed under `hypotheticals` and comes back named
`Selena/White Moon`. The retired `white_moon` selector is still accepted, but
it now answers the whole `hypotheticals` group. For White Moon alone, pass
`options={"include": ["White Moon"], "exclusive": True}`.

The `fixed_stars` calculation category resolves 891 unambiguous targets.
Fifteen stars are catalogued under two spellings, such as `El Nath` and
`Elnath`. Either name finds the star, and the category lists it once.
`Isis` and `Ketu` remain discoverable catalog names, but a bare-name lookup for
either resolves the higher-priority non-stellar point with the same name.
Lots come back under their chart names, such as `Lot of Eros`, which reach
the lot by name while `Eros` stays the minor planet.

`chart` answers one page at a time, and a large category is more than one
page. Use `bodies` to read the whole of it and let the client follow the
paging:

```python
found = client.bodies(
    "fixed_stars",
    "arabic_lots",
    date="2000-01-01",
    time="12:00",
    lat=51.4779,
    lon=0.0,
    timezone="Europe/London",
)

len(found["fixed_stars"])  # 891, in six requests
len(found["arabic_lots"])  # 38
```

Naming several categories reads them in one walk. The return is always a
mapping keyed by the categories you asked for, one or several, so the shape
never depends on how many.

Each page costs a network round trip and the calculation inside it is a
rounding error beside that, so `bodies` asks for the largest page the API
serves. `page_size` lowers it, and lowering it buys nothing. The 891
calculation targets take six requests at the default page size, and every
category together takes nine.

A walk that would need more than twelve requests stops after the first page
and tells you its size, since it prints nothing until the last page lands
and a program that prints nothing for a minute cannot be told apart from one
that has hung. No category the catalog publishes today is that large.
`confirm_large=True` reads such a walk anyway, and `on_page` watches any walk
arrive:

```python
found = client.bodies(
    "asteroids",
    date="2000-01-01",
    lat=51.4779,
    lon=0.0,
    on_page=lambda done, left, rows: print(f"{done} done, {left} to go"),
)
```

That walk sends no `time`, so it is read at local noon and its rows have no
`house`.

For a handful of named bodies there is no walk at all:

```python
page = client.chart(
    date="2000-01-01",
    lat=51.4779,
    lon=0.0,
    options={"include": ["Ceres", "Pallas", "Juno", "Vesta"], "exclusive": True},
)

for rows in page.data["bodies"].values():
    for body in rows:
        print(body["name"], body["sign"], body["dms"])
```

Read every group rather than the one you expected. Bodies are filed under the
category the catalog puts them in, not the category you were thinking of when
you named them: Ceres was an asteroid in 1801 and has been a dwarf planet
since 2006, so it arrives under `dwarfs` while Pallas, Juno and Vesta arrive
under `asteroids`. A loop over `bodies["asteroids"]` alone finds three of the
four and reports the fourth as missing.

`exclusive` narrows the catalog, not the chart. The angles and the derived
points are calculated either way, so `points` and `advanced_points` are still
in the answer. Filter by name if you want only what you asked for:

```python
wanted = {"Ceres", "Pallas", "Juno", "Vesta"}

for rows in page.data["bodies"].values():
    for body in rows:
        if body["name"] in wanted:
            print(body["name"], body["sign"], body["dms"])
```

Reach for `chart` directly when you want one page rather than the category,
and read the group with `.get`. The chart's own bodies are calculated
alongside the categories you name and the page is a window over that whole
selection, so a small `catalog_limit` can fill the first page with planets
and angles before a single star appears, leaving no `fixed_stars` key at all.
`catalog_page.total` counts the whole selection rather than any one category.

There is no ceiling on how many you may read this way. `options.all_bodies`
walks every category at once and needs the full-catalog scope that comes with
Pro and Enterprise; naming the categories yourself does not.

## A planet's moons

`planetary_system` reads one planet's satellites at the birth moment. It
covers Mars, Jupiter, Saturn, Uranus, Neptune and Pluto, and it needs the
`extended` scope that comes with Basic, Pro and Enterprise. With the `birth`
mapping from the examples above:

```python
with AstroMansion() as client:
    system = client.planetary_system(birth=birth, parent="jupiter")

system.parent.natal_sign  # 'Aries'
system.time.utc  # '2000-01-01T12:00:00Z'

for moon in system.satellites:
    print(
        moon.name,
        round(moon.geocentric.longitude, 2),
        round(moon.parentcentric.longitude, 2),
        moon.natal_parent_projected.sign,
    )
# Io 25.24 18.11 Libra
# Europa 25.25 212.49 Taurus
# Ganymede 25.23 219.91 Taurus
# Callisto 25.38 80.07 Sagittarius
```

Every satellite carries three answers, and they are not versions of one
another:

- `geocentric` is where the moon is seen from Earth, on the ecliptic of
  date, with the light time solved. From Earth the Galilean moons sit within
  a fraction of a degree of Jupiter, so this longitude nearly repeats the
  planet's own.
- `parentcentric` is where the moon is in its orbit, measured on the
  planet's equator. A planet-centred frame has no horizon, so it has no
  houses.
- `natal_parent_projected` carries that orbital phase onto the natal circle
  from the planet's own natal degree. It is an AstroMansion derivation rather
  than a received rule, and its `tradition` field says so.

`system.frames` names each frame. The planet-centred one also publishes the
pole its equator is built on, so the plane can be checked:

```python
frame = system.frames.parentcentric
frame.frame_id  # 'jupiter_equator_iau2015_j2000_fixed'
frame.pole.ra_deg, frame.pole.dec_deg  # (268.057204, 64.49581)
```

`options` narrows the answer. `satellites` names the moons and their order,
and `include_geocentric=False` leaves the view from Earth out, so
`geocentric` comes back as `None`:

```python
client.planetary_system(
    birth=birth,
    parent="saturn",
    options={"satellites": ["titan", "enceladus"], "include_geocentric": False},
)
```

## MansionSQL

A chart is a table of bodies, a table of houses and a table of aspects, and
the questions people ask of one are the questions SQL was written for: which
planets are retrograde, which aspects are inside a degree, how the signs are
distributed. `query` sends a `SELECT` and the server calculates the chart and
answers it.

```python
rows = client.query(
    birth={
        "date": "2000-01-01",
        "time": "12:00",
        "lat": 51.4779,
        "lon": 0.0,
        "timezone": 0,
    },
    sql="SELECT name, sign, dms FROM planets WHERE retrograde = 1",
)

for row in rows.data:
    print(row["name"], row["sign"], row["dms"])
# Saturn Taurus 10°23′44″
```

`query` takes the request body rather than flat birth fields, because a
statement may name two charts and a moment, and each of them needs its own
birth block. It needs the `query` scope that comes with Basic, Pro and
Enterprise.

### Tables

Every table but three carries the body columns: `code`, `name`, `longitude`,
`latitude`, `distance`, `speed`, `sign`, `sign_index`, `house`, `retrograde`,
`dms`, `category`.

| Table | One row per |
|---|---|
| `chart`, `bodies` | every body the chart calculated |
| `planets` | the planets |
| `points` | angles and derived points |
| `advanced_points` | the further derived points |
| `dwarfs`, `asteroids`, `centaurs`, `comets`, `antiscia`, `eclipses`, `lilith`, `exoplanets`, `hypotheticals`, `planetary_nodes`, `arabic_lots` | that catalog category |
| `natal_a` | the `birth` chart, named for joins |
| `natal_b` | the `partner` chart |
| `transits` | the `moment` chart |

Three have columns of their own:

| Table | One row per | Columns |
|---|---|---|
| `houses` | each of the twelve | `number`, `cusp`, `sign`, `dms`, `size`, `bodies` |
| `aspects` | each aspect found | `a`, `b`, `aspect`, `angle`, `orb`, `separation`, `a_sign`, `b_sign` |
| `stars` | each point placed against a stellar position, 953 of them | `name`, `longitude`, `latitude`, `sign`, `dms`, `magnitude`, `orb` |
| `lots` | each Arabic lot the engine computes, 38 of them | `name`, `longitude`, `sign`, `dms`, `house` |

`natal_b` needs `partner`, and a statement naming it without one is refused.
`transits` uses `moment`, and without one it is the current instant at the
birth location.

`fixed_stars` is larger than one chart. One chart holds at most 192 bodies and
the category is 891, so a query over all of it is refused rather than
silently reduced to the first 192. It raises `AstroMansionError` with
`error_code` `query_too_wide`:

```python
client.query(birth={...}, sql="SELECT name FROM fixed_stars")
# AstroMansionError: The query asks for more bodies than one chart can hold.
# Narrow it with WHERE name = 'Pallas', a minor planet number such as
# WHERE name = '1198', or WHERE name IN (...). Use /v1/catalog to look a
# body up by name.
```

`stars` answers 953 rows, the `fixed_stars` catalog lists 908 names, and the
category walk returns 891 unambiguous calculation targets. These are different
selections, so a count taken from one does not describe the others. The table
contains every catalog row the engine places against a stellar position: 908
fixed-star rows, 40 exoplanets and 5 galactic and deep-sky points filed under
`advanced_points`. One row per published name means counting rows and names
gives the same answer. A star catalogued under two spellings is a row and a
name for each spelling, and one target in the walk.

`lots` and the `arabic_lots` category do not divide that way. Both answer 38.
The table gives the lots computed for one chart, the category gives the names
those lots are looked up by, and they are the same 38 lots.

`SELECT` only. Anything else is refused before it reaches the engine, so a
statement cannot write, drop or reach outside the chart it was given.

```python
client.query(birth={...}, sql="DELETE FROM planets")
# ValidationError: expected SELECT at offset 0
```

### A hundred rows

An answer is capped at a hundred rows, and a statement that would exceed it is
refused rather than truncated, so a partial answer never arrives looking whole:

```python
client.query(birth={...}, sql="SELECT name FROM stars")
# ValidationError: MansionSQL returned 100 rows of 953; add LIMIT or narrow
# the query
```

Add `LIMIT`, or narrow with `WHERE`. `COUNT(*)` is one row, so counting a
large table is always available.

### What the dialect supports

`WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`, `LIMIT`, `OFFSET`, `DISTINCT`,
`JOIN`, `AS`, `IN`, `NOT IN`, `LIKE`, `BETWEEN`, `IS NULL`, `EXISTS`,
`CASE WHEN`, and comparison and arithmetic on any column.

Clauses apply in the SQL order, which is worth stating because it decides what
`HAVING` sees and what the hundred-row cap counts:

```
FROM -> WHERE -> GROUP BY -> HAVING -> SELECT -> ORDER BY -> LIMIT
```

```python
# The tightest aspects first.
"SELECT a, b, aspect, orb FROM aspects WHERE orb < 1 ORDER BY orb LIMIT 20"

# How the chart is distributed.
"SELECT sign, COUNT(*) AS n FROM planets GROUP BY sign ORDER BY n DESC"

# Angles only.
"SELECT number, sign, dms FROM houses WHERE number IN (1, 10)"

# Each planet with the sign on the cusp of the house it occupies.
"SELECT p.name, h.sign FROM planets p JOIN houses h ON p.house = h.number"

# The brightest fixed stars.
"SELECT name, sign, dms, magnitude FROM stars ORDER BY magnitude LIMIT 10"
```

#### Aggregates

| Function | Argument | On an empty set | Notes |
|---|---|---|---|
| `COUNT(*)` | none | `0` | counts rows |
| `COUNT(col)` | any | `0` | counts non-`NULL` values, so it can be smaller |
| `MIN(col)` | number or text | `NULL` | text compares lexically |
| `MAX(col)` | number or text | `NULL` | text compares lexically |
| `AVG(col)` | number | `NULL` | refuses a text column |
| `SUM(col)` | number | `NULL` | refuses a text column |

`AVG` and `SUM` refuse a column that is not numeric rather than skipping the
rows they cannot read. Skipping is the dangerous answer: over a column that is
numeric for some rows and text for others it returns the average of part of the
column with nothing to say the rest was dropped.

```python
client.query(birth={...}, sql="SELECT AVG(sign) AS v FROM planets")
# ValidationError: AVG requires a numeric column; sign is text
```

`HAVING` filters groups after grouping, and its operands may be aggregates. It
requires a `GROUP BY`: some engines allow it without one and read the whole
result as a single group, but in practice a bare `HAVING` is a `WHERE` written
in the wrong place, and saying so is more use than answering it.

```python
# Stellium: three or more bodies in one sign.
"SELECT sign, COUNT(*) AS n FROM planets GROUP BY sign HAVING COUNT(*) >= 3"

# Signs the chart moves slowly through.
"SELECT sign, AVG(speed) AS v FROM planets GROUP BY sign HAVING AVG(speed) < 0"
```

An aggregate collapses rows, so `SELECT COUNT(*) FROM stars` is one row and
never meets the hundred-row cap. The cap counts the final result, after
`HAVING`.

#### Astrological functions

Scalar functions, usable anywhere a column is: in `SELECT`, `WHERE`,
`GROUP BY`, `ORDER BY`, and inside an aggregate. All are lookups or integer
arithmetic; none of them calculates anything further.

| Function | Argument | Returns |
|---|---|---|
| `ELEMENT(sign)` | sign name | `fire`, `earth`, `air`, `water` |
| `MODALITY(sign)` | sign name | `cardinal`, `fixed`, `mutable` |
| `RULER(sign)` | sign name | the traditional ruler's name |
| `DIGNITY(body, sign)` | body and sign names | `domicile`, `exaltation`, `detriment`, `fall`, `peregrine` |
| `DECAN(longitude)` | degrees | `1`, `2` or `3` |
| `ANGULAR(house)` | 1 to 12 | `angular`, `succedent`, `cadent` |
| `ORB(a, b)` | two longitudes | their separation, never over 180 |
| `SEPARATION(a, b)` | two longitudes | the same |
| `ABS`, `ROUND`, `FLOOR`, `CEIL`, `SIGN` | a number | the usual arithmetic |
| `COALESCE(a, b, …)` | up to 16 values | the first that is not `NULL` |
| `LENGTH(text)` | text | its length in characters |
| `SUBSTR(text, from[, count])` | text and 1-based positions | the slice |

`RULER` is the traditional rulership and only that: Mars for Scorpio, Saturn
for Aquarius, Jupiter for Pisces. A modern variant would be a second answer to
the same question decided by a setting the statement cannot show, so one query
would mean two things; if it is wanted it will be a second function under its
own name.

`DIGNITY` is the classical seven-planet table. Anything outside the seven is
`peregrine`, including Uranus, Neptune, Pluto and the asteroids: inventing a
domicile for them would be inventing astrology rather than reading it.
Triplicity, term and face are real dignities and are deliberately not reported,
because they need a degree and a day-night distinction and this function is
given a sign. Mercury in Virgo holds both domicile and exaltation and is
reported as `domicile`.

`LENGTH` and `SUBSTR` count characters, not bytes. A degree reads
`11°1′36″`, which is eight characters written in thirteen bytes, so `LENGTH`
answers 8 and `SUBSTR(dms, 3, 1)` answers `°` rather than the first half of it.

`COALESCE` earns its place on aggregates. No column of a chart is ever `NULL`,
but an aggregate over a group that matched nothing is, so
`COALESCE(AVG(orb), 0)` is the way to ask for a floor instead of an unknown.

`NULL` in, `NULL` out. A body with no house returns `NULL` from `ANGULAR`
rather than a default. A name no sign or body carries is refused, and the
message quotes the value it was given:

```python
client.query(birth={...}, sql="SELECT ELEMENT('Lion') AS e FROM planets")
# ValidationError: ELEMENT does not know the sign 'Lion'
```

```python
# Elemental balance.
"SELECT ELEMENT(sign) AS element, COUNT(*) AS n"

"FROM planets GROUP BY ELEMENT(sign) ORDER BY n DESC"

# Planets in their own sign.
"SELECT name, sign FROM planets WHERE DIGNITY(name, sign) = 'domicile'"

# The single tightest aspect in the chart.
"SELECT MIN(orb) AS tightest FROM aspects"

# Angular houses only, with the decan.
"SELECT name, sign, DECAN(longitude) AS decan "
"FROM planets WHERE ANGULAR(house) = 'angular'"
```

#### Subqueries

A subquery may stand after `IN` or `NOT IN`, after `EXISTS`, or as a single
value in the `SELECT` list. The inner statement may name a different table
than the outer one; both charts are already calculated, so this filters data in
hand rather than calculating a second time.

```python
# Everything aspecting a retrograde planet.
"SELECT a, b, aspect, orb FROM aspects"

"WHERE a IN (SELECT name FROM planets WHERE retrograde = 1)"
```

The inner statement must select exactly one column, and is told so by count:

```python
client.query(
    birth={...}, sql="SELECT a FROM aspects WHERE a IN (SELECT name, sign FROM planets)"
)
# ValidationError: subquery must select one column, got 2
```

The hundred-row cap applies to the final answer only. An inner query may
legitimately produce all 953 stars while the outer answer is three rows.

`NOT IN` follows standard SQL where the inner set contains a `NULL`, which
surprises people and is worth stating plainly: **if any inner value is `NULL`,
`NOT IN` returns no rows at all.** The comparison is unknown rather than false,
and unknown is not true, so nothing passes. `IN` is unaffected: it still
matches the values that are there. Add `WHERE col IS NOT NULL` to the inner
statement when the column has gaps. An empty inner set behaves the way the
logic implies: `IN` matches nothing, `NOT IN` matches everything.

Two charts in one statement, which is synastry written as a join:

```python
rows = client.query(
    birth={
        "date": "2000-01-01",
        "time": "12:00",
        "lat": 51.4779,
        "lon": 0.0,
        "timezone": 0,
    },
    partner={
        "date": "1995-03-14",
        "time": "08:20",
        "lat": 48.8566,
        "lon": 2.3522,
        "timezone": "Europe/Paris",
    },
    sql="SELECT a.name, a.sign, b.name AS partner "
    "FROM natal_a a JOIN natal_b b ON a.sign = b.sign LIMIT 50",
)
```

And transits against the natal chart:

```python
rows = client.query(
    birth={
        "date": "2000-01-01",
        "time": "12:00",
        "lat": 51.4779,
        "lon": 0.0,
        "timezone": 0,
    },
    moment={
        "date": "2026-08-17",
        "time": "12:00",
        "lat": 51.4779,
        "lon": 0.0,
        "timezone": 0,
    },
    sql="SELECT t.name, t.sign, n.name AS natal "
    "FROM transits t JOIN chart n ON t.sign = n.sign LIMIT 50",
)
```

A join multiplies rows, so it reaches the hundred sooner than a plain select.
Both of these overrun it without the `LIMIT`.

### Rendered output

Without `format` the answer is rows. `box` and `csv` render it as text, meant
for a terminal rather than for parsing, and arrive as `str`:

```python
print(
    client.query(
        birth={...}, sql="SELECT name, sign FROM planets LIMIT 3", format="box"
    )
)
# ┌─────────┬───────────┐
# │ name    │ sign      │
# ├─────────┼───────────┤
# │ Sun     │ Capricorn │
# └─────────┴───────────┘
```

`border` picks the box style from `sharp`, `round`, `ascii`, `rules` and
`markdown`.

`json` renders too, and the client parses it back, so it reads like any other
response rather than like a string you have to decode yourself.

`scalar` returns the single value a one-row, one-column answer holds, and
`object` returns a one-row answer as a mapping, which saves indexing into a
list of one:

```python
client.query(
    birth={...}, sql="SELECT COUNT(*) AS n FROM stars", format="scalar"
).data  # 953.0

client.query(
    birth={...}, sql="SELECT name, sign FROM planets LIMIT 1", format="object"
).data["sign"]  # 'Capricorn'
```

## Every endpoint

Every published operation, 80 of them, has a method on both clients and a
module-level shortcut, all generated from the schema: `natal`, `transits`, `synastry`, `composite`,
`solar_return`, `progression`, `harmonics`, `astrocartography`, `vedic_chart`,
`zodiacal_releasing`, `firdaria`, `horary`, `electional` and the rest.

Anything new is reachable before this client names it:

```python
result = client.request("POST", "/v1/harmonics", json={"birth": {...}})
```

Authentication, timeouts, retries and error handling behave identically there.

## Errors

```python
from astromansion import QuotaExceededError, RateLimitError

try:
    chart = client.natal(date="2000-01-01", lat=51.4779, lon=0.0)
except RateLimitError as error:
    print("wait", error.retry_after, "seconds")
except QuotaExceededError:
    print("this period's allowance is spent")
```

| Exception | Meaning |
|---|---|
| `AuthenticationError` | Key missing, malformed or unknown |
| `PermissionDeniedError` | Valid key, feature not in the plan |
| `QuotaExceededError` | Allowance for the period is spent |
| `RateLimitError` | Too many requests just now; `retry_after` says how long |
| `ValidationError` | Request rejected; `details` names the field |
| `NotFoundError`, `ConflictError` | Missing resource, conflicting state |
| `ServerError` | The API failed to answer |
| `AstroMansionConnectionError` | The request never completed |

All descend from `AstroMansionError`. Each carries `status_code`,
`error_code`, `details`, `request_id` and `retry_after` when the API supplies
them.

## Rate limits and quota

A rate limit clears on its own after `retry_after`. A spent quota does not:
it needs a new period or a larger plan. They are separate exceptions for that
reason.

The client retries only failures that carry no result: connection errors, 429
and 5xx, twice by default, honouring `Retry-After`. A refusal you must fix is
never retried.

A retry never waits in silence. Before each wait the server's answer asked
for, the client logs a warning on the `astromansion` logger with the status,
the wait, and the retry it comes before. Python prints it to standard error
when your application configured no logging. A visitor and the Free plan may
send 3 requests a minute, so the fourth request in a minute waits for the
window to reopen, up to 8 seconds a retry. With `max_retries=0` the call
raises `RateLimitError` at once, and its `retry_after` says how long to wait.

```python
client = AstroMansion(timeout=60.0, max_retries=0)
```

## Documents

```python
pdf = client.export_pdf(date="2000-01-01", lat=51.4779, lon=0.0)

with open("chart.pdf", "wb") as file:
    file.write(pdf)
```

Or name a path and let the client write it:

```python
client.export_pdf(date="2000-01-01", lat=51.4779, lon=0.0, output="chart.pdf")
```

Every endpoint that answers with a document takes `output` the same way:
`export_pdf`, `export_csv`, `export_report`, `render_svg`, `render_png`,
`render_biwheel`, `render_chart`, `render_astrocartography` and `render_sharecard`,
on both clients.

```python
client.render_svg(date="2000-01-01", lat=51.4779, lon=0.0, output="wheel.svg")
```

Nothing is written to disk unless you name a path, so a call cannot overwrite
a file you did not choose. Without one you get the bytes and decide yourself.

### Styled chart wheels

`render_chart` draws a chart as SVG or PNG and takes its complete request body.
The same method is available on `AsyncAstroMansion`, with `await`.

```python
birth = {
    "date": "1990-07-15",
    "time": "14:30",
    "lat": 51.5074,
    "lon": -0.1278,
    "timezone": "Europe/London",
}

client.render_chart(
    type="natal",
    format="svg",
    birth=birth,
    options={
        "theme": "light",
        "style": {
            "preset": "ink",
            "colors": {"house_lines": "#123456"},
            "show": {"ticks": False, "watermark": False, "canvas_background": False},
        },
    },
    output="styled-chart.svg",
)

client.render_chart(
    type="natal",
    format="png",
    birth=birth,
    options={"width": 800, "style": {"preset": "premium"}},
    output="styled-chart.png",
)
```

The kinds are `natal`, `rising`, `transits`, `synastry`, `composite`,
`solar_return`, `lunar_return`, `saturn_return`, `progressions` and `solar_arc`. Synastry and
composite need a second birth as `partner`. Moment options belong under
`options`: `date` and `time` for transits, `year` for solar returns, `date`
for lunar returns, and either `date` or `age` for progressions and solar arcs.
Saturn returns use `cycle: 1`, `2` or `3`, defaulting to the first return.
`custom_bodies` accepts up to eight Keplerian bodies on the first ring,
using the custom-body endpoint's orbital fields. Their positions follow
the chart's actual moment; a composite uses the midpoint of both placements.
Rising-sign charts accept no bodies.

A chart of one moment (`natal`, `solar_return`, `lunar_return` and
`saturn_return`) can be drawn in another zodiac with `zodiac`: `tropical`
(the default), `sidereal` or `draconic`. A sidereal chart reads `ayanamsa`:
`true_citra` (the default), `lahiri`, `raman`, `kp` or `fagan`. Every place
moves back by the ayanamsa of the chart's moment, or by the true node's
longitude for a draconic chart, and the wheel's heading names the zodiac.
The other kinds refuse both options.

```python
client.render_chart(
    type="natal",
    format="svg",
    birth=birth,
    options={"zodiac": "sidereal", "ayanamsa": "lahiri"},
    output="sidereal-chart.svg",
)
```

Presets are `classic`, `minimal`, `ink`, `editorial`, `premium` and
`professional`. With no style the server uses `minimal`. Colours use six hexadecimal digits, such
as `#123456`. The server validates style sections, ring order and the
options each kind reads. `render_svg` and `render_png` also take `style`
inside their `options`.

A style controls every part the Chart Designer does. The API's schema
(`https://api.astromansion.com/openapi.json`, browsable at
`https://api.astromansion.com/docs`) lists each setting as `ChartStyle` with
what it draws:

- `colors`: 24 parts, such as `zodiac_fill`, `sign_dividers`,
  `axis_lines`, `house_ring`, `highlight` and `ground`. A fill such as
  `background`, `zodiac_fill`, `inner_fill` or `highlight` also takes
  `"none"`. A part left out keeps the preset's colour.
- `geometry`: where the rings fall, each a fraction of the radius between
  0 and 1, kept in order from the outside in.
- `sizes`: the symbols and the lettering, each a multiple of the default
  up to 4.
- `lines`: every line's width, and each aspect's own `color`, `width` and
  `show`, keyed by its name, such as `Square`.
- `show`: fourteen parts that can be switched off, such as `ticks`,
  `degrees`, `names`, `cusp_degrees`, `watermark` and `canvas_background`.
  `angle_labels` names ASC, DSC, MC and IC. On a chart cast at a known
  time, `vertex` and `fortune` each name the Vertex and the Part of
  Fortune with its degree, and either can be left out alone. On a
  synastry, `outer_angles` names the second person's ASC2 and MC2 beside
  the first person's numbered angles. Four more parts are drawn only when
  set `True`. `aspect_glyphs` puts each major aspect's symbol on its line,
  `axis_badges` runs each angle's line out to a badge that names it,
  `stacked_degrees` writes each body's degree as a column of its degree,
  its sign and its minute, and `outer_ring_outside` gives the second chart
  of a two-chart wheel its own band outside the signs.

The Chart Designer's "Copy API request" writes a design in this form.

```python
client.render_chart(
    type="natal",
    format="svg",
    birth=birth,
    options={
        "style": {
            "preset": "ink",
            "colors": {
                "background": "none",
                "zodiac_fill": "none",
                "zodiac_outline": "#2b2b2b",
                "sign_symbols": "#4b3cc4",
                "house_lines": "#123456",
                "axis_lines": "#123456",
            },
            "sizes": {"body_symbols": 1.2},
            "lines": {
                "aspects": {
                    "Square": {"color": "#c0392b", "width": 1.5},
                    "Sextile": {"show": False},
                }
            },
            "show": {"house_numbers": False},
        },
    },
    output="designed-chart.svg",
)
```

`style.show.watermark` controls the faint centre logo. Set
`style.show.canvas_background` to `False` for a painted wheel with
transparent surroundings. Both default to `True` in the API. The designer
starts with transparent surroundings and writes that choice into its JSON.
For other outputs, use `options.watermark` in `natal` and `export_pdf`,
and `watermark` in `render_biwheel` and `export_report`. White-label
reports always omit the centre logo.

Use the [chart designer](https://astromansion.com/en/chart-designer) to edit
every setting and copy its JSON. A timeline, firdaria and zodiacal releasing
are not wheel kinds in this version.

## Security

The key travels in the `X-API-Key` header, never in a URL. It is masked in
`repr(client)` and appears in no exception or log line the package writes.
Keep it in the environment or a secret store, not in source control. Rotate it
from your account page if it leaks.

## Staging

```python
client = AstroMansion(base_url="http://localhost:8000")
```

Also readable from `ASTROMANSION_BASE_URL`.

## Links

- [Examples cookbook](https://github.com/mustafayavuzak/astromansion-python/blob/main/EXAMPLES.md)
- [API reference](https://api.astromansion.com/docs)
- [Documentation](https://astromansion.com/en/docs)
