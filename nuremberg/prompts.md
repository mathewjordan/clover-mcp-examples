# Hermann Göring on film at Nuremberg

One conversation with Claude, on December 22, 2026: Claude Sonnet 5.6 in Claude Desktop, with
[Clover's](https://clover.iiif.library.northwestern.edu/) MCP server, version 4.16.5. The questions
were planned beforehand, and a second Claude session asked them. The page is
[online here](https://mathewjordan.github.io/clover-mcp-examples/nuremberg/).

## What was asked, and what came back

1. > A new subject, for a different seminar: find film of Hermann Göring at the Nuremberg trials. Look for an archive that lists what's in each shot. Tell me who holds each film and whether I can reuse it, and show me the best one.

   An Army reel from the National Archives, ready to play, and a table of six sources. The United
   States Holocaust Memorial Museum's pages wouldn't load for Claude, so it linked to them.

2. > Show me these five together, oldest first, with the date of each: https://collections.ushmm.org/search/catalog/irn1001596, irn1002374, irn1001589, irn1002375 and irn1000187.

   Copies of three. Given the addresses of the museum's files, Claude showed all five in order.

3. > In the close-ups from May 1946, when do we first see him? Open the film there, and mark him.

   The film, open at two seconds. Claude drew no box, because it can't see a film's pictures, and it
   said so.

4. > In the reel where the defendants plead, which one is he when he stands up? Go by the archive's shot list.

   The man who stands and starts to read a statement, at 5:11.

5. > Mark him in every sequence where the shot lists put him in the picture, in all five films. There's a still from each moment in the nuremberg folder, named by its film and time. Give each one the archive's own words.

   Nineteen sequences, sixteen with a box on him. In the other three he's heard and not seen. Most of
   the words weren't the archive's, and Claude said which.

6. > Lay it out so I can go from one sequence to the next, with the film large and the archive's words beside it.

   One sequence at a time, then, asked again, all nineteen in a list beside the film.

7. > Put the date and the film's name on each sequence, and keep them in date order.

   Both, on every one, with nothing else changed.

8. > Give me index.html and clover-layout.json for this page. Save them in a new folder called nuremberg-film.

   The two files.

9. > I've put the museum's own shot lists in the nuremberg folder, as shot-lists.txt. Check every sequence against them. Then, on each, say in one plain sentence of your own what he's doing there, and link to that film's record. The first one from March 14 opens on a black screen, so start it at 0:02. The museum dates the first film November 20; if you keep the 21st, say why on the page. Put the title over everything and the museum's credit under it all, then give me both files again, in a new folder called goering-on-film.

   All of it, and the page here but for the changes below.

## Changed by hand

- Claude also put each shot list's own lines on the page. They're the museum's words, so they came
  off. The link under each sequence goes to the record that has them.
- Each box says "Hermann Göring" in their place.
- The page says that the films have no captions.

## Good to know

- **Which man he is** comes from the museum's shot lists, and from
  [a captioned photograph](https://collections.ushmm.org/search/catalog/pa1140383) that gives his seat
  in the dock. Every box was checked on the film.
- **Each box lasts two seconds,** because he moves.
- **The first film's date:** the museum's record says November 20, 1945. The defendants pleaded on
  November 21, so the page says the 21st, and why.
- **The films have sound, and there are no captions here.** Someone who can't hear them has only the
  sentence under each sequence.
- **Five films, not all of them.** The museum holds many more of the trial.
- **The films** play from the museum. To the best of its knowledge they're in the public domain, and it
  asks for no permission to use them.

## The files

- `index.html` is the page. It works by itself, and takes Clover and the films from the web.
- `clover-layout.json` is the page's layout. Attach it to a conversation with Claude to change the
  page.
- `manifest.json` is the Manifest Claude made, for any IIIF viewer. Its own addresses were changed to
  the ones it has here.
