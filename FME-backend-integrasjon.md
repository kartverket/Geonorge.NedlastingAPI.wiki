
Når en bestilling(https://nedlasting.geonorge.no/Help/Api/POST-api-order) gjøres i geonorge handlekurv så kan noen av disse sendes til FME for prosessering. I nedlasting.geonorge.no så blir en rekke filer ferdigprosseserte med jevne mellomrom og vil da ikke hentes via FME.

Til FME sendes følgende parametre:
* CLIPPERCOORDS - klippekoordinater ved klipping av fritt definert mangekant. Format øst1 nord1 øst2 nord2 øst3 nord3 ….. øst1 nord1. Polygonet må være lukket (første og siste punkt må være likt) og ikke selvkryssende.
* CLIPPER_EPSG_CODE=32633 - EPSG kode for koordinatsystemet som CLIPPERCOORDS er angitt i. Fra handlekurv i kartkatalogen sendes alltid 32633
* OUTPUT_EPSG_CODE - EPSG-kode som data skal leveres i. Eksempel «25832».
* opt_servicemode=async
* FORMAT - Påkrevd parameter for ønsket eksportformat
* EPOST - Påkrevd parameter, e-postadressen til mottaker av dataene
* UUID - Påkrevd parameter, unik ID fra kartkatalogen for ønsket datasett

Eks: http://fmeserver/fmejobsubmitter/Klippetjenester/Klippetjenester.fmw?CLIPPERCOORDS=298718%207156477%20358294%207088777%20300072%207048834%20300072%207048834%20302103%207047480%20298718%207156477&CLIPPER_EPSG_CODE=32633&OUTPUT_EPSG_CODE=25833&opt_servicemode=async&EPOST=test@epost.no&UUID=17c16f2d-7b44-49cf-b57c-8e8b3b6ef011&FORMAT=SOSI%204.5 


Ved uthenting av mulige valg for bestilling av et datasett(https://nedlasting.geonorge.no/Help/Api/GET-api-capabilities-metadataUuid) så har FME kjørt en prosess for å fylle noen tabeller i nedlasting.geonorge.no med metadataUUID som nøkkel og liste med mulige formater og projeksjoner samt om det er mulig å velge område i kart.