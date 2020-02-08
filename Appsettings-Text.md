Text settings allow to configure behavior of generating text on cards.

## Icons
Icons is a dictionary (key-value) of images, which will replace texts if content match a key. Eg. instead of text `"Play an <icon>diamond</icon> card to deal 2 extra hits"`, if in icons dictionary exists entry `"<icon>diamond</icon>": icons/diamond.png` and file icons/diamond.png exists and is similar to: ♦, then printed text on a card will be looked like: `"Play an ♦ card to deal 2 extra hits"`

## ShortestAloneWords
A minimum length of a word, which is allowed at the end of line. If shorter is at the end of line, it will be moved to the next line.

# Example
Example text part of appsettings.json file is presented below:
```
"Text": {
  "Icons": {
    "<icon>discard</icon>": "cards/types/discard.png",
    "<icon>bleeding</icon>": "cards/effects/bleeding.png",
    "<icon>hit</icon>": "cards/attack/hit.png"
  },
  "ShortestAloneWords": 3
}
```