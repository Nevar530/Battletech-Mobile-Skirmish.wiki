Power-user knobs & community content.

Preset Format (JSON)
`{`
  `"meta": { "cols": 31, "rows": 17, "hexSize": 120 },`
  `"data": [`
    `{ "q":0, "r":0, "h":0, "ter":0, "cov":0 }`
  `],`
  `"tokens": [`
    `{ "id":"t1","q":5,"r":10,"label":"GRF-1N","colorIndex":1,"angle":0,"scale":1 }`
  `],`
  `"mechMeta": {`
    `"t1": { "name":"Griffin 1N","pilot":"Gray","team":"Alpha" }`
  `}`
`}`


q/r: axial hex coords

h: height (negatives allowed)

ter: terrain index

cov: 0 None / 1 Light / 2 Medium / 3 Heavy

Add files under presets/ and register in presets/index.json.

Mech Auto-complete

Edit assets/mechs.json (id + name pairs) to extend suggestions.

## House rules

You can fork and adjust terrain lists, cover behavior, etc.

Next: [[Development & Architecture]]