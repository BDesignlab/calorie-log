# Calorie Log

I made this because I'm terrible at counting calories. Scan a barcode, say how much you ate, and let the app do the math.

**Try it:** https://bdesignlab.github.io/calorie-log/

## What it does

- Scans food barcodes with your phone camera, or from a photo
- Tracks calories, protein, carbs and fat against your own goals
- Tracks sodium, fiber, added sugar, vitamins C and D, calcium, iron and potassium
- Lets you add foods by hand and re-add recent ones
- Records daily steps (typed in)

## How to use it

1. Open the link on your phone and allow camera access.
2. Tap **My goals** and set your daily calories and macro split.
3. Tap **Scan barcode**, check the numbers against the label, and add it to your log.

To use it like an app, add it to your Home Screen.

## Your data

There are no accounts. Your log and goals are saved in your own browser, so clearing website data erases them, and they don't sync between devices. Looking up a food sends its barcode number to Open Food Facts.

## Good to know

- Food data comes from [Open Food Facts](https://world.openfoodfacts.org), a volunteer-run database (Open Database License). It can be wrong or incomplete.
- A `+` next to a total means at least one food didn't list that nutrient.
- Nutrient targets are U.S. daily values for a 2,000-calorie diet.
- This is a personal project, not medical or dietary advice.

## Built with

One HTML file, plain JavaScript and [html5-qrcode](https://github.com/mebjas/html5-qrcode).

## Ideas for later
- Automatic step syncing with the Pacer app
- Search for foods by name
