## General Rules

* Every call to the API can include information about the expected format:
    * specified in the extension (`.json`, `.xml`, `.csv`)
    * otherwise, in the `accept` header of the request (the extension overrides that parameter)
* 404 Not Found:
    * a page not found will yield you a 404
    * if you try to access the data of a commander that doesn't exist, you'll get a 404
* 400 Bad Request:
    * if you request a file format not supported when specifying it via the extension
    * if a parameter cannot be parsed


## Reference Data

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