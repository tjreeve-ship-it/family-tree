# Our family tree

An interactive tree of the Reeve, Holliston, Milne and Duval families.

Everything people read comes from one file: `data/family.json`. Change that file and the site updates itself. No coding tools needed.

## Add a photo of a person

1. Open the `photos` folder, choose **Add file**, then **Upload files**. Use a simple name such as `roberta-1955.jpg`.
2. Open `data/family.json`, tap the pencil, and find the person.
3. Add a line for the round picture in the tree, and one for the photos on their page:

```json
"portrait": "roberta-1955.jpg",
"photos": [
  { "file": "roberta-1955.jpg", "caption": "Roberta in Edmonton, about 1955" }
],
```

4. Choose **Commit changes**. The site updates in a minute or two.

## Add someone's voice

Voice Memos on an iPhone saves `.m4a` files, which work as they are. Keep each clip to a few minutes.

1. Upload the clip to the `voices` folder, with a simple name such as `louise-gunnar.m4a`.
2. In `data/family.json`, add this inside the person's entry:

```json
"voices": [
  { "file": "louise-gunnar.m4a", "title": "Louise on growing up in Gunnar, Christmas 2026" }
],
```

A player shows up on their page, and they appear under "Hear their voices" on the front screen. This site is public, so check with the person first.

## Add a fact or a good story

Inside the person's entry:

Write exact dates as `Born May 9, 1931` or `Died June 17, 2021` and mark the person `"deceased": true`, and the date shows up on its own under On this day.

- `facts` is the list under "What we know".
- `cool` is the highlighted story. It also puts a star on them in the tree.
- `wedding` holds `to`, `date` and `place`.
- `likely: true` draws a dashed circle. Delete it once a match is proven.

## Add a newspaper clipping, wedding notice or letter

Add an entry to `records`:

```json
{ "title": "Wedding notice, Edmonton Journal", "kind": "Newspaper", "year": 1955,
  "url": "https://...", "people": ["rmilne", "roberta"], "note": "What it says, in a line." }
```

It shows up on the Records tab and on each person listed.

## Add a person

Copy an existing entry in `people`, give it a new short id, and set `parents` to the ids of their mother and father.

```json
"emma": { "name": "Emma Reeve", "sub": "", "relation": "Niece", "group": "Next generation",
  "facts": ["Child of Karl Reeve."], "source": "Tyson", "parents": ["gKarl"], "line": "reeve" }
```

## Change the journey or the 1600s trails

`journey` is the list of steps in the animated map. Each `from` and `to` is an id from `places`. `trails` holds the older leads on the Summary tab. If one is proven, add the ancestors to `people` and delete the trail.

## If the page says the data didn't load

There is usually a missing comma or quote in `family.json`. Paste the file into jsonlint.com to find it.

## Credits

Map outlines: Natural Earth, public domain. Place photos: Wikimedia Commons, credited in the app.
