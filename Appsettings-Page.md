Page settings allow to configure layout of generated pdf files. There are few parameters to configure it.

## Size
A value of PageSize could be **A0** to **A6** of [standard ISO A series format](https://en.wikipedia.org/wiki/Paper_size#A_series).

## Orientation
A value of PageOrientation could be **Portrait** or **Landscape**.

## MarginPts
A size of page margins, equals for top, bottom, left and right in points (1/72 of inch).

## CardsMarginPts
A size of a space between cards, equals for tob, bottom, left and right in points (1/72 of inch). For easy printing and cutting, margin of size 1pt is suggested.

# Example

Example page part of appsettings.json file is presented below:
```
"Page": {
  "Size": "A4",
  "Orientation": "Portrait",
  "MarginPts": 20,
  "CardsMarginPts": 1
}
```