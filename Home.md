Raywiz Openremote

## Nøkkelpunkter
* Openremote består av 4 containere
  * PostGreSQL for database
  * HAProxy for revers Proxy til containere
  * KeyCloak for autentisering og autorisering
  * Openremote Manager, det faktiske "OR" programmet.

Vi bruker en ekstra container, MBTileserver - for å hoste en tilemap server.

Openremote (OR herifra) har sikkert en god måte å bygge og deploye OR på, men pga. vag dokumentasjon så har jeg komponert min egen måte. Dette er bygg.ps1 scriptet i roten av raywiz branchen. Scriptet er kommentert, men jeg har ikke et BASH script enda - tror det er ganske overkommelig å lage selv. Det forklarer også hvordan openremote og gradle samhandler for å lage docker images.

## Build Errors
Ikke særlig hjelpsomt, men sjekk navn. Du finner noen notater på navngivning i wikisiden om egne assets