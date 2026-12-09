---
layout: page
title: Case 1. Rakettoppskytning
parent: Årets caser
#parent: 2027
#grand_parent: Tidligere års caser
date: 2025-01-26
author: Geir Aalberg
---

![PortalSpace team 2026](nansen.jpg)

## Bakgrunn

De siste tre årene har MET og rakettbyggegruppen
[PortalSpace](https://www.portalspace.no/) på UiO samarbeidet om et case for
rakettoppskyting, og hver gang har det vært en av disse appene som har vunnet
MET-prisen. For de som ønsker å oppnå ære og berømmelse er altså oddsene størst
hvis man velger dette caset.

Ved en rakettoppskytning er det mange faktorer som skal stemme, og en faktor
som man ikke kan kontrollere er været. Derfor trenger man kontinuerlig oppdaterte
data for hvordan været kommet til å utvikle seg gjennom oppskytningsvinduet.

## Funksjonelle krav

For oppskytning fra faste utskytningssteder har MET en tjeneste kalt **Interpol**.
Dette er et produkt som leverer vertikalprofiler (værdata i høyden over et gitt punkt)
på JSON-format. Det er bl.a. utviklet for Andøya Spaceport, og inneholder data
for ca 200 faste lokasjoner i Europa, inkludert
[Utsira](https://www.uisaerospace.no/spaceport-utsira) som ble brukt for [launch
i fjor](https://www.youtube.com/watch?v=2ISYSX90ZfI).

For oppskytning fra vilkårlige steder utenom disse må man bruke andre datakilder,
for eksempel **Isobarcgrib** på api.met.no. Denne er egentlig utviklet for Avinor
for flytrafikk. Det kan være nyttig å sammenlikne data fra Interpol og Isobarcgrib
for samme posisjon, for å se hvor godt dataene stemmer overens.

### Finne passende tidsvindu for utskytning

Mens de foregående datakildene sier mye om forholdene i høyden, sier de ingenting
om forholdene på bakken. Siden raketten påvirkes mest av vind når den har lavest
hastighet er derfor vindstyrken ved utskytningsrampen av kritisk betydning.
I tillegg tåler elektronikk vann og is dårlig, så det er viktig å unngå nedbør
og høy luftfuktighet. Til sist ønsker man fri sikt av sikkerhetsmessige hensyn,
derfor bør det også være skyfritt ved utskytningstidspunktet. Lyn er heller ikke
særlig populære, men kommer sjelden fra skyfri himmel. Appen må derfor finne passende
tidsvinduer for oppskytning innen de neste 10 dager (hvor vi har rimelig sikre
værprognoser).

### Beregne og visualisere bane på kart

Etter å ha valgt ønsket tid og sted for oppskyting, skal appen beregne banen til
raketten og vise sannsynlig landingssted (fortrinnsvis både med og uten bremsefallskjerm).
Banen skal vises på kartet, gjerne i 3-D (slik de to forrige prisvinnerne fikk til).
Her kan man begrense tidspunkt til 2-3 dager fram i tid, hvor vi har mer detaljerte
værdata (MEPS-modellen).

For detaljerte krav fra PortalSpace, se tidligere [kravspesifikasjon](/2025/portalspace).

## Datakilder

### Interpol (obligatorisk)

Denne tjenesten har et [EDR-grensesnitt](/edr/), hvor hver modellkjøring
legges ut som en egen instans. Det kjøres nye simuleringer hver tredje time,
og man kan finne kjøringer for tre dager tilbake. Det er normalt ingen grunn
til å bruke annet enn den nyeste kjøringen (siste instans i listen).

Eksempel på data fra [Spaceport Utsira](https://www.uisaerospace.no/spaceport-utsira),
hvor PortalSpace skjøt opp rakett i 2026:

- <https://interpol.met.no/collections/meps-det-vertical/instances> - liste over modellkjøringer
- <https://interpol.met.no/collections/meps-det-vertical/instances/2026-03-05T09:00Z/locations> - liste over lokasjoner
- <https://interpol.met.no/collections/meps-det-vertical/instances/2026-03-05T09:00Z/locations/utsira> - data for Utsira

Siden modellkjøringer kommer og går må dere sjekke `/instances` for å finne
siste modellkjøring og bruke denne i de to siste linkene.

### IsobaricGRIB (valgfri)

Denne tjenesten har griddede data for hele Sør-Norge, så kan brukes for
tilfeldige posisjoner innen dekningsområdet.

- [Isobarcgrib API](/api/grib) (GRIB2 for southern_norway)

Her kan man laste ned filer i GRIB2-format, som gir informasjon om vind og temperatur
på forskjellige nivåer i atmosføren. Merk at nivåene angis som trykkflater i hPa,
og at vind angis som vektor med x- og y-komponent (u og v).

For mer informasjon, se [dokumentasjon for GRIB-formatet](/api/grib).

### Værvarsel for utskytningssted (obligatorisk)

- [Locationforecast/Nowcast](/intro) på api.met.no

### Frost (valgfri)

- [Frost](https://frost-rc.met.no/docs/apirefbasic#/Lightning) - lynobservasjoner (sanntid og historiske)

## Kontaktinformasjon / andre ressurser

- [Portal Space nettside](https://www.portalspace.no/)
- [Instagram feed](https://www.piokok.com/profile/portalspaceno/)
- Kontaktperson: [Leonid Sorvanov](mailto:leonids@portalspace.no)
