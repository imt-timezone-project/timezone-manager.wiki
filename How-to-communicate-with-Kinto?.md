Kinto works like a database that you access through an HTTP API.

Buckets are like databases, collections like tables and records like lines in that database.

Unlike SQL there are no way to JOIN things from a database to another.

When defining your data model and your communications with Kinto you need to find out, what are the data you want to get from Kinto.

## What should we save? And retrieve?

In the case of timezone-manager we have two sets of data that we need to grab from the server.

- The timezone configuration
    - List of Zones (i.e: Europe/Paris, America/New-York)
    - For a Zone, the date of DST changes for a given year (We can keep the 5 coming years)
- The user settings (Their name and selected timezone as well as participants list)

### Datamodel for participants

#### ``/buckets/default/collections/participants``

The metadata of the user collection will contain it name and its Timezone settings

```json
    {"name": "Natim", "timezone": "Europe/Paris"}
```

Each record of the collections  ``/buckets/default/collections/participants/records`` will define a participant and contain the list of people of the user team.

```json
{
  "data": [
    {
      "id": "...",
      "last_modified": "...",
      "name": "Ethan",
      "timezone": "America/New-York"
    }
  ]
}
```

As you can see it matches the suggested Elm Model:

```elm
type alias Model =
    { user : Participant
    , participants : List Participant
    }


type alias Participant =
    { name : String
    , timezone : Timezone
    }

type alias Timezone = 
    String
```

## Datamodel for Timezone

#### ``/buckets/timezone-manager/collections/timezones``

The collection would contain one record for each zone containing the following fields:

```json
{
  "name": "Europe/Paris",
  "abbreviation": "CET",
  "gmtOffset": 3600,
  "dst": {
    "abbreviation": "CEST",
    "gmtOffset": 7200,
    "ranges": [
      {"year": 2017, "dstStart": 1490490000,, "dstEnd": 1509238799}
    ]
  }
}
```

- ``name``: The name of the Zone, used in the interface to configure a participant timezone
- ``abbreviation``: The name of the timezone outside the DST
- ``gmtOffset``: The offset in seconds from UTC outside the DST
- ``dst``: An object configuring the DST for the timezone
- ``dst.abbreviation``: The short name of the timezone during the DST
- ``dst.gmtOffset``: The offset in seconds from UTC during the DST
- ``dst.ranges``: The configuration of the DST for each year.

This would match the following Elm model:

```elm
type alias Model =
    { user : Participant
    , participants : List Participant
    , timezones : List Timezone
    }


type alias Participant =
    { name : String
    , timezone : Timezone
    }

type alias Timezone = 
    { name : String
    , abbreviation : String
    , gmtOffset : Int
    , dst : DST
    }

type alias DST =
    { abbreviation : String
    , gmtOffset : Int
    , ranges : List DSTRange
   }

type alias DSTRange =
    { year : Int
    , dstStart : Int
    , dstEnd : Int
    }
```