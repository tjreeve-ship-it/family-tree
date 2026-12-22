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

## Add a fact or a good story

Inside the person's entry:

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

## If the page says the data didn't load

There is usually a missing comma or quote in `family.json`. Paste the file into jsonlint.com to find it.

## Credits

Map outlines: Natural Earth, public domain. Place photos: Wikimedia Commons, credited in the app.
