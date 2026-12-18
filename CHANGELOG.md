# Changelog

## 0.3.14

- A chart's `style.show` gains `outer_angles`, `True` by default. A
  synastry wheel numbers the first person's angles ASC1, DSC1, MC1 and
  IC1, and draws the second person's Ascendant and Midheaven as ASC2 and
  MC2 beside them when the second birth has a known time. A style can
  leave the second person's two out alone. The heading writes one numbered
  line for each person, with the Sun and, at a known time, the Ascendant.
  The README lists the fourteen parts.

- A chart's options take `subject`, the line under the title that names
  whose chart it is, such as a person's name and birthplace, in place of
  the Ascendant's line. Transits, the solar, lunar and Saturn returns,
  progressions and solar arcs read it. Other kinds keep their own line.

- A chart's `style.show` gains four parts drawn only when set `True`, so a
  wheel that names none of them draws as before. `aspect_glyphs` puts each
  major aspect's symbol on its line. `axis_badges` runs each angle's line
  across the signs to a badge outside that names it, a synastry's ASC2 and
  MC2 too. `stacked_degrees` writes each body's degree as a column of its
  degree, its sign and its minute. `outer_ring_outside` gives the second
  chart of a synastry or transits wheel its own band outside the signs.
  The README lists them beside the fourteen parts drawn by default.

- A chart's `style.preset` takes `professional`.

## 0.3.13

- A chart's `style.show` gains `vertex` and `fortune`, both `True` by
  default. On a chart cast at a known time the wheel names the Vertex and
  the Part of Fortune beside the angles, each with its degree, and a style
  can leave either out alone. `angle_labels` switches ASC, DSC, MC and IC,
  and with it off the two names go too. The README lists the thirteen
  parts.

- A wheel whose bodies the request does not choose draws Chiron and leaves
  out the Mean Node, which stood a degree or two beside the True Node. The
  data, the tables and the CSV keep the Mean Node. `sign` answers Chiron on
  every plan.

- `render_png`, and `render_chart` with a PNG, draw at 192 dots per inch
  unless the request names a `resolution`, twice the drawing's own size.
  `width` still sets the size in pixels.

- `render_astrocartography` takes `style`, the map's theme, colours, parts,
  sizes and the axes its lines are drawn at, and `bodies`, at most 10 added
  beside the ten planets under the plan's rule. The API's schema describes
  both, and `https://api.astromansion.com/docs` shows them.

## 0.3.12

- The README lists every setting of a chart's `style`: the 24 colours, the
  rings, the sizes, each aspect's lines and the parts that can be switched
  off, with an example of a full design. The API's schema now publishes
  them as `ChartStyle`, each with what it draws, so they can also be read at
  `https://api.astromansion.com/docs`. The methods are unchanged.

## 0.3.11

- A technique's answer carries notes beside its result. `defaults` names
  each option the request left out and the value the technique chose, and
  `birth_clock` (with `partner_clock` for a second chart) notes a birth time
  the clocks showed twice, with the offset the answer read and the other
  one. The methods still return the result as `data`, and the notes stay in
  `raw`. The generator now recognises the wrapper by the fields it requires,
  `technique` and `result`, so the notes never stop it opening the wrapper.

- A technique whose answer the birth time decides, such as `transits`,
  `progression`, `vedic_chart` or `synastry`, raises `ValidationError` with
  `error_code` `time_required` for a birth without a time, rather than
  reading it at noon. `chart` and `bodies` read such a birth at local noon,
  leave out the axes and the Arabic lots, give every body a `None` house and
  say `time_known: False`. Naming `arabic_lots` or an axis there without a
  time is refused the same way.

- `render_sharecard` without a `type` draws the synastry card when it is
  given a partner and the natal card when it is not. The API's own default
  is now the natal card, and a one-chart call used to send `synastry` and be
  refused. `type` defaults to `None` for that reason.

- The sign endpoint's `sign` may be `None`. A body that changed sign on a
  birth day sent without a time has no single sign, and `day_signs` and
  `change` name both and the minute it moved.

