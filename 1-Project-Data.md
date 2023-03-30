
This Wiki page describes the data expected by the API

# Fake API
Initially, we wanted to use data from the Immoscout24 API. We ran into problems and eventually decided to generate the data ourselves from a FakeAPI that generates JSON. 

## Configuration

Please refer to our [API repository to install it](https://github.com/melohan/api_swiss_student_location)

The API url and port are defined in `swiss_student_location/src/config/config.tsx`

## Real estate

### Paths
| Description  | Paths  |  
|---|---|
| One real estate |`GET /realestate/{id}`  |
| All real estates  | `GET /realestate`  | 
| All real estate in Vaud  |`GET //realestate?address.canton=Vaud`  |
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
  "photos": [ "[/src/assets/images/photos/apartment1_1.jpg](http://localhost:3000/src/assets/images/photos/apartment1_1.jpg)"]
}
```

## Institutions

### Paths

| Description                 | Paths  |  
|-----------------------------|---|
| One institution             | `GET /institutions/{id}` |
| All institutions            | `GET /institutions`      |
| One institution get by name | `GET /institutions?name=CPNV`|

### Data

```JSON
[
  {
    "name": "CPNV",
    "location": "Sainte-Croix"
  }
]
```


## Form data
These data should come from a config file in the project. It will be required for listboxes or autocomplete textboxes in a form.

### Real estate types

```JSON
[
  {
    "name": "Studio",
    "code": "STU"
  }
]
```

### Canton

```JSON
[
  {
    "name": "Vaud",
    "code": "VD"
  }
]
```

### Real Estate Criteria
```JSON
[
  {
    "name": "Meublé",
    "value": "furnished"
  }
]
```
