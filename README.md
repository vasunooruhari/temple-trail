# Hari's trips

A small travel website: the home page lists every trip by year and month, with a day-by-day list of where each trip goes. Upcoming trips show a countdown; past trips are marked completed automatically.

Live at: https://vasunooruhari.github.io/temple-trail/

## Add a new trip

1. Open `index.html` and find the `trips` list (marked "Add new trips here").
2. Add an entry like this:

```js
{title:'Coorg weekend',start:'2027-03-12',end:'2027-03-14',from:'Bengaluru',mode:'By car',url:'',
 note:'Coffee estates and Abbey Falls',
 days:[
 ['2027-03-12','Bengaluru → Madikeri'],
 ['2027-03-13','Abbey Falls, Raja\'s Seat, Talakaveri'],
 ['2027-03-14','Dubare → Bengaluru']]},
```

3. Optional: put a full plan page at `trips/<year>-<month>-<name>/index.html` and set `url` to that folder (for example `trips/2027-03-coorg/`).

Trips sort themselves by date, so you can add them in any order.

## Pages

- `index.html`: home page (all trips)
- `trips/2026-12-temple-trail/`: Temple trail of Tamil Nadu, 18–26 Dec 2026
