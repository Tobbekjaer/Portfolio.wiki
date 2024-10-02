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
- Docker-applikation: Med Docker containeriserede jeg en simpel C#-konsolapplikation, der returnererer "Hello, Docker World!".
- [My Docker Demo App](https://github.com/Tobbekjaer/my-docker-demo-app): En simpel bruger-profil app bygget med JavaScript, Node.js som backend med mongo-express til database interface og mongodb til persistens. Alle komponenter er docker-baseret.  

### Evaluering af Læringscirkel 1: Introduktion til Docker
Jeg har fået godt styr på Docker og hvordan containerteknologi fungerer. Jeg har lavet nogle simple projekter, hvor jeg har kørt C#- og JS-applikationer i Docker-containere. Det var fedt at se, hvordan man kan orkestrere flere containere sammen med Docker Compose. Denne læringscirkel har givet mig et godt udgangspunkt for at arbejde videre med Microservices og Docker i mere komplekse scenarier.

---

## Læringscirkel 2 (Uge 36-37): Grundlæggende Microservices i C#

### Mål
- **Viden:** Forstå principperne bag microservices-arkitektur og dens fordele.
- **Færdigheder:** Udvikle og implementere en enkel microservice ved hjælp af C# og ASP.NET Core.
- **Kompetencer:** Udforske hvordan små, selvstændige services kan samarbejde for at skabe en større applikation.

### Læringsaktiviteter
- **Litteratursøgning:** Læst "Building Microservices" af Sam Newman (kapitler 1-3), .NET Microservices Architecture for Containerized .NET Applications og "Microservices" af Martin Fowler.
- **Online kursus:** YouTube tutorials og introduktionskursus i microservices med C# "First ASP.NET Core Microservice with Web API CRUD Operations on a MongoDB database".
- **Eksperimenter:** Implementeringen af en CRUD microservice med C# og ASP.NET Core Web API.

### Projekter
- **[Drone Pizza Delivery v1](https://github.com/Tobbekjaer/DronePizzaDelivery):** En app med to microservices med Web API CRUD-operationer, en Docker Container, kører MongoDB til at gemme data and håndtering af message queues med RabbitMQ.

### Evaluering af Læringscirkel 2: Grundlæggende Microservices i C#
I denne læringscirkel har jeg virkelig fået en fornemmelse af, hvad microservices-arkitektur går ud på, og hvorfor det er smart at bruge små, selvstændige services. Jeg brugt mere tid på tekstbaserede ressourcer, som bøger og tutorials, og selvom det tog længere tid, har det virkelig fået arbejdet ud i fingrene. Jeg har bygget en CRUD-microservice med C# og ASP.NET Core, og det har givet mig hands-on erfaring med at bygge API'er og arbejde med MongoDB. Mit projekt, Drone Pizza Delivery, gav mig en god forståelse af, hvordan flere microservices kan spille sammen. Det har været en vigtig milepæl i forhold til at nå mine langsigtede mål om at blive stærk inden for microservices. 

---

## Læringscirkel 3 (Uge 38-39): Docker Compose og Servicekommunikation med C#

### Mål
- **Viden:** Lære hvordan man orkestrerer flere Docker-containere ved hjælp af Docker Compose.
- **Færdigheder:** Oprette et system med flere microservices, der kommunikerer med hinanden, ved hjælp af C#.
- **Kompetencer:** Implementere en distribueret applikation, hvor data deles mellem flere microservices.

### Læringsaktiviteter
- **Litteratursøgning:** Studér Docker Compose dokumentation og tutorials.
- **Online kursus:** Følg .NET kurser om multi-container apps og Docker Compose samt brugen af Docker i sammenhæng med microservices med C#.
- **Eksperimenter:** Byg en applikation med to C#-baserede microservices, der kommunikerer via REST API'er, og orkestrer dem med Docker Compose.

### Projekter
* [Drone Pizza Delivery v2](https://github.com/Tobbekjaer/DronePizzaDelivery): En app med to microservices med Web API CRUD-operationer, en Docker Container, orkestreret med Docker Compose, kører MongoDB til at gemme data and håndtering af message queues med RabbitMQ.

### Evaluering af Læringscirkel 3: Docker Compose og Servicekommunikation med C#
Denne læringscirkel har givet mig bedre styr på, hvordan man orkestrerer microservices med Docker Compose, og hvordan de kan kommunikere via REST API'er i C#. Jeg har virkelig fået øjnene op for, hvordan Docker og Microservices hænger sammen i forhold til hyppige udrulninger.
Jeg glæder mig til at bruge denne viden i Museum Moss-projektet, hvor vi bygger en React-webapp. Jeg overvejer at køre både applikationen og WordPress-backenden i Docker, og måske hoste med Azure. Det bliver godt at afprøve mine nye færdigheder i et konkret projekt!

---

## Læringscirkel 4 (Uge 40-41): Frontend og Backend Containerization

### Mål

- **Viden:** Forstå hvordan man containeriserer en udviklingsopsætning med Docker, hvor både React frontend og WordPress backend kører i separate Docker-containere.
- **Færdigheder:** Opsæt Docker til at køre WordPress som headless CMS samt MySQL database. Integrér Docker Compose til at administrere flere containere i udviklingsmiljøet.
- **Kompetencer:** Brug Docker til at sikre en konsistent udviklingsopsætning for både frontend og backend, så projektet let kan deployeres på Azure.

### Læringsaktiviteter

- **Docker-dokumentation:** Læs om opsætning af flere containere med Docker Compose, og hvordan man opsætter en udviklingspipeline, der inkluderer frontend og backend.
- **Headless WordPress:** Brug WordPress Docker Image og bind det til en MySQL container for at køre headless CMS.

### Projekter

- **Containerize Museum Moss:** Opsæt hele projektet (React, WordPress, MySQL) i Docker-containere og integrér Docker Compose til at orkestrere hele miljøet.
- **[Thinking in React (A Step-by-Step Guide).pdf](https://github.com/user-attachments/files/17235548/Thinking.in.React.A.Step-by-Step.Guide.pdf):** En tutorial, der gennemgår forudsætningerne for at designe og bygge en hjemmeside med React.


### Evaluering af Læringscirkel 4: Frontend og Backend Containerization


---