- Every date an answer writes `DD-MM-YYYY` also comes `YYYY-MM-DD`, in a
  field of the same name with `_iso` added. Moon phase query events and the
  Saturn return answer name their `timezone`, `UTC` unless said otherwise. A
  birth date runs to the year 2999.

- A request without a key to an endpoint that needs one is answered 401, an
  `AuthenticationError`, where it was 403.

- The catalog lists each fixed star once. Fifteen stars filed under two
  spellings, such as `El Nath` and `Elnath`, were two rows, so the category
  resolves 891 targets where it said 906, and either spelling still finds
  the star. `arabic_lots` holds all 38 lots. `Lot of Eros` and
  `Lot of Nemesis` had dropped out because a minor planet publishes their
  bare names.

- The README no longer says `asteroids` holds twenty-eight thousand bodies.
  It holds 165, the MansionSQL `asteroids` table answers, and `fixed_stars`
  is the table too large for one chart. That refusal is an
  `AstroMansionError` with `error_code` `query_too_wide`, not a
  `ValidationError`.

## 0.3.10

- `render_astrocartography` takes `format`. Left out or `"svg"`, the map is
  the self-contained SVG, and `"png"` gives a PNG twice its size. The API now
  draws the map as the AstroMansion site draws it, 800 by 443 pixels, each
  planet's line named at its end and the site's key under the map, without
  the former title and table of line meanings.

- `lunar_calendar` reads a month's lunar calendar, each day with its lunar
  day, phase, illumination and events. Both clients and the module-level
  shortcuts have it, generated from the API's schema like the other methods.
  It takes `year`, `month` and `lang`. The endpoint table counts 80
  operations, and the README says so in place of the stale 69.

- `export_report` takes `theme`, `"light"` or `"dark"`, the report's palette.

## 0.3.9

- A retry never waits in silence. Before each wait a server's answer asked
  for, such as a rate limit's, the client logs a warning on the
  `astromansion` logger with the status, the wait and the retry it comes
  before. A visitor and the Free plan may send 3 requests a minute, so the
  fourth waited up to 8 seconds a retry with nothing said.

- The API's natal answer for a birth without a time now says
  `time_known: False` and leaves out the Ascendant, the Midheaven, the houses
  and the aspects to the two angles, which only the time decides. It used to
  give the noon chart's angles as if they were the person's. The client reads
  both answers unchanged, and the README says what to show.

## 0.3.8

- The package says what it covers where PyPI searches. The summary names
  natal charts, transits, synastry, Vedic charts and astrocartography from
  NASA JPL ephemerides, the keywords name the techniques and terms people
  search for, such as `birth-chart`, `horoscope`, `vedic-astrology` and
  `astrocartography`, and the classifiers add `Framework :: AsyncIO`, since
  `AsyncAstroMansion` is async. The code is the same as 0.3.7.

## 0.3.7

- Nine techniques the API published since 0.3.6 have methods, generated from
  its schema like the others: `age_point`, `decennials`, `fixed_stars`,
  `great_conjunctions`, `ingresses`, `lots`, `primary_directions`,
  `temperament` and `venus_star`. The endpoint table counts 79
  operations.

- `saturn_return` takes `options.returns`, how many returns to follow, from
  1 to 4. Each row is one crossing with its `pass`, `jd` and `lon`, so a
  retrograde return lists all three of its crossings.

- `transit_hits` times the five major aspects when `aspects` is left out, in
  place of the conjunction alone. Aspect names are read in any letter case,
  a minor aspect is refused by name, and `pass` counts the perfections at
  each point of the zodiac apart, so a sextile from either side starts at 1.

- The API's answers changed where the astrology did, and the client is
  unchanged. An aspect's orb narrows with its kind, in a chart and in a
  composite. Six lots follow Paulus, al-Biruni and Bonatti, the Lot of Death
  from the eighth cusp. Antiscia report contra-antiscia too, declinations
  leave out pairs that are one point, and a divisional chart holds the lagna,
  Rahu and Ketu. An ingress names the `utc_offset` of its local time, the
  firdaria's periods open on the local birthday, and `sign` writes the Sun's
  and the Moon's motion as false.

