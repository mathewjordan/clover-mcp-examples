# James Turner, organizing and teaching

One conversation with Claude, on December 21 and 22, 2026: Claude Sonnet 5.6 in Claude Desktop, with
[Clover's](https://clover.iiif.library.northwestern.edu/) MCP server, version 4.16.5. The questions
were planned beforehand, and a second Claude session asked them. The page is
[online here](https://mathewjordan.github.io/clover-mcp-examples/james-turner/).

## What was asked, and what came back

1. > Find photographs of James Turner, who led the 1968 takeover of Northwestern's Bursar's Office and founded Africana studies at Cornell. I want him in the middle of things, with other people: negotiating, speaking to the press, teaching, greeting guests. Use several sources. For each, give me its caption word for word, who holds it, and a link.

   A list from Northwestern's archives and websites, the Cornell Chronicle, the Amsterdam News and
   two more, each with its caption, its holder and a link.

2. > Show me Northwestern's in Clover: https://api.dc.library.northwestern.edu/api/v2/search/works?query=%22James%20Turner%22&size=40&as=iiif

   All 26 works, open in the Gallery. Claude said the first, a recording, was by a different James
   Turner. Told that its record names him, it looked again and agreed.

3. > In which of these is he with other people, and which person is he? Go only by captions and records, and tell me where they don't say.

   Where he stands in each, by its caption. It first said that captions on Northwestern's 1968
   website don't say who is who. Asked to check again, it found that he's third from the left.

4. > Northwestern Magazine's photograph is in the turner folder, as magazine.jpg. Show it in Clover, and mark James Turner.

   The photograph, with a box around the man at the center, where the caption puts him.

5. > The exhibit's photograph and the Daily Sun's of him greeting guests are there too, as exhibit.jpg and daily-sun.jpg. Put all three in one Manifest, each with its caption, its holder and a link. Mark James Turner in each, going by what its caption says.

   One Manifest of the three, with a box on him in each.

6. > I'm publishing this at https://mathewjordan.github.io/clover-mcp-examples/james-turner/manifest.json, with only the two photographs Northwestern published. Use that address in its ids, and give me the file.

   `manifest.json`, with those two photographs and their marks.

7. > It's online. Now make one annotation collection of James Turner, across that Manifest and these at Northwestern: the two called James Turner and the Press, the one with Dean Hinz where he stands above the crowd, and his 1973 lecture. Show it in the Gallery.

   Seven pictures in the Gallery, one for each mark. Two photographs of the lecture have the same
   title, so Claude took both and said so.

8. > Give me index.html, clover-layout.json and annotation-collection.json, for the same address.

   The three files here.

9. > The two press pictures have the same title, and so do the two lectures. Give every picture a short title of its own, from what's happening in it, and leave out how you marked him. Then give me the three files again.

   The same seven marks, each with its own title.

## Good to know

- **The titles are Claude's,** from what each picture shows. The holders' own titles are under
  them, and those are the ones to cite.
- **How he was marked.** Two marks go by a caption or a description, and two by the title, as he's the
  lecturer. In the other three the record doesn't say which figure he is, so Claude went by the
  jacket and sweatshirt he wears in the captioned photograph from the same day. All five marks on
  the Archives' photographs are on the man marked in
  [Clover's own annotations of James Turner](https://clover.iiif.library.northwestern.edu/annotations/james-turner.json).
- **Who holds the second photograph** isn't said on its page. Claude took it to be Northwestern's
  University Archives, and the Manifest says that's inferred.
- **The photographs** stay with Northwestern Magazine, Northwestern's website on the 1968 takeover,
  and [Northwestern University Libraries](https://dc.library.northwestern.edu/). The Cornell Daily
  Sun's was shown in the conversation only.

## The files

- `index.html` is the page. It works by itself, and takes Clover and the photographs from the web.
- `clover-layout.json` is the page's layout. Attach it to a conversation with Claude to change the
  page.
- `annotation-collection.json` is the collection Claude made: seven marks across six Manifests. Any
  IIIF viewer that reads one can open it.
- `manifest.json` is the Manifest Claude made for the two photographs that had none.
