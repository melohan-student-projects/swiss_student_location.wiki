
This Wiki page describes the data expected by the API

# Fake API
Initially, we wanted to use data from the Immoscout24 API. We ran into problems and eventually decided to generate the data ourselves from a FakeAPI that generates JSON. 


## Real estate

### Paths
| Description  | Paths  |  
|---|---|
| One real estate ad |`GET /realestate/{id}`  |
| All real estate ads  | `GET /realestate`  | 
| All real estate ads in Vaud  |`GET //realestate?address.canton=Vaud`  |
| All real estate equal 800 CHF | `GET /realestate?rental_properties.rent=700` |
| Combinations of the criteria listed above | `GET /realestate?rental_properties.rent=1200&address.canton=Geneva&rental_properties.type=studio` | 


### Data 
Below is the complete structure of a property advertisement.
We consider that we can submit a request according to these criteria:
Zone             : `canton`, `zip`, `street`, `real estate near a school address`
Rental properties: `availability_date`, `type`, `surface`, range between two `rent`, `furnished`, `parking_available`, `flat_sharing`

```JSON
{
  "id" : 1,
  "advertisement": {
    "contact": "jane.doe@example.com",
    "ad_date": "02-03-2023",
    "real_estate_date": "01-05-2023",
    "author": "COGESTIM SA"
  }
  "address": {
    "canton": "Vaud",
    "zip": "1450",
    "city" : "Sainte-Croix",
    "street": "Rue du Midi",
    "postcode": "8"
  },
  "coordinates": {
    "longitude": "41.40338",
    "latitude": " 2.17403"
  },
  "rental_properties": {
   "status": "available",
"availability_date": "01-05-2023",
"type": "studio",
"description": "Les charges comprennent 50CHF pour l'abonnement internet et la TV.",
"surface": 25,
"rooms": 1.5,
"furnished": true,
"rent": 700,
"charges": 200,
"flat_sharing": false,
"kitchen_equipped": true,
"bathroom_private": true,
"laundry": true,
"internet": true,
"balcony": true,
"celler": true,
"pets": true,
"accessibility": true,
"airconditioning": true,
"parking_available": true,
"parking_rent": 100
  },
"photos": [
"[/src/assets/images/photos/apartment1_1.jpg](http://localhost:3000/src/assets/images/photos/apartment1_1.jpg)",
"[/src/assets/images/photos/apartment1_2.jpg](http://localhost:3000/src/assets/images/photos/apartment1_2.jpg)",
"[/src/assets/images/photos/apartment1_3.jpg](http://localhost:3000/src/assets/images/photos/apartment1_3.jpg)",
"[/src/assets/images/photos/apartment1_4.jpg](http://localhost:3000/src/assets/images/photos/apartment1_4.jpg)",
"[/src/assets/images/photos/apartment1_5.jpg](http://localhost:3000/src/assets/images/photos/apartment1_5.jpg)"
]
}
```

## School establishment

### Paths

| Description  | Paths  |  
|---|---|
| One school  | `GET /institutions/{id}` |
| All schools | `GET /institutions`      |
| One school get by acronym | `GET /institutions?name=cpnv`|

### Data

```JSON
  {
    "name": "CPNV",
    "location": "Sainte-Croix"
  },
  {
    "name": "HEIG-VD",
    "location": "Yverdon-les-Bains"
  },
  {
    "name": "EPFL",
    "location": "Lausanne"
  },
  {
    "name": "ETH Zurich",
    "location": "Zurich"
  },
  {
    "name": "University of Basel",
    "location": "Basel"
  },
  {
    "name": "University of Bern",
    "location": "Bern"
  },
  {
    "name": "University of Geneva",
    "location": "Geneva"
  },
  {
    "name": "University of Lausanne",
    "location": "Lausanne"
  },
  {
    "name": "University of Lucerne",
    "location": "Lucerne"
  },
  {
    "name": "University of Neuchâtel",
    "location": "Neuchâtel"
  },
  {
    "name": "University of St. Gallen",
    "location": "St. Gallen"
  },
  {
    "name": "University of Zurich",
    "location": "Zurich"
  },
  {
    "name": "University of Fribourg",
    "location": "Fribourg"
  },
  {
    "name": "University of Lugano",
    "location": "Lugano"
  }
```


## Form data
These data should come from a config file in the project. It will be required for listboxes or autocomplete textboxes in a form.

### Real estate types

```JSON
  {
    "name": "Studio",
    "code": "STU"
  },
  {
    "name": "Appartement",
    "code": "APP"
  },
  {
    "name": "Colocation",
    "code": "COL"
  },
  {
    "name": "Chambre étudiante",
    "code": "CHA"
  },
  {
    "name": "Maison",
    "code": "MAI"
  },
  {
    "name": "Villa",
    "code": "VIL"
  },
  {
    "name": "Terrain",
    "code": "TER"
  },
  {
    "name": "1-bedroom",
    "code": "1B"
  },
  {
    "name": "2-bedroom",
    "code": "2B"
  },
  {
    "name": "3-bedroom",
    "code": "3B"
  },
  {
    "name": "4-bedroom",
    "code": "4B"
  },
  {
    "name": "5-bedroom",
    "code": "5B"
  }
```

### Canton
> From config file in project
```JSON
  {
    "name": "Aargau",
    "code": "AG"
  },
  {
    "name": "Appenzell Ausserrhoden",
    "code": "AR"
  },
  {
    "name": "Appenzell Innerrhoden",
    "code": "AI"
  },
  {
    "name": "Basel-Landschaft",
    "code": "BL"
  },
  {
    "name": "Basel-Stadt",
    "code": "BS"
  },
  {
    "name": "Bern",
    "code": "BE"
  },
  {
    "name": "Fribourg",
    "code": "FR"
  },
  {
    "name": "Geneva",
    "code": "GE"
  },
  {
    "name": "Glarus",
    "code": "GL"
  },
  {
    "name": "Graubünden",
    "code": "GR"
  },
  {
    "name": "Jura",
    "code": "JU"
  },
  {
    "name": "Lucerne",
    "code": "LU"
  },
  {
    "name": "Neuchâtel",
    "code": "NE"
  },
  {
    "name": "Nidwalden",
    "code": "NW"
  },
  {
    "name": "Obwalden",
    "code": "OW"
  },
  {
    "name": "Schaffhausen",
    "code": "SH"
  },
  {
    "name": "Schwyz",
    "code": "SZ"
  },
  {
    "name": "Solothurn",
    "code": "SO"
  },
  {
    "name": "St. Gallen",
    "code": "SG"
  },
  {
    "name": "Thurgau",
    "code": "TG"
  },
  {
    "name": "Ticino",
    "code": "TI"
  },
  {
    "name": "Uri",
    "code": "UR"
  },
  {
    "name": "Valais",
    "code": "VS"
  },
  {
    "name": "Vaud",
    "code": "VD"
  },
  {
    "name": "Zug",
    "code": "ZG"
  },
  {
    "name": "Zürich",
    "code": "ZH"
  }
```
