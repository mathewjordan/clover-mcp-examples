# Hemingway in Italy, 1918

One conversation with Claude, on December 22, 2026: Claude Opus 5.6 in Claude Desktop, with
[Clover's](https://clover.iiif.library.northwestern.edu/) MCP server, version 4.16.5. The questions
were planned beforehand, and a second Claude session asked them. The page is
[online here](https://mathewjordan.github.io/clover-mcp-examples/hemingway-1918/).

## What was asked, and what came back

1. > A new subject, and nothing to do with the files in this folder: I'm writing about Ernest Hemingway's months in Italy in the First World War. Find photographs of him there in 1918, when he was a Red Cross ambulance driver. Look in libraries and archives, and show me the best ones together. For each, give me its caption word for word, who holds it, and a link.

   Six photographs of him in the Gallery, from the John F. Kennedy Library and the Library of
   Congress, with a table of captions, holders and links.

2. > Now find Red Cross photographs from the same year of the places he was: Schio, the Piave, Bassano and Genoa. Keep them apart from the ones he's in.

   A second Gallery, of nine pictures of places. None of the captions named Schio or Bassano, and
   Claude said so.

3. > When and where was he wounded? Show me on a map.

   The night of July 8, 1918, at Fossalta di Piave, with its point on a map.

4. > Open the one where he's alone on crutches. Where was it taken, and how do we know?

   The photograph, and its album's caption, which gives the hospital's street in Milan.

5. > List his stops in order, from landing in France to sailing home. Date each one, say what it rests on, and tell me where the sources disagree.

   A table from Bordeaux to Genoa, each stop with its date, its source and how firm it is.

6. > Tell it one stop at a time, in a layout called Hemingway in Italy, 1918. Make the picture large, with the place and date over it and two sentences under it. Beside it, put a map with a line through all the stops.

   Thirteen stops in one layout, with the map beside them and a pager under the words.

7. > The map is too far out. Keep it to Italy, and light up the stop I'm on.

   The same layout, with the map closer in. To do that, Claude took Bordeaux and Paris off the map.

8. > Give me this page's files, index.html and clover-layout.json. Save them in a new folder called hemingway-1918.

   The two files here.

## Good to know

- **The sentences are Claude's,** from the sources it read: libraries and museums, and one article on
  Hemingway in Milan's hospitals. It read no letters or service records itself.
- **Not every picture shows the stop at that time.** Bordeaux's is from October 1918, and Paris's from
  December. The ambulance photograph's record doesn't say where it was taken, and the trench on the Piave isn't
  identified as Fossalta. Stresa's view is from the 1890s, and Treviso's is later. The caption under
  each says what it is.
- **Some dates are estimates.** The day he landed at Bordeaux is worked out from a sailing date. The
  Kennedy Library puts his sailing from Genoa later in January than others do.
- **The map's lines are straight,** from stop to stop. They aren't the way he traveled.
- **The photographs** come from the [Library of Congress](https://www.loc.gov/collections/american-national-red-cross/),
  and from Wikimedia Commons, which has the Kennedy Library's.

## The files

- `index.html` is the page. It works by itself, and takes Clover, the map and the photographs from
  the web.
- `clover-layout.json` is the page's layout. Attach it to a conversation with Claude to change the
  page.
- `manifest.json` is the Manifest Claude made, for any IIIF viewer. Its own addresses were changed to
  the ones it has here.