- A birth time its named zone's clocks skipped, such as 01:30 in London on
  28 March 2021, is refused with a 422 that says so. Send the UTC offset in
  hours as `timezone` to cast it on purpose.

## 0.3.6

- `sign` wraps `POST /v1/sign`: one body's sign at a birth, its degree, house
  and motion, and the signs it held that day. The method is generated from the
  API's schema like the others, so both clients and the module shortcut have
  it, and the endpoint table counts 70 operations.

- `render_chart` documents the zodiac a chart of one moment is drawn in:
  `zodiac` (`tropical`, `sidereal` or `draconic`) and a sidereal chart's
  `ayanamsa`, both under `options`. The client passes them as it passes every
  option, so no code changed.

- `natal` answers every major aspect between the planets, the Ascendant and
  the Midheaven that holds within its pair's orb, tightest first. It listed
  only the planets' aspects under one degree before. The client is unchanged.

## 0.3.5

- MansionSQL opens with Basic. `query` needs the API's own `query` scope,
  which Basic, Pro and Enterprise grant, in place of the `advanced` scope of
  Pro and Enterprise. The client itself is unchanged.

## 0.3.4

- Centre watermark switches follow the API across natal, paired wheels and
  PDF reports. Styled SVG and PNG examples also show transparent surroundings.

- `render_chart` draws ten chart kinds as SVG or PNG, with the API's
  optional style. Both clients and the module shortcut return bytes or
  write the document to `output`. The method is generated from the API's
  schema, and examples cover styled SVG and PNG requests.

- Saturn-return wheels accept cycles 1 through 3. Custom Keplerian bodies
  follow the actual chart moment, including composite midpoints.

- The README has a section on `planetary_system`. It shows the three answers
  every satellite carries, the frame with its pole, and the options that
  narrow the answer.

- The satellite answer carries more, and it reaches this client as it
  arrives, since nothing is remodelled. Each satellite's `geocentric` adds
  `longitude`, `latitude` and `position_icrf_km`. The planet-centred frame
  adds the `pole` its equator is built on, and `time` adds `offset_seconds`,
  `utc` and `local`.

- The planet-centred frame is the planet's equator on its IAU 2015 pole at
  J2000.0. Its `frame_id` reads `jupiter_equator_iau2015_j2000_fixed` where it
  read `jupiter_equatorial_inertial`, and likewise for the other five
  systems. Neptune's pole moved by 0.51 degrees, Mars's and Jupiter's by one
  or two arcseconds, and the other three did not move.

## 0.3.3

- `planetary_system` calculates a planet's satellites for a birth, in three
  frames at once. It is the API's new operation, so both clients have 68
  methods. Its body is sent as given, as in
  `client.planetary_system(birth=birth, parent="jupiter")`, and it needs a
  plan with extended bodies.

## 0.3.2

- `job` returns a job's whole status again. 0.3.0 and 0.3.1 took the status
  for a `{technique, result}` wrapper, because it owns a `result` beside its
  state. A queued or running job therefore read as its empty result, and its
  state was reachable only through `raw`. A wrapper is now a body whose
  fields are exactly `technique` and `result`.
- The endpoint table follows the API's current schema, which now publishes
  the custom body answers as models. `save_custom_body`,
  `chart_with_custom_body`, `custom_bodies`, and `delete_custom_body` read
  their answers as data by the schema, which is how they were already read.

## 0.3.1

- `export_report` returns the PDF as bytes, or writes it to the path given
  as `output`, like every other document method. It already returned the
  bytes at run time, but its signature promised a `Result` and it took no
  `output`.
- A key of 9 to 12 characters is shown as `…` alone in a client's repr.
  0.3.0 showed its first eight and its last four characters, which together
  were the whole key. Issued keys are longer and were never shown in full.
