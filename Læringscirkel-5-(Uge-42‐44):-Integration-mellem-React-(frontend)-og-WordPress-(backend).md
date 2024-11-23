### Læringscirkel 5 (Uge 42-44): Integration mellem React (frontend) og WordPress (backend)

**Mål:**

- **Viden:** Forstå integrationen af React med et headless WordPress CMS via REST API, når begge kører i en samlet Docker Compose-fil.

- **Færdigheder:** Opsæt og kør både frontend og backend i en samlet Docker Compose-konfiguration. Implementér og test API-kommunikationen mellem de to systemer.

- **Kompetencer:** Byg en funktionel applikation, hvor React henter dynamisk indhold fra WordPress og evaluer brugen af microservices.

**Læringsaktiviteter:**

- **Docker Compose:** Opret en samlet `docker-compose.yml`-fil for at køre både React og WordPress samt en database med én kommando.

- **Enkelhed i udvikling:** Implementér `docker-compose up` for at starte hele systemet og gøre det lettere for udviklere at sætte det op lokalt.

- **Konsistens:** Sørg for, at backend og frontend kører under ensartede miljøforhold, hvilket letter fejlsøgning.

- **Netværkskommunikation:** Gør det muligt for React-appen at kommunikere direkte med WordPress via containerens hostname, hvilket Docker Compose automatisk opsætter.

- **Webudvikling med Postman:** Brug Postman til at navigere og forstå responsdata fra WordPress REST API-endpoints, hvilket giver mig indsigt i, hvordan data struktureres og kan anvendes i React-applikationen.

**Projekter:**

- **Museum Moss hjemmeside ([Museum Moss Test App](https://github.com/Tobbekjaer/Museum-Moss-Test)):** Integrér React med WordPress som headless CMS via REST API og brug den samlede Docker Compose-konfiguration til at containerisere hele udviklingsmiljøet.

### Evaluering af Læringscirkel 5: Integration mellem React (frontend) og WordPress (backend):

I denne læringscirkel har jeg arbejdet på at udvikle en samlet Docker Compose-fil for både frontend og backend. Jeg har også brugt Postman til at forstå og navigere i responsdata fra WordPress REST API, hvilket er afgørende for at implementere effektiv API-kommunikation i min React-app. Næste skridt inkluderer test af API-integration og udforskning af microservices i projektet.

