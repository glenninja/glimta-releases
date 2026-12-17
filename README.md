# glimta-releases

Färdiga, osignerade byggen av Glimta för iPhone, plus en källa (`source.json`) i AltStore-format
som FlareStore kan läsa. Här finns ingen källkod; den ligger i det privata repot `glenninja/glimta`.

## Lägg till i FlareStore

Lägg till den här adressen som källa (repo) i FlareStore:

```
https://raw.githubusercontent.com/glenninja/glimta-releases/main/source.json
```

FlareStore visar sedan den senaste versionen av Glimta och hämtar `Glimta.ipa` själv.

## Hur det uppdateras

Varje gång ett iOS-bygge går igenom på `main` i `glenninja/glimta` gör arbetsflödet
`.github/workflows/ios.yml` så här:

1. skapar en release här med taggen `v<version>-<bygge>` och laddar upp `Glimta.ipa`,
2. lägger den versionen först i `versions` i `source.json` och committar till `main`.

Rör inte `source.json` för hand; arbetsflödet skriver den. Tokenen som behövs ligger bara som
hemligheten `RELEASES_TOKEN` i `glenninja/glimta`.