- The method names and the document endpoints now come from the API's
  schema. Each method is named by its operation's id, and an endpoint whose
  success declares no JSON is a document. The generator keeps no table of
  its own for either, and no method name changed.
- The endpoint table follows the API's current schema. `batch` reads its
  answer as data and never as a `{technique, result}` wrapper, which is how
  its answer was already read. The keyword lists in the docstrings of
  `export_report` and `submit_job` follow the schema's order.

## 0.3.0

- The README opens with a way to try the API before signing up:
  `AstroMansion(require_key=False)` reaches the natal endpoint as a visitor.
  The option existed already but was documented only in the class reference.
- The missing-key error now names `require_key=False`, so a newcomer who runs
  the first example without a key learns how to try it anyway.
- The README's account link opens the sign-up form directly, and the key setup
  shows Windows PowerShell and Command Prompt beside the Unix shell.
- The README no longer lists `white_moon` as a category or a MansionSQL table.
  The API files White Moon under `hypotheticals`, and the `white_moon`
  selector now answers that whole group.

  The client request surface is unchanged.
- The package's inside is reorganised so each concern has one home. Named
  values moved from `astromansion.constants` and `astromansion.config` into
  `astromansion.models.constants`, one module per domain. Request bodies, the
  API key, retry waits, response decoding, and catalog paging each live in
  their own module, shared by the synchronous and the asynchronous client.
  The two environment variables are read in one place, the new
  `astromansion.settings`. Nothing imported from `astromansion` itself
  changed, and every method keeps its signature. Four things changed for code
  that reached inside:
  - The modules `astromansion.constants`, `astromansion.config`, and
    `astromansion._core` are gone. Their values live under
    `astromansion.models.constants`.
  - The generated endpoint table moved from `astromansion._endpoints` to
    `EndpointConstants.ALL` and `EndpointConstants.BY_NAME` in
    `astromansion.models.constants.endpoints`. `Endpoint` is now a frozen
    dataclass in `astromansion.models.dataclasses.endpoints`. The generated
    mixins no longer carry a `render_sharecard` that the clients' own method
    always overrode.
  - `ErrorPolicy` no longer carries `BY_STATUS`, `QUOTA_CODES`, or
    `SERVER_FLOOR`. `ErrorPolicy.for_response` still picks the exception, and
    the new `ErrorPolicy.is_quota` tells a spent quota from a busy moment.
  - `Result.ENVELOPE_KEYS` is now `EnvelopeConstants.KEYS` in
    `astromansion.models.constants.envelope`.
- Every public class and function documents its arguments, return value, and
  errors, and the examples in those docstrings run with the test suite.

## 0.2.3

- Generated endpoint methods now preserve the transport's concrete return
  type: JSON operations are statically known as `Result`, while document
  operations are known as `bytes` before an optional output path is applied.
  The former generator exposed those shared hooks as `Any` and disabled
  `warn_return_any`, allowing 138 strict type errors to remain hidden behind
  otherwise accurate public annotations. The suppression is gone and the
  complete source tree now passes unmodified strict mypy checks.
  Runtime behavior and the public request surface are unchanged.
- The PyPI release workflow now pins every GitHub Action to an immutable
  commit and lets Dependabot propose weekly action and dependency updates.
  Trusted Publishing still uses short-lived OIDC credentials; no upload token
  is stored in the repository.
- Release tests now run on every declared Python version from 3.10 through
  3.13, and reject formatting drift before a distribution can be published.

## 0.2.2

- A subquery after `IN` or `NOT IN` now runs once instead of once for every row
  of the outer table. It was re-executed per row, so the cost grew with the
  product of the two tables: over 1,600 rows the same inner statement ran 1,600
  times and the query took 485 milliseconds where the equivalent `GROUP BY`
  takes one. It now takes 18 milliseconds. Against a real chart,
  `WHERE name IN (SELECT name FROM stars)` fell from 91 milliseconds to 7.

  Correlated subqueries are unaffected and still answer per row, because for
  them each row is a different question.
