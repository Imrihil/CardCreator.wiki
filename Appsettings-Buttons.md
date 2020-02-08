Buttons settings allow to configure available buttons in Main Window on start of the application. It is an array of buttons properties. Every entry of button properties, creates an extra line of 2 buttons in main window - one button for generating cards as pngs and the second for generating pdf file from a given template. After launching application, if configured template exists, buttons are enabled, else not.

## File
A path to a card's template.

## Generate
A name of generating cards button.

## Pdf
A name of preparing pdf button.

# Example
Example buttons part of appsettings.json file is presented below:
```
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
]
```