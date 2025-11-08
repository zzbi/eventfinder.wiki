# Overview

A database of events in a geographic area such as concerts, farmers markets and fairs.

# Features

* Search for events in your area with filters like distance, type, date.
* Create filters that notify you if events matching are happening soon.
* Ability to automatically import filtered events into your calendar (eg google calendar)
* Create routes that chain together events that you can follow.
* Allow users to manage private events that can be shared with their friends eg all their facebook friends or some other social group mechanism.
    * or just pull in FROM facebook? does facebook have events? can i have my facebook account linked and pull events my friends post into this app to get all my event tracking in one place?

# Search types

* Search for events within a distance or time from a location.
* Search for events on a given date or date range.
* Search for events of specific types or subtypes, eg farmers markets or punk rock concerts

# Tech challenges

* Storing in a way that allows the various types of searching
* Automatically discovering and importing data from many different sources
* Manually pulling in data - how to make this as fast as possible?

## Updating sources

* Need to walk each venue and have a way to identify events listed on that venue
* Need to store last time it was walked, prioritize based on this
* Need to audit venues that have automatic polling periodically, how to detect quality is decreasing
* Need to find clever ways to automate as much as possible, eg process images that have the event data graphically represented.

# Admin dashboard

* Metrics main page
* Manual source queue
* Automated source queue
* Add venue/event
* Remove venue/event

# Example Data

## Concerts

Venue:
```
id: 12345
name: Ralph's Rock n Roll Diner
link: www.bll
street: 1234 Worcester Rd
city: Worcester
state: MA
lat: 42.12345
lng: 36.12345
type: [ concert, comedy, open mic ]
```

Event:
```
venue_id: 12345
event_id: 54321
link: www.rock/song
type: concert
subtype: [ punk, emo ]
startdate: 2025-01-01 00:00:00
enddate: 2025-01-01 04:00:00
bands: [ flo jos, mongo bongos, fly bye nights ]
entryfee: 10
age: 21
```

## Farmers market

Venue:
```
id: 12345
name: Academy Hill
link: www.blll
street: 14 Academy Rd
city: Westminster
state: MA
lat: 42.12345
lng: 36.12345
type: [ concert, farmers market, festival ]
```

Event:
```
venue_id: 12345
event_id: 54321
link: www.bll/concert
type: concert
subtype: [ folk ]
startdate: 2025-01-01 00:00:00
enddate: 2025-01-01 04:00:00
bands: [ the elderly five, ukelele grannies ]
entryfee: 0
age: all
```

```
venue_id: 12345
event_id: 54321
type: farmers market
link: www.alkwje/farmer
startdate: 2025-01-01 00:00:00
enddate: 2025-01-01 04:00:00
vendors: [ cow place, veggie place, sharpeners galore ]
entryfee: 0
age: all
```