---

# Læringsplan for Microservices og Docker (C#)

## Læringscirkel 1 (Uge 34-35): Introduktion til Docker

### Mål
- **Viden:** Opnå en grundlæggende forståelse af containerteknologi med fokus på Docker.
- **Færdigheder:** Lære at oprette, køre og administrere Docker-containere.
- **Kompetencer:** Bygge simple applikationer og køre dem i Docker-containere.

### Læringsaktiviteter
- **Litteratursøgning:** Læs "Docker for Beginners" og den officielle Docker-dokumentation.
- **Online kursus:** Tag "Docker Crash Course" og "Docker Tutorial" på YouTube.
- **Eksperimenter:** Opret en simpel C#-konsolapplikation og kør den i en Docker-container og opret en webapp, hvor flere containere skal administreres samtidig.

### Projekter
- **Docker-applikation:** Lav en simpel C#-konsolapplikation, der returnerer en besked som "Hello World", og containeriser den med Docker.
- **[My Docker Demo App](https://github.com/Tobbekjaer/my-docker-demo-app):** En simpel bruger-profil app bygget med JavaScript, Node.js som backend med mongo-express til database interface og mongodb til persistens. Alle komponenter er docker-baseret.  

### Evaluering af Læringscirkel 1: Introduktion til Docker
Jeg har fået godt styr på Docker og hvordan containerteknologi fungerer. Jeg har lavet nogle simple projekter, hvor jeg har kørt C#- og JS-applikationer i Docker-containere. Det var fedt at se, hvordan man kan orkestrere flere containere sammen med Docker Compose. Denne læringscirkel har givet mig et godt udgangspunkt for at arbejde videre med Microservices og Docker i mere komplekse scenarier.

---

## Læringscirkel 2 (Uge 36-37): Grundlæggende Microservices i C#

### Mål
- **Viden:** Forstå principperne bag microservices-arkitektur og dens fordele.
- **Færdigheder:** Udvikle og implementere en enkel microservice ved hjælp af C# og ASP.NET Core.
- **Kompetencer:** Udforske hvordan små, selvstændige services kan samarbejde for at skabe en større applikation.

### Læringsaktiviteter
- **Litteratursøgning:** Læs "Building Microservices" af Sam Newman (kapitler 1-3).
- **Online kursus:** Følg et introduktionskursus i microservices med C#, f.eks. "Microservices with ASP.NET Core" fra Udemy.
- **Eksperimenter:** Implementer en CRUD microservice med C# og ASP.NET Core Web API.

### Eksempel på eksperiment
- **CRUD microservice:** Byg en simpel REST API ved hjælp af ASP.NET Core, der understøtter Create, Read, Update og Delete operationer, f.eks. en service til at håndtere produktdata.

---

## Læringscirkel 3 (Uge 38-39): Docker Compose og Servicekommunikation med C#

### Mål
- **Viden:** Lære hvordan man orkestrerer flere Docker-containere ved hjælp af Docker Compose.
- **Færdigheder:** Oprette et system med flere microservices, der kommunikerer med hinanden, ved hjælp af C#.
- **Kompetencer:** Implementere en distribueret applikation, hvor data deles mellem flere microservices.

### Læringsaktiviteter
- **Litteratursøgning:** Studér Docker Compose dokumentation og tutorials.
- **Online kursus:** Følg et kursus om Docker Compose og microservices med C#, f.eks. fra Pluralsight eller Udemy.
- **Eksperimenter:** Byg en applikation med to C#-baserede microservices (f.eks. en frontend og en backend), der kommunikerer via REST API'er, og orkestrer dem med Docker Compose.

### Eksempel på eksperiment
- **Orkestrering af microservices:** Byg to microservices i C#: en til brugerhåndtering og en til produktkatalog, og orkestrer dem med Docker Compose.

---

## Læringscirkel 4 (Uge 40-41): Avanceret Microservices og Skalering i C#

### Mål
- **Viden:** Forstå skalering og load balancing i microservices-arkitektur.
- **Færdigheder:** Implementere avancerede features som skalering og load balancing med Docker og C#.
- **Kompetencer:** Bygge en skalerbar applikation ved hjælp af Docker og microservices i C#.

### Læringsaktiviteter
- **Litteratursøgning:** Læs om skalering og load balancing i microservices.
- **Online kursus:** Følg et kursus om avancerede microservices emner med C#, f.eks. "Advanced Microservices with ASP.NET Core" fra Udemy.
- **Eksperimenter:** Implementer en load balancer mellem to C# microservices og brug Docker til at skalere dem.

### Eksempel på eksperiment
- **Skalering:** Byg en C# microservice, der håndterer brugerdata, og skalér den ved at køre flere instanser med Docker Compose og load balancing.
