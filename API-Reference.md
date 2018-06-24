

## General Rules

* Every call to the API can include information about the expected format:
    * specified in the extension (`.json`, `.xml`, `.csv`)
    * otherwise, in the `accept` header of the request (the extension overrides that parameter)
* Every call to the API can include the requested language in the query:
	* `http://localhost:XXXX/{path}.{extension}?lang=de` will output the result in german
	* use `/languages` route to get the list of available languages
* 404 Not Found:
    * an unknown route will yield you a 404
    * if you try to access the data of a commander that doesn't exist, you'll get a 404
* 400 Bad Request:
    * if you request a file format not supported when specifying it via the extension
    * if a parameter cannot be parsed

# PATCH

It's possible to increase/decrease the shopping list using Coriolis GUIDs and a PATCH call to the shopping-list endpoint:

```csharp
var url = "http://localhost:44405/CommanderName/shopping-list";

using(var client = new HttpClient())
{
	var method = new HttpMethod("PATCH");
	var content = new MultipartFormDataContent();
	content.Add(new StringContent("fe30a1a0-3644-4411-af1f-59bae0a565b9"), "uuid");
	content.Add(new StringContent("1"), "size");
	var request = new HttpRequestMessage(method, new Uri(url))
	{
		Content = content
	};
	
	client.SendAsync(request); // HTTP204
}
```

# GET

## Reference Data

### `/languages` : all the languages available and their information (translation progress for example)

### Sample Json:

	{
		"en": {
			"TwoLetterISOLanguageName": "en",
			"Name": "English",
			"Ready": true,
			"Progress": 100.0,
			"NotReadyWarning": "This translation is incomplete ! If you select it, only parts of the application will be translated. Everything that hasn't been translated yet will be displayed in English."
		}
	}
	
### Sample Xml:

	<root>
		<item>
			<en>
				<TwoLetterISOLanguageName>en</TwoLetterISOLanguageName>
				<Name>English</Name>
				<Ready>true</Ready>
				<Progress>100</Progress>
				<NotReadyWarning>
					This translation is incomplete ! If you select it, only parts of the application will be translated. Everything that hasn't been translated yet will be displayed in English.
				</NotReadyWarning>
			</en>
		</item>
	</root>

### `/ingredients` : all the ingredients used in blueprints in an array

#### Sample Json:

	[{
	  "Name": "Aberrant Shield Pattern Analysis",
	  "Rarity": "Rare",
	  "FormattedName": "aberrantshieldpatternanalysis",
	  "Kind": "Data",
	  "OriginDetails": [
		"Ship scanning (combat ships)",
		"Mission reward"
	  ]
	}]

#### Sample Xml:

	<root>
	  <item>
		<Name>Aberrant Shield Pattern Analysis</Name>
		<Rarity>Rare</Rarity>
		<FormattedName>aberrantshieldpatternanalysis</FormattedName>
		<Kind>Data</Kind>
		<OriginDetails>Ship scanning (combat ships)</OriginDetails>
		<OriginDetails>Mission reward</OriginDetails>
	  </item>
	</root>

### `/blueprints` : exhaustive list of blueprints and their ingredients

#### Sample Json:

	[
	  {
		"Type": "Plasma Accelerator",
		"Name": "Short Range Blaster",
		"Engineers": [
		  "Zacariah Nemo",
		  "Bill Turner"
		],
		"Ingredients": [
		  {
			"Entry": {
			  "Data": {
				"Name": "Nickel",
				"Rarity": "VeryCommon",
				"FormattedName": "nickel",
				"Kind": "Material",
				"OriginDetails": [
				  "Surface prospecting",
				  "Mining",
				  "Mining (ice rings)"
				]
			  },
			  "Count": 25
			},
			"Size": 1
		  }
		],
		"Grade": 1
	  }
	]
	
#### Sample Xml:

	<root>
		<item>
			<Type>Plasma Accelerator</Type>
			<Name>Short Range Blaster</Name>
			<Engineers>Zacariah Nemo</Engineers>
			<Engineers>Bill Turner</Engineers>
			<Ingredients>
				<Entry>
					<Data>
						<Name>Nickel</Name>
						<Rarity>VeryCommon</Rarity>
						<FormattedName>nickel</FormattedName>
						<Kind>Material</Kind>
						<OriginDetails>Surface prospecting</OriginDetails>
						<OriginDetails>Mining</OriginDetails>
						<OriginDetails>Mining (ice rings)</OriginDetails>
					</Data>
					<Count>25</Count>
				</Entry>
				<Size>1</Size>
			</Ingredients>
			<Grade>1</Grade>
		</item>
	<root>
	
### `/commanders` : list of all available commanders on this computer

#### Sample Json:

	["Hg"]
	
#### Sample Xml:

	<root>
		<item>Hg</item>
	</root>
	

## Commander Data

### `/{Commander}/cargo` : all the cargo of the requested commander
### `/{Commander}/materials` : all the materials of the requested commander
### `/{Commander}/data` : all the data of the requested commander
### `/{Commander}/commodities` : all the commodities of the requested commander

#### Sample Json:

	[
	  {
		"Kind": "Data",
		"Name": "Aberrant Shield Pattern Analysis",
		"Count": 29
	  }
	]
	
#### Sample Xml:
	
	<root>
		<item>
			<Kind>Material</Kind>
			<Name>Heat Conduction Wiring</Name>
			<Count>8</Count>
		</item>
	</root>
	
### `/{Commander}/shopping-list` : shopping list of the requested commander

#### Sample Json:

	[
	   {
		  "Blueprint":
		  {
			 "BlueprintName":"Short Range Blaster",
			 "Type":"Plasma Accelerator",
			 "Grade":4
		  },
		  "Count":1
	   }
	]
	
#### Sample Xml:

	<root>
	  <item>
		<Blueprint>
		  <BlueprintName>Short Range Blaster</BlueprintName>
		  <Type>Plasma Accelerator</Type>
		  <Grade>4</Grade>
		</Blueprint>
		<Count>1</Count>
	  </item>
	</root>

### `/{Commander}/operations` : all the operation events of the requested commander
### `/{Commander}/operations?last={time}` : all the operation events of the requested commander that happened after the requested time

`{time}` parameter is expected to be ISO8601 compliant, for example `2016-11-13T20:48:32Z`

#### Sample Json:

	[
	  {
		"Timestamp": "2016-10-25T17:30:59Z",
		"JournalOperation": {
		  "DataName": "Decoded Emission Data",
		  "Size": -20,
		  "JournalEvent": "MaterialDiscarded"
		}
	  }
	]

#### Sample Xml:

	<root>
		<item>
			<Timestamp>2016-10-25T17:30:59Z</Timestamp>
			<JournalOperation>
				<DataName>Decoded Emission Data</DataName>
				<Size>-20</Size>
				<JournalEvent>MaterialDiscarded</JournalEvent>
			</JournalOperation>
		</item>
	</root>