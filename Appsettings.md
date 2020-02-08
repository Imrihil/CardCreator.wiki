Appsettings.json file allows to configure MainWindow layout as well as some basic values and default values of configurable parameters.

# Buttons settings

Buttons settings allow to configure available buttons in Main Window on start of the application. More details available on [buttons page](https://github.com/Imrihil/CardCreator/wiki/Appsettings-Buttons).

# Page settings

Page settings allow to configure layout of generated pdf files. More details available on [wiki page about page's settings](https://github.com/Imrihil/CardCreator/wiki/Appsettings-Page).

# Text settings

Text settings allow to configure behavior of generating text on cards. More details available on [text page](https://github.com/Imrihil/CardCreator/wiki/Appsettings-Text).

# Other settings

There are also few basic settings without special category:

## Dpi

A default value of DPI parameter, which is used to generating pdf file based on choosen card images. The bigger value, the smallest cards but with higher quality are added to prepared pdf file. In the **CardCreator** application Dpi means how many pixel will be placed in a line within the span of 1 inch.

## ImageCacheTimeout

A number of seconds of keeping loaded images in cache. The bigger time is set, the faster generating cards is, but also the longer time of loading new images after external change will be.

## Language

The language parameter is used to establish language of application. Available languages:
* en-US,
* pl-PL.

# Example

Example appsettings.json file is presented below:
```
{
  "Buttons": [
    {
      "File": "skills/_skills.xlsx",
      "Generate": "Generate skills",
      "Pdf": "Prepare skills pdf"
    },
    {
      "File": "equipment/_equipment.xlsx",
      "Generate": "Generate equipment",
      "Pdf": "Prepare equipment pdf"
    }
  ],
  "Page": {
    "PageSize": "A4",
    "PageOrientation": "Portrait",
    "PageMarginPts": 20,
    "CardsMarginPts": 1
  },
  "Text": {
    "Icons": {
      "<icon>discard</icon>": "cards/types/discard.png",
      "<icon>bleeding</icon>": "cards/effects/bleeding.png",
      "<icon>hit</icon>": "cards/attack/hit.png"
    },
    "ShortestAloneWords": 3
  },
  "Dpi": 143,
  "ImageCacheTimeout": 10,
  "Language": "en-US"
}
```