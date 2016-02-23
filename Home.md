Welcome to the koningskerk-beamteam wiki!

# Build
Voor een stabiele en lokaal draaiende build:
* PowerpointGenerator builden in Release build
* Verplaatsen naar je uitvoer map: *.dll, *.exe, *.chm, *.xml, *.ico
* PowerpointGenerator.exe.xml aanpassen: <register type="ISlideBuilder.IBuilder, ISlideBuilder" mapTo="mppt.PowerpointFunctions, MicrosoftPowerpointWrapper" /> moet aan staan, andere type="ISlideBuilder.IBuilder, ISlideBuilder" moeten uitgecommentarieerd zijn.

# Dir structure
Verwachte bestandsstructuur:
>+-Resources
>| +-Database
>| | +-Common
>| | +-<andere databases>
>| | | +-instellingen.xml
>+-instellingen.xml
>+-masks.xml
>+-*.exe
>+-*.dll
>+-*.chm
>+-*.ico
