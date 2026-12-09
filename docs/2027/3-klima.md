---
layout: page
title: Case 3. Klimakverna
parent: Årets caser
#parent: 2027
#grand_parent: Tidligere års caser
date: 2026-12-09
author: Geir Aalberg
---


<iframe
  width="640"
  height="480"
  src="https://www.youtube.com/embed/GE-f3dy4zkM"
  title="Mot normalt"
  allowfullscreen>
</iframe>


Klimaet er i sterk endring, aller mest i områdene nærmest polene.
MET lager hvert 30. år klimanormaler som viser gjennomsnittsverdier for
hver periode. Det kan da være en interessant oppgave å sammenlikne siste års
gjennomsnittsverdier med siste klimanormal (1991–2020) eller enda tidligere.

- https://www.met.no/nyhetsarkiv/ny-historisk-klimanormal-for-norge

{:.note}
Avventer forklarende tekst fra Ketil Tunheim

Datakilder:

- Klimanormaler fra api.met.no (GeoJSON)
- WMS-kart fra Norsk Klimaservicesenter
- Frost (månedsverdier)


---------------------------------------------------

Her er ei liste som beskriver hva hver variabel er for noe:

- <https://klimaservicesenter.no/kss/rapporter/klima-i-norge-2025/klimaindekser-i-klima-i-norge-2025>

Her er JSON for all fylkesstatistikk av indeksene (mean og persentiler Q10 og Q90):

- <https://frost.met.no/api/v1/climateprojections>

netCDF-griddene er også publisert med metadata på geonorge:

- <https://kartkatalog.geonorge.no/?nationalinitiative=Norsk%20klimaservicesenter&view=grid>

WMS-lenker kan ses både på genorge.no og adc.met.no:
- <https://kartkatalog.geonorge.no/metadata/differanse-i-minimumstemperatur-for-aar-eller-sesonger-midlet-over-periodene-20412070-eller-20712100-under-utslippsscenario-rcp45-sammenlignet-med-19912020/no.met.adc:c1f55e26-442f-5774-8162-521eff6b1f61>
- <https://adc.met.no/dataset/c1f55e26-442f-5774-8162-521eff6b1f61>

For å automatisk forutsi WMS-lenke for en gitt indeks, så trengs det
informasjon om riktig filnavn, siden dette inngår i URLen. Filnavndelen
"both-bc-sn2018v2005_rawbc" varierer nemlig fra indeks til lindeks, og noen
av dem heter også "ensemble-median". Jeg kan sende lista hvis du tror det
blir nyttig.

- <https://ogc-wms-from-netcdf.k8s.met.no/KSS/Klima_i_Norge/utgave2025/ClimateStatistics/diff-tasmin/ensemble-mean_ssp370_both-bc-sn2018v2005_rawbc_norway_1km_diff-tasmin.nc/ensemble-mean_ssp370_both-bc-sn2018v2005_rawbc_norway_1km_diff-tasmin.nc?service=WMS&version=1.3.0&request=GetCapabilities>
