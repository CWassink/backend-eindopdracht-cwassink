# backend-eindopdracht-cwassink
# DagKompas – Backend (web-API)

GitHub: https://github.com/CWassink/backend-eindopdracht-cwassink

## Inhoudsopgave
1. Inleiding
2. Benodigdheden
3. Projectstructuur en gebruikte technieken
4. Installatie en configuratie
5. De applicatie starten
6. Testen
7. Testgebruikers en rollen

## 1. Inleiding
DagKompas is een applicatie bedoeld voor kinderen/cliënten die een visueel overzicht nodig
hebben om dagelijkse bezigheden op te breken in kleinere stukjes. Hierdoor zijn taken behapbaar 
en makkelijker zelfstandig uit te voeren.

Deze repository bevat de web-API (backend) van DagKompas. De React-frontend staat in een aparte repository:
https://github.com/CWassink/frontend-eindopdracht-cwassink

Als verzorger kun je: 

- Dagschema's aanmaken met taken en subtaken.

- Pictogrammen uploaden die het visuele aspect van de taak versterken.

- Dagschema downloaden als PDF en deze uitprinten, mocht het kind/cliënt niet met een applicatie
kunnen/mogen omgaan.

- Kinderen/cliënten toevoegen en de voortgang bijhouden van de taken, zo kan je hulp aanbieden
wanneer dat nodig lijkt.


Als kind/cliënt kun je:

- Dagschema bekijken, zo is er zicht op wat er die dag van je verwacht wordt.

- Individuele taken openen waar het pictogram te zien is.
Na het afvinken van de subtaken kan er gedrukt worden op de knop "Taak klaar!" waarna
er kort confetti in beeld komt met een tekst "Goed gedaan!".


Inloggen gebeurd via Keycloak, daar worden eveneens de rollen gekoppeld.




## 2. Benodigdheden

