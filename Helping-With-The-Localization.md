The localization file contains every string of character that should be translated: https://github.com/msarilar/EDEngineer/blob/master/EDEngineer/Resources/Data/localization.json

You will find the available languages on top and then blocks like this one:

```json
"Propulsion Elements": {
  "es": null,
  "pt": "Elementos de propulsão",
  "de": "Antriebselemente",
  "fr": null,
  "ru": null,
  "pl": null
},
```

Whenever `Propulsion Elements` is supposed to be displayed in the UI, EDEngineer will translate it according to the selected language.

In this case the user will see `Antriebselemente` if they picked German. On the other hand, the text won't be translated if they selected French as the translation is `null` (note: *not* `"null"`).

It can be okay to leave it `null` if you do not intend to translate a specific text.

Pull Requests are welcome (you can edit the file in your browser and submit one if you don't want to use `git`).

Example of a localization Pull Request: https://github.com/msarilar/EDEngineer/pull/254/files