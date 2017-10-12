# Objects

## Trip

**id** _integer_

**approved** _boolean_, has this entire trip been approved? True/False/Null

**set_name** _string_ name of the set to which this Trip belongs.

**row_number** _integer_ row number of the trip

**origin** _Place_

**destination** _Place_

**request_url** _string_ url sent to OTP.

**itineraries** _[Itinerary]_ an array of itinerary objects.

## Place

**approved** _boolean_ has this place been approved? True/False/Null

**lat** _decimal_

**lng** _decimal_

**description** _string_

**google_place_id** _string_


## Itinerary

**id**

**approved** _boolean_ has this itinerary been approved? True/False/Null

**raw** _text_ Raw response from OTP

# API Calls

## New Trip

```post /api/v1/trip```

### Request 
Post a hash with all trip information that is known.  E.g., Itineraries, Approved, Origin, Destination etc.

### Response

Ids of all the relevant parts. e.g., 

{trip: 3, itineraries[7,8,9]}

## Update Trip

```post /api/v1/trip/<id>```

## Get Trip

```post /api/v1/trip/<id>```