- Catalog documentation now distinguishes the 908 published fixed-star names,
  the 906 unambiguous `fixed_stars` calculation targets, and the 953 rows in
  MansionSQL's broader `stars` table.
- `antiscia` is documented as the response category. The retired `moons`
  selector remains an accepted input alias, but clients no longer have to infer
  why the requested and returned category names differ.
- The package README now opens with the Astro Mansion SDK banner used by the
  public repository.

  The client request surface is unchanged in this release.

## 0.2.1

- The MansionSQL reference in the README now matches what the server answers.
  `HAVING`, `OFFSET`, `DISTINCT`, `BETWEEN`, `EXISTS`, `CASE WHEN` and
  subqueries after `IN` and `NOT IN` all worked and none of them was written
  down, so the documented dialect was smaller than the real one and a caller
  reading it had no way to find them.
- Six astrological scalar functions are documented and are new on the server:
  `ELEMENT`, `MODALITY`, `RULER`, `DIGNITY`, `DECAN` and `ANGULAR`. They work
  wherever a column does, `GROUP BY ELEMENT(sign)` included.
- Three refusals became specific. `AVG` and `SUM` over a text column now say
  which column and that it is text, rather than dropping the rows they cannot
  read and answering an average of the rest. `HAVING` without a `GROUP BY` is
  refused and points at `WHERE`. A subquery selecting more than one column
  says how many it selected.
- The `NOT IN` behaviour when the inner set contains a `NULL` is written down.
  It follows standard SQL, which means it returns no rows at all, and that
  surprises people who have not met it before.
- `COALESCE`, `LENGTH` and `SUBSTR` are new. The two text functions count
  characters rather than bytes, which matters because a degree reads `11°1′36″`
  and is eight characters in thirteen bytes; a byte-indexed slice of it returns
  half of a character and displays as nothing.
- `SUM` and `AVG` no longer lose the small end of a sum. They accumulated
  plainly, so summing one large value and many small ones dropped the small
  ones entirely: `1e16` followed by a hundred `1`s answered `1e16`. Over 953
  rows the drift reached the twelfth figure. They now carry the rounding error
  alongside the total and answer the correctly rounded sum.
- Names are found whatever case they are written in, in every language the
  engine publishes them in. Folding lowercased A to Z and passed everything
  else through, so `Balık` resolved and `BALIK` did not, and seven of the
  twelve Turkish sign names and twenty-four body names were unreachable in
  capitals.

  The client is unchanged: `query` forwards a statement and always did.

## 0.2.0

- Releases are built and uploaded by GitHub Actions through PyPI Trusted
  Publishing. No long-lived upload token exists any more, and every release
  is traceable to the tag and workflow run that produced it. The package
  itself is unchanged from 0.1.14.

## 0.1.14

- A natal card takes one name. `render_sharecard(type="natal", name="...")`
  replaces having to pass a two-entry `names` with a placeholder in the second
  slot for a person the card never draws. `names` still takes two for a
  synastry card, and now refuses a count that does not match the card.

## 0.1.13

- `render_natalcard` is gone and `render_sharecard` takes `type` instead. The
  natal card was published in 0.1.12 as a second endpoint, which split one
  product across two paths for no reason: it is the same card with a different
  subject. `type="natal"` draws it from `birth` alone, `type="synastry"` stays
  the default and still reads both charts.
- 0.1.12 calls `POST /v1/render/natalcard`, which no longer exists. Upgrade.

## 0.1.12

- Added `render_natalcard`, the story-sized card for a single chart. It answers
  an SVG the same way the other document endpoints do, so `output=` writes it
  to a path and omitting that hands back the bytes.
- `render_sharecard` now carries `names` and `lang`. The card could always be
  drawn with real names in a chosen language; the endpoint simply had no field
  for either, so every card published as "Person A" and "Person B" in English.

## 0.1.11

