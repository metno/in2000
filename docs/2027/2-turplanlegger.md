---
layout: page
title: Case 2. Turplanlegger
parent: Årets caser
#parent: 2027
#grand_parent: Tidligere års caser
date: 2026-12-09
author: Geir Aalberg
---

Turapper har alltid vært populært å lage, selv når caset har handlet om noe helt annet.
I år har vi dog lagt opp til å kunne lage en rendyrket turplanlegger, det være
seg for ferdsel til fots, på ski, sykkel, bil eller båt. For alle disse gjelder
det å være obs på farlige situasjoner som kan oppstå på grunn av været, men
det kan også være andre viktige forhold som spiller inn for trygg gjennomføring.

Siden man skal planlegge en hel rute er det langt mer relevant med kart enn
punktvise værvarsler. Appen må derfor inneholde følgende:

- værkart
- farevarsler med områder tegnet inn på kart
- varsel om når det er for mørkt til å kunne se uten kunstig lys
- anbefalte ruter (turstier, skiløyper, veinett, sykkelveier m.m.) med tidsberegning

For enkelte bruksområder kan det også være interessant med ytterligere datakilder,
dette er angitt for hver av disse.

## Felles datakilder

### Værkart (obligatorisk)

Minst en av flg:

- Yr-maps
- Victoria
- GeoServer?
- Zarr-Gateway?

### Farevarsler (obligatorisk)

- MetAlerts
- NVE (hvor relevant)

### Natt og dag

Appen bør beregne når det er mørkt ute, ved å beregne når solen står > 6° under horisonten.
Dette kan gjøre det farlig å ferdes ute uten kunstig lys (medbragt, montert på fartøy eller gatelys),
og man må gjerne beregne ekstra tid.

- Sunrise

## Fot- og skiturer

- Turruter (obligatorisk), fx fra Kartverket
- [Farevarsler fra NVE](https://api.nve.no/doc/) (obligatorisk) - snøskred, jordskred, flom m.m.
- Snøforhold for skigåring
- Anbefaling om skismurning
- Booking av turisthytter

## Sykkelturer

- Sykkelruter (obligatorisk), fx fra Kartverket, Oslo kommune eller Vegvesenet
- [Luftkvalitet](https://api.met.no/weatherapi/airqualityforecast/0.1/documentation) for sykling i storbyer
- Varsle om glatt føre/snø

## Bilturer

- Veinett (obligatorisk)
- [Vegvær](https://www.vegvesen.no/fag/teknologi/apne-data/et-utvalg-apne-data/ogc-karttjenester/kartlag/) fra Statens vegvesen
- Melde om fare for frost/glatt vei, stengte fjelloverganger og trafikkmeldinger fra DATEX

## Båtturer

- Plotte kurs, beregne tid ut fra gjeldende vind- og strømforhold (obligatorisk)
- Unngå å ferdes i skipsleden med lystbåt
- Sanntidsvisning av skip på kart (AIS)

