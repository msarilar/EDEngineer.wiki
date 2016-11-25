## General Rules

Every call to the API can include information about the expected format:
* specified in the extension (`.json`, `.xml`, `.csv`)
* otherwise, in the `accept` header of the request (the extension overrides that parameter)

## Reference Data

* `/ingredients` : all the ingredients used in blueprints in an array

Sample Json:
`[{`
  `"Name": "Aberrant Shield Pattern Analysis",`
  `"Rarity": "Rare",`
  `"FormattedName": "aberrantshieldpatternanalysis",`
  `"Kind": "Data",`
  `"OriginDetails": [`
    `"Ship scanning (combat ships)",`
    `"Mission reward"`
  `]`
`}]`

Sample Xml:
`<root>`
  `<item>`
    `<Name>Aberrant Shield Pattern Analysis</Name>`
    `<Rarity>Rare</Rarity>`
    `<FormattedName>aberrantshieldpatternanalysis</FormattedName>`
    `<Kind>Data</Kind>`
    `<OriginDetails>Ship scanning (combat ships)</OriginDetails>`
    `<OriginDetails>Mission reward</OriginDetails>`
  `</item>`
`</root>`

* `/blueprints`
* `/commanders`