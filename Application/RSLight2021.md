RSLight2021 is een vereenvoudiging van [[RuimteScanner L (RSL)|Ruimtescanner L in formules]].

This project is commissioned by [PBL](http://www.pbl.nl/) and aims to built a tool to simulate residential development and business land uses. The model is based on earlier [Land Use Scanner](https://github.com/ObjectVision/LandUseModelling/wiki/Land_Use_Scanner) versions such as [Kansen voor Duurzame Verstedelijking](https://github.com/ObjectVision/LandUseModelling/wiki/Kansen_voor_Duurzame_Verstedelijking) and [Transformatie Potentie 2](https://github.com/ObjectVision/LandUseModelling/wiki/Transformatie_Potentie_2). Whereas that focussed only on residential function and green areas. The project started in september 2020.

[[RSLight Systeem documentatie (work-in-progress)|RSLight Systeem documentatie]]

Hierbij korte beschrijving van de allocatieprocedure. De opzet hier van is gestuurd door de wens om een bepaalde volgorde van regio-indelingen en sectoren toe te passen en daarbinnen de sub-sectoren op basis van de meest geschikte aanwijzingen eerst toewijzen (greedy algoritme). De hiernavolgende beschrijving is eerst algoritmisch van aard, en er zal aanvullend een duiding gepoogd worden.

Begrippen
-   sector: Wonen, Werken
-   sub-sector
-   regio-indeling: NVM, Gemeente, Provincie
-   allocatie eenheid: wonen (1 woning), werken (m2 pand footprint die correspondeert met 1 arbeidsplaats)
-   land unit: raster-cel
-   dichtheid
-   transformatie
-   mate van geschiktheid van een land unit voor transformatie, waaronder begrepen mate van voorkeur (ruimtelijke plannen) en het toegestaan zijn (restrictie kaarten)
-   aanwijzen en toewijzen
-   claim
-   iteratie
-   restclaim
-   sequentie

Er worden in een gegeven volgorde van regio-indelingen en daarbinnen sectoren transformaties naar specifieke sub-sectoren toegewezen. Eenmaal toegewezen transformaties worden niet ongedaan gemaakt.

De geclaimde hoeveelheid activiteiten (woningen, arbeidsplaatsen) per sub-sector per de huidige regio indeling wordt aangewezen mbv rth_element obv verwachtte dichtheid en voor zover aangewezen worden land units toegewezen aan de sub-sector met de hoogste geschiktheid. Aangezien hiermee aangewezen land units aan een andere meer geschikte sub-sector kunnen worden toegewezen, worden meerdere iteraties toegepast teneinde RestClaims, voorzover passend binnen de huidige regio-indeling en sector, ook toe te wijzen.

Aangezien door toewijzingen bestaand grondgebruik en gerelateerde activiteiten kunnen vervallen, aka verdringing, ook tbv hoger geprioriteerde sectoren, ontstaan nieuwe restclaims per sub-sector, die in volgende sequenties worden toegewezen, voor zover de huidige regio-indeling dat toestaat.

Blijft na de laatste sequentie ook nog rest claim over, bijvoorbeeld door dat er niet genoeg resterende locaties voor transformatie beschikbaar zijn in een regio, dan kan deze resterende claim wellicht in een grotere regio-indeling alsnog worden toegewezen.