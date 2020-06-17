# [How to edit files in another user's repository](https://help.github.com/articles/editing-files-in-another-user-s-repository/)

# [Contributing to localization](https://github.com/msarilar/EDEngineer/wiki/Helping-With-The-Localization)

* Localization file is here : https://github.com/msarilar/EDEngineer/blob/master/EDEngineer/Resources/Data/localization.json
* If a translation is not provided for a given text, then the english version is used (which could be what you want in some case, no need to copy-paste the english text into your localization)
* Localization update example: this is an update of russian localization PR : https://github.com/msarilar/EDEngineer/pull/318/files
* New language example: this is the brazilian localization PR : https://github.com/msarilar/EDEngineer/pull/268/files
* Don't forget to create a pull request

# Build Dependencies

* EDEngineer has a dependency on the [Windows 8.1 SDK](https://developer.microsoft.com/en-us/windows/downloads/sdk-archive/)

# Contributing to missing blueprints

1. First, verify that the blueprint actually exists in game (sometimes other sources can be wrong)
2. Then update the blueprints file I curated for the application : https://github.com/msarilar/EDEngineer/blob/master/EDEngineer/Resources/Data/blueprints.json

You'll see that it's a simple array of objects separated by commas, and they're pretty straightforward:

```
  {
    "Type": "Plasma Accelerator",
    "Name": "Short Range Blaster",
    "Engineers": [
      "Zacariah Nemo",
      "Bill Turner"
    ],
    "Ingredients": [
      {
        "Name": "Modified Consumer Firmware",
        "Size": 1
      },
      {
        "Name": "Nickel",
        "Size": 1
      },
      {
        "Name": "Insulating Membrane",
        "Size": 1
      }
    ],
    "Effects": [
      {
        "Effect": "+27%",
        "Property": "Damage",
        "IsGood": true
      },
      {
        "Effect": "-10%",
        "Property": "Maximum Range",
        "IsGood": false
      }
    "Grade": 2
  }
```
You just have to be careful with the names (ingredients, type, engineers) and use the exact same as other blueprints (same casing, no dashes etc..)

3. Make sure you do not use TABs (use spaces instead) and the indentation of the file is correct

4. Create a pull request