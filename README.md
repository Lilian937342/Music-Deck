# Music-Deck
A deck for music training

## Rhythm cell visualizer

From the project directory, open the app locally with:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000`. The page loads VexFlow from jsDelivr, so an
internet connection is required. Paste the JSON array printed by
`utils/generate.ts` into the input and select **Load rhythms** (or open a JSON
file containing that output).