- A rendered table now arrives as text. `query(..., format="box")` answers
  `text/plain`, and the client was handing that back as `bytes`, so printing
  it showed the repr with the box drawing escaped and unreadable. Documents
  are unchanged: a PDF, a PNG, a CSV export and an SVG wheel are still bytes,
  because they are written to files.
- Documented MansionSQL. The `query` endpoint answers SQL over a calculated
  chart, and the README now carries its tables and columns, the hundred-row
  cap, the `SELECT`-only rule, the joins across `natal_a`/`natal_b` and
  `transits`, and every output format.
- Documented that a body arrives under the catalog's category rather than the
  asker's. Ceres is a dwarf planet, so a loop reading only `asteroids` finds
  Pallas, Juno and Vesta and reports Ceres as missing.

## 0.1.10

- `bodies` no longer walks an enormous category in silence. `asteroids` is
  twenty-eight thousand bodies and a hundred and seventy-seven round trips,
  and a program printing nothing for a minute reads as a hung one. The walk
  now stops after the first page and names the size; `confirm_large=True`
  reads it anyway and `on_page` reports progress as it arrives.

## 0.1.9

- Withdrew `planetary_system`. The satellite ephemerides it depended on are
  no longer carried, and a method that cannot answer is worse than one that
  is not there. It will return when the data behind it does.

## 0.1.8

- Replaced the birth data used in the README and the example with a neutral
  one. The previous values were a real person's, which had no business being
  the documented sample.
- Translated the bundled example to English; it ships to every reader of the
  package and was half in another language.

## 0.1.7

- `planetary_system` now covers six planets and twenty-five moons: Mars,
  Jupiter, Saturn, Uranus, Neptune and Pluto. The response names the kernel
  it ran on, and says plainly where that kernel disagrees with JPL Horizons
  rather than leaving a reader to discover it.

## 0.1.6

- Added `planetary_system`, which reads a planet's moons in the three frames
  they legitimately have: where each sits in its own orbit, how far its light
  travelled, and where that orbital phase falls on the natal circle. The three
  are returned apart, with no shared longitude field, because they are
  measured on three different circles.

## 0.1.5

- Every endpoint that answers with a document now takes `output`, on both
  clients. Until now `export_pdf` alone could save itself, and only
  synchronously, so a caller had to remember which of six could.

## 0.1.4

Fixes for defects an independent review measured against 0.1.3.

- `chart_with_custom_body` sent the path template rather than the name, so
  every call reached `/v1/custom-body/{name}` literally. Path parameters are
  now carried by every endpoint kind, not only the query-style ones, and are
  percent-encoded so a name cannot reshape the path it is written into.
- `request` accepted an absolute URL and sent the `X-API-Key` header to
  whatever host it named. It now takes published API paths only, and refuses
  before opening a connection.
- A spent quota answers 429 like a rate limit does, and the client repeated
  it twice more before giving up. A permanent refusal is no longer retried;
  a real rate limit, a 429 with no machine code, and 5xx still are.
- `bodies` returned a partial catalog silently when the page ceiling was
  reached, and would have counted the same rows repeatedly had the API
  stopped advancing. Both now raise rather than look complete.
- The generator formats and lints what it writes, so regenerating no longer
  undoes `ruff format`.

## 0.1.3

- Added `bodies`, which reads whole catalog categories and follows the
  `/v1/chart` paging itself. Reading 890 fixed stars is one call.

## 0.1.2

- Corrected the catalog example in the README: a page is a window over the
  whole selection, so a category can be absent from a page and must be read
  with `.get`.
- Documented the response envelope, `.data` / `.raw` / `.technique`, and
  `reset`.

## 0.1.1

- Install `httpx` with its SOCKS support, so a corporate proxy, a local SOCKS
  proxy or Tor needs nothing further installed.
- Check the API key in the constructor, before the transport is built, so a
  missing key is reported as a missing key rather than as a proxy failure.

## 0.1.0

- First public release. Every published endpoint, synchronous and
  asynchronous, with module-level shortcuts.
