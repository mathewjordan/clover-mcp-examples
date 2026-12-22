# Down the Tōkaidō with Hokusai

One conversation with Claude, on December 21, 2026: Claude Opus 5.6 in Claude Desktop, with
[Clover's](https://clover.iiif.library.northwestern.edu/) MCP server, version 4.16.5. The questions
were planned beforehand, and a second Claude session asked them. The page is
[online here](https://mathewjordan.github.io/clover-mcp-examples/tokaido/).

## What was asked, and what came back

1. > Show me Hokusai’s Thirty-six Views of Mount Fuji in Clover: https://iiif-understory.dc.library.northwestern.edu/published/presentation/collection/thirty-six-views-of-mount-fuji/collection.json

   All 46 prints, open in the Gallery.

2. > Put The Great Wave off Kanagawa beside Fine Wind, Clear Morning.

   The two prints side by side, each to zoom and move by itself.

3. > Where is Mount Fuji in The Great Wave? Mark it on the print.

   The print, with a box around the small white peak. Claude looked at the picture first.

4. > Which of these prints were made along the Tōkaidō? List them in the order a traveler would meet them, with each station’s number, and say which you’re unsure of.

   Twelve prints in travel order, each with its station and how sure Claude was of it, and the
   six it left out, with why.

5. > Tell the story of that road in one layout, in ten prints from Nihonbashi to Fujimigahara. Title it Down the Tōkaidō with Hokusai. Show one print at a time, with a pager under it. Beside it, put the print’s title, a sentence of yours about the people in it, and a map of the road with a line through all ten places.

   Claude looked at all ten pictures, then made a IIIF Manifest of them, with a sentence and a
   place for each and a line for the road, and showed it in that layout.

6. > Give the print the whole width, and put the words and the map under it.

   The same Manifest in a new arrangement.

7. > The ten prints are in this folder, each 1,000 pixels wide and named for its place. On each one, mark the person your sentence is about.

   One annotation on each print, around the person or people its sentence is about.

8. > Give me this page’s files, index.html and clover-layout.json.

   The two files here. Together they were too long for Clover to export in one answer, so Claude
   wrote them itself in Clover's format. Exported one at a time, Clover gives the same page.

## Good to know

- **The sentences are Claude's,** written from the pictures. Checked against the prints afterward,
  three go a little past what's shown. At Hodogaya the bearer's hand is on his leg, not his sandal,
  and the groom looks toward the mountain, not back at it. At Nakahara the peddler is on the road
  behind the woman, not meeting her. At Ejiri one small figure isn't holding a hat.
- **The map is simplified.** Claude placed the ten points and drew the line from what it knows,
  not from a survey.
- **Tago Bay's place is disputed.** The map puts it on the coast near Yoshiwara, and the print's
  title names Ejiri, the next stop.
- **Two stops are a little off the road.** Nakahara is about 2 km from it, probably on a road
  pilgrims took to Mount Ōyama. Fujimigahara is about 4 km from it, in Nagoya.
- **The prints** come from [Understory](https://iiif-understory.dc.library.northwestern.edu/published/presentation/collection/thirty-six-views-of-mount-fuji/collection.json),
  published by Northwestern University Libraries. Each shows the credit of the museum or library
  that holds it.

## The files

- `index.html` is the page. It works by itself, and takes Clover and the prints from the web.
- `clover-layout.json` is the page's layout. Attach it to a conversation with Claude to change the
  page.
- `manifest.json` is the Manifest Claude made, for any IIIF viewer. Its own addresses were changed
  to the ones it has here.
