
Når en bestilling(https://nedlasting.geonorge.no/Help/Api/POST-api-order) gjøres i geonorge handlekurv så kan noen av disse sendes til FME for prosessering. I nedlasting.geonorge.no så blir en rekke filer ferdigprosseserte med jevne mellomrom og vil da ikke hentes via FME.

Til FME sendes følgende parametre:
* CLIPPERCOORDS
* CLIPPER_EPSG_CODE=32633
* OUTPUT_EPSG_CODE
* opt_servicemode=async
* FORMAT
* EPOST
* UUID