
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
}
```

## School establishment

### Paths

| Description  | Paths  |  
|---|---|
| One school  | `GET /schools/{id}` |
| All schools | `GET /schools`      |
| One school get by acronym | `GET /schools?acronym=cpnv`|

### Data

```JSON
{
  "0": {
    "acronym": "ETML",
    "full_name": "Ecole Technique, Ecole des métiers de Lausanne",
    "code": "1004",
    "city": "Lausanne",
    "canton": "VD"
  },
  "1": {
    "acronym": "CPNV",
    "full_name": "Centre professionnel du Nord vaudois",
    "code": "1406",
    "city": "Yverdon-les-Bains",
    "canton": "VD"
  },
  "2": {
    "acronym": "HE-Arc",
    "full_name": "Haute école d'ingénierie et d'architecture de Fribourg",
    "code": "1029",
    "city": "Fribourg",
    "canton": "FR"
  }
}
```


## Form data
These data should come from a config file in the project. It will be required for listboxes or autocomplete textboxes in a form.

### Real estate types

```JSON
{
  "0": "studio",
  "1": "room",
  "2": "flat"
}
```

### Canton
> From config file in project
```JSON
{
  "ZH": "Zürich",
  "BE": "Bern",
  "LU": "Luzern",
  "UR": "Uri",
  "SZ": "Schwyz",
  "OW": "Obwalden",
  "NW": "Nidwalden",
  "GL": "Glarus",
  "ZG": "Zug",
  "FR": "Fribourg",
  "SO": "Solothurn",
  "BS": "Basel-Stadt",
  "BL": "Basel-Landschaft",
  "SH": "Schaffhausen",
  "AR": "Appenzell Ausserrhoden",
  "AI": "Appenzell Innerrhoden",
  "SG": "St. Gallen",
  "GR": "Graubünden",
  "AG": "Aargau",
  "TG": "Thurgau",
  "TI": "Ticino",
  "VD": "Vaud",
  "VS": "Valais",
  "NE": "Neuchâtel",
  "GE": "Genève",
  "JU": "Jura"
}
```