- [Java JDK 21](https://adoptium.net) - De programmeertaal waarin deze applicatie is geschreven.
- [Keycloak 26.8.1](https://www.keycloak.org/downloads) - oplossing die wordt gebruikt voor gebruikersauthenticatie, autorisatie (rollen/rechten) en het uitgeven van JWT-tokens.
Let op: Keycloak heeft Java 25 of hoger nodig (de backend zelf draait op Java 21)
- [Maven](https://maven.apache.org/download.cgi) - niet apart nodig: het project bevat de Maven Wrapper (mvnw).
de build- en dependency-manager van dit project. 
Maven beheert alle externe bibliotheken via het pom.xml-bestand en automatiseert het compileren, testen en verpakken van de code.
- [PostgreSQL 16 of hoger](https://www.postgresql.org/download) - 	het databasesysteem dat wordt gebruikt om alle applicatiegegevens gestructureerd en veilig op te slaan.
- [Postman](https://www.postman.com/downloads) - API-platform dat tijdens het ontwikkelen wordt gebruikt om HTTP-verzoeken (zoals GET, POST, PUT en DELETE) te versturen en de antwoorden van de backend te testen.


## 3. Projectstructuur en gebruikte technieken

```
eindopdracht/
├── keycloak/               # Realm-export (DagKompas-realm.json) met clients, rollen en testgebruikers
├── src/
│   ├── main/
│   │   ├── java/nl/novi/eindopdracht/
│   │   │   ├── config/        # Beveiligings- en applicatieconfiguraties (zoals Spring Security & JWT-validatie en CORS)
│   │   │   ├── controllers/   # REST-endpoints die binnenkomende HTTP-requests afhandelen
│   │   │   ├── dtos/          # Data Transfer Objects voor veilige data-uitwisseling via de API
│   │   │   ├── entities/      # Database-modellen die overeenkomen met de tabellen in PostgreSQL
│   │   │   ├── enums/         # Vaste keuzelijsten en statuswaarden (bijv. rollen of statussen)
│   │   │   ├── exceptions/    # Custom foutmeldingen en centrale afhandeling van errors
│   │   │   ├── mappers/       # Vertalen van Entities naar DTO's en andersom
│   │   │   ├── repositories/  # Interfaces voor database-interactie en queries (Spring Data JPA)
│   │   │   └── services/      # Bevat de bedrijfslogica en vormt de brug tussen controller en repository
│   │   └── resources/
│   │       ├── application.properties  # Instellingen voor databaseverbinding, serverpoort en Keycloak
│   │       └── data.sql                # SQL-script om de database bij opstarten te vullen met testdata
│   └── test/               # Unit- en integratietesten voor het controleren van de applicatielogica
├── mvnw / mvnw.cmd         # Maven Wrapper scripts om het project te bouwen zonder lokale Maven-installatie
└── pom.xml                 # Maven-configuratie met alle projectafhankelijkheden (dependencies) en plugins
```
- Spring Boot: Bouwt en start de Java-backend snel met standaardconfiguratie en een ingebouwde server.
- Maven: Beheert dependencies via pom.xml en automatiseert compileren, testen en bouwen.
- Spring Data JPA / Hibernate: Koppelt Java-entities aan de database en regelt queries zonder veel dat je zelf SQL hoeft te schrijven.
- PostgreSQL: Slaat alle applicatiegegevens gestructureerd op in een relationele database.
- Spring Security met OAuth2 Resource Server (JWT): Beschermt endpoints en valideert binnenkomende JWT-tokens.
- Keycloak: Regelt inloggen, gebruikersrollen en het uitgeven van tokens.
- OpenPDF: Genereert PDF-documenten vanuit de applicatie.
- JUnit 5, Mockito en MockMvc: Test services, dependencies en HTTP-endpoints geautomatiseerd.

## 4. Installatie en configuratie

### 4.1 Database

1. **Database aanmaken**
   Maak in PostgreSQL een nieuwe, lege database aan met de naam `eindopdracht`. Dit kan op twee manieren:
    * **Via pgAdmin:** Klik met de rechtermuisknop op *Databases* → kies *Create* → *Database...* → vul bij *Database* de naam `eindopdracht` in en klik op *Save*.
   * **Via SQL Shell (psql):** open *SQL Shell (psql)* via het startmenu (wordt met PostgreSQL meegeïnstalleerd). Druk bij Server, Database, Port en Username op Enter om de standaardwaarden te gebruiken, vul je PostgreSQL-wachtwoord in, en voer dan uit:

2. **Inloggegevens controleren**
   De applicatie gaat standaard uit van de gebruiker `postgres` op poort `5432`. Gebruik je een andere gebruikersnaam, poort of een eigen wachtwoord? Pas deze gegevens dan aan in `src/main/resources/application.properties`:
   ```properties
   spring.datasource.url=jdbc:postgresql://localhost:5432/eindopdracht
   spring.datasource.username=postgres
   spring.datasource.password=password
   ```

3. **Tabellen & testdata**
   Je hoeft zelf geen tabellen aan te maken. Bij het opstarten van de applicatie genereert **Hibernate** automatisch alle benodigde tabellen en vult `data.sql` de database direct met testdata.

### 4.2 Keycloak

1. **Downloaden**
   Download **Keycloak 26.8.1** via de officiële website van Keycloak en pak het bestand ergens op je computer uit.

2. **Keycloak starten**
   Open een terminal in de uitgepakte map van Keycloak en start de server op poort `9090`:
    * **Windows:**
      ```bash
      bin\kc.bat start-dev --http-port 9090
      ```
    * **Mac / Linux:**
      ```bash
      bin/kc.sh start-dev --http-port 9090
      ```
   > **Waarom poort 9090?** De Spring Boot-backend draait standaard al op poort `8080`. Door Keycloak op poort `9090` te starten, voorkomen we een poortconflict.

3. **Admin-account aanmaken**
   Wanneer je Keycloak voor de eerste keer start, open je `http://localhost:9090` in je browser en maak je een nieuw admin-account aan.

4. **Realm importeren**
    * Log in met je zojuist aangemaakte admin-account.
    * Klik linksboven op het keuzemenu van de realms (hier staat standaard *Keycloak* of *master*) en kies **Create realm**.
    * Klik op **Browse**, selecteer het bestand `keycloak/DagKompas-realm.json` uit dit project en klik op **Create**.

5. **Nieuw client-secret genereren**
   > Het secret is om veiligheidsredenen niet in de export opgenomen.
    * Zorg dat je in de realm **DagKompas** zit en ga in het linkermenu naar **Clients** → **DagKompas-backend**.
    * Open het tabblad **Credentials** en klik op **Regenerate**.
    * Kopieer het nieuwe gegenereerde secret; dit heb je straks nodig in **stap 4.3**.


### 4.3 Omgevingsvariabele instellen

1. **Waarom dit nodig is**
   De backend gebruikt het client-secret uit stap 4.2 om veilig te communiceren met Keycloak, bijvoorbeeld wanneer een verzorger een nieuw kind aanmaakt. Dit secret staat niet hardcoded in `application.properties`, maar wordt uitgelezen uit de omgevingsvariabele `KEYCLOAK_CLIENT_SECRET`.

2. **Omgevingsvariabele instellen**
   Open de terminal waarin je straks ook de backend gaat starten, vervang `jouw-secret` door het gekopieerde secret uit Keycloak en voer het commando voor jouw systeem uit:

    * **Windows (Opdrachtprompt / CMD):**
      ```cmd
      set KEYCLOAK_CLIENT_SECRET=jouw-secret
      ```
    * **Windows (PowerShell):**
      ```powershell
      $env:KEYCLOAK_CLIENT_SECRET="jouw-secret"
      ```
    * **Mac / Linux:**
      ```bash
      export KEYCLOAK_CLIENT_SECRET=jouw-secret
      ```

   > **Let op:** Deze instelling is tijdelijk en geldt alleen voor dat specifieke terminalvenster. Sluit je het venster of open je een nieuwe terminal, dan moet je de variabele opnieuw instellen. Zonder deze variabele start de backend wel, maar werkt **Kind toevoegen** niet.

## 5. De applicatie starten

1. **Controleer de volgorde**
   Zorg ervoor dat zowel **PostgreSQL** (stap 4.1) als **Keycloak** (stap 4.2) al actief zijn voordat je de backend opstart.

2. **Navigeer naar de projectmap**
   Gebruik **dezelfde terminal** waarin je zojuist de omgevingsvariabele hebt ingesteld (stap 4.3) en ga naar de hoofdmap van het backend-project:
   ```bash
   cd pad/naar/de/backend
   ```
   > **Tip:** open de terminal direct in de juiste map door in de Verkenner de backend-map te openen, `cmd` in de adresbalk te typen en op Enter te drukken. Heb je het project als zip gedownload, dan heet de map `backend-eindopdracht-cwassink-main` (soms staat die map na het uitpakken dubbel genest).

3. **Start de backend**
   Voer het startcommando voor jouw besturingssysteem uit:
    * **Windows:**
      ```cmd
      mvnw.cmd spring-boot:run
      ```
    * **Mac / Linux:**
      ```bash
      ./mvnw spring-boot:run
      ```

4. **Controleer of de applicatie draait**
   De backend is klaar voor gebruik zodra de melding `Started EindopdrachtApplication` in de terminal verschijnt. De API is nu bereikbaar op `http://localhost:8080`.

   > **Let op:** Bij elke herstart wordt de database automatisch leeggemaakt en opnieuw gevuld met de testdata uit `data.sql`. De dagschema's in deze testdata krijgen hierbij automatisch de datum van vandaag, zodat er direct actuele gegevens zichtbaar zijn.


## 6. Testen

### 6.1 Geautomatiseerde tests

1. **Tests uitvoeren**
   Open een terminal in de hoofdmap van de backend en voer het testcommando voor jouw besturingssysteem uit:
    * **Windows:**
      ```cmd
      mvnw.cmd test
      ```
    * **Mac / Linux:**
      ```bash
      ./mvnw test
      ```
   > **Let op:** Voor het draaien van de geautomatiseerde tests hoeven PostgreSQL en Keycloak **niet** actief te zijn.

2. **Gebruikte testtools**
    * **JUnit 5 & Mockito:** Voor het geïsoleerd testen van de bedrijfslogica (unit-tests).
    * **Spring Boot Test & MockMvc:** Voor het testen van de REST-endpoints en HTTP-responses (integratietests).
    * **H2 Database:** Een tijdelijke in-memory database die tijdens de tests wordt gebruikt in plaats van PostgreSQL.

3. **Testdekking & overzicht**
    * **Unit-tests:** `UserServiceTest` (10 tests) en `AccessServiceTest` (11 tests). Beide serviceklassen behalen **100% line coverage**.
    * **Integratietests:** `ScheduleControllerIntegrationTest` (2 tests) voor het testen van de volledige keten van endpoint tot database.

---

### 6.2 Handmatig testen met Postman

1. **Collectie importeren**
   Importeer de Postman-collectie DagKompas API.postman_collection.json uit de map postman/ van dit project. (Zie de API-documentatie voor de exacte instellingen.)*

2. **Token ophalen & endpoints testen**
    * Open in Postman het tabblad **Authorization**, kies als type **OAuth 2.0** en vraag een nieuw access token op via Keycloak.
    * **Let op:** Een opgehaald token is **30 minuten** geldig. Verlopen tokens geven een `401 Unauthorized`-melding; vraag in dat geval een nieuw token aan.
3. **Pictogram uploaden**
   Wil je een pictogram uploaden (via de app of via Postman)? In de frontend-repo staat de map `voorbeeldpictogrammen` met afbeeldingen die je hiervoor kunt gebruiken.

## 7. Testgebruikers & Rollen

De onderstaande testaccounts zijn opgenomen in de Keycloak realm-export (`DagKompas-realm.json`) en gekoppeld aan de testdata in `data.sql`:

Alle testgebruikers hebben het wachtwoord: `wachtwoord`

| Gebruikersnaam | Naam   | Rol |
| :--- |:-------| :--- |
| `caregiver1` | Pietje  | `CAREGIVER` |
| `client1` | Marie  | `CLIENT` |
| `client2` | Kees   | `CLIENT` |

### Rechten per rol

* Iemand die zich registreert, krijgt automatisch de rol "Caregiver". Kinderen maak je aan via de app, met Kind toevoegen.
* **CAREGIVER:** Mag kinderen toevoegen, dagschema's en taken aanmaken, pictogrammen uploaden, voortgang bekijken en een PDF van het schema downloaden.
* **CLIENT:** Mag het eigen dagschema bekijken, subtaken afvinken en taken afronden.
