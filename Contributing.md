# Contributing to missing blueprints

1. First, verify that the blueprint actually exists in game (sometimes other sources can be wrong)
2. Then update the blueprints file I curated for the application : https://github.com/msarilar/EDEngineer/blob/master/EDEngineer/Resources/Data/blueprints.json
You'll see that it's a simple array of objects separated by commas, and they're pretty straightforward:

`  {`
    `"Type": "Plasma Accelerator",`
    `"Name": "Short Range Blaster",`
    `"Engineers": [`
      `"Zacariah Nemo",`
      `"Bill Turner"`
    `],`
    `"Ingredients": [`
      `{`
        `"Name": "Modified Consumer Firmware",`
        `"Size": 1`
      `},`
      `{`
        `"Name": "Nickel",`
        `"Size": 1`
      `},`
      `{`
        `"Name": "Insulating Membrane",`
        `"Size": 1`
      `}`
    `],`
    `"Effects": [`
      `{`
        `"Effect": "+27%",`
        `"Property": "Damage",`
        `"IsGood": true`
      `},`
      `{`
        `"Effect": "-10%",`
        `"Property": "Maximum Range",`
        `"IsGood": false`
      `}`
    `"Grade": 2`
  `}`
You just have to be careful with the names (ingredients, type, engineers) and use the exact same as other blueprints (same casing, no dashes etc..)
3. Create a pull request (https://help.github.com/articles/editing-files-in-another-user-s-repository/)