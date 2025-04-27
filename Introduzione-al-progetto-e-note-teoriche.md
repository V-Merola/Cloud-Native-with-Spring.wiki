# 🚀 Introduzione al progetto
### 🗺️ Indice:
[📦1. Catalog Service - Applicazione reale](#1-catalog-service)

[☁️2. Embedded server e modello di threading](#2-embedded-server-e-modello-di-threading)

[✅3. REST API con Spring MVC](#3-rest-api-con-spring-mvc)

[🌩️4. Testing](#4-testing)

[🔄5. Automazione della pipeline con GitHub Actions](#5-automazione-della-pipeline)

[⚙️6. Gestione configurazioni](#6-gestione-configurazioni)

[🔜7. Prossimi Step](#7-prossimi-step)

## 1. Catalog Service

Il primo microservizio sviluppato è **catalog-service**, disponibile nella mia repo: [catalog-service](https://github.com/V-Merola/catalog-service):

- Ho adottato l’approccio **Domain Driven Design (DDD)**, strutturando il progetto in modo modulare.
>Si concentra sull'organizzazione del codice attorno al dominio dell'applicazione (cioè, l'area di business in cui operi). Con DDD, dividi l'applicazione in moduli (chiamati bounded contexts) che rappresentano diverse parti del dominio. Ogni parte ha il proprio modello di dominio e la logica di business. L'idea è che ogni modulo dovrebbe essere indipendente e rappresentare in modo preciso un concetto del business.
>
>Quando usarlo: È utile per applicazioni complesse che devono modellare concetti specifici e operare con logiche di business complicate.
>
>Vantaggio: Offre una chiara separazione dei concetti e una struttura scalabile per applicazioni complesse.

- Ho costruito API REST semplice ma robusta per la gestione di un catalogo di libri, usando `Spring Web MVC` e `Spring Validation`.

>Endpoint | Method | Req. body | Status | Resp. body | Description
>-- | -- | -- | -- | -- | --
>/books | GET |   | 200 | Book[] | Get all the books in the catalog.
>/books | POST | Book | 201 | Book | Add a new book to the catalog.
>  |   |   | 422 |   | A book with the same ISBN already exists.
>/books/{isbn} | GET |   | 200 | Book | Get the book with the given ISBN.
>  |   |   | 404 |   | No book with the given ISBN exists.
>/books/{isbn} | PUT | Book | 200 | Book | Update the book with the given ISBN.
>  |   |   | 200 | Book | Create a book with the given ISBN.
>/books/{isbn} | DELETE |   | 204 |   | Delete the book with the given ISBN.

- Ho introdotto [test](#4-testing) automatizzati a più livelli (unitari, slice, integrazione) per garantire l’affidabilità del servizio.

### Spring Boot e container
Ho creato le prime applicazioni Spring Boot, preparandole per ambienti containerizzati:
- Creazione di immagini Docker leggere (con `spring-boot-maven-plugin` e `Dockerfile` personalizzato)
- Deploy simulato in ambiente Kubernetes tramite concetti come pod, service e ingress controller



### Bootstrapping e struttura del progetto
Ho avviato il progetto seguendo il principio "One codebase per app". Ho utilizzato Gradle e Maven per la gestione delle dipendenze, scegliendo Maven per il mio progetto `catalog-service`.
Tracciamento delle Dipendenze in un'Applicazione Cloud-Native

Ogni applicazione cloud-native dovrebbe essere tracciata nel proprio codice sorgente, e tutte le sue dipendenze dovrebbero essere dichiarate in un manifest utilizzando strumenti come Gradle o Maven.

### Esempio con Maven

Definire le dipendenze nel file `pom.xml`. Ad esempio, per aggiungere la dipendenza di Spring Boot:

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```
## 2. Embedded server e modello di threading
Studio di servlet container (es. Tomcat) con focus sulla gestione delle richieste HTTP e tuning di configurazioni per ambienti di produzione. In questa fase ho scelto Tomcat + Spring MVC per semplicità.
Le applicazioni cloud-native non dipendono dai server iniettati nell'ambiente. Invece, utilizzano un server incorporato e sono autosufficienti.

Spiegazione: Invece di fare affidamento su un server esterno come Tomcat o JBoss, le applicazioni cloud-native hanno un server incorporato che le rende facilmente distribuibili e scalabili in ambienti containerizzati come Docker.

⚙️Modello tradizionale vs cloud native

>Modello Tradizionale (pre-Spring Boot) | Modello Cloud Native (Spring Boot)
>-- | --
>Applicazioni impacchettate come WAR o EAR | Applicazioni impacchettate come JAR eseguibili
>Richiede un server esterno (es. Tomcat, WildFly) | Include un server incorporato (es. Tomcat)
>Maggiore complessità di deploy | Maggiore portabilità e semplicità
>Più costoso da mantenere | Più leggero e scalabile

## TomCat - Componenti Principali
>### 1. 🐶 Coyote → Il server HTTP interno di Tomcat
>È il componente che ascolta le richieste HTTP sulla porta (di default la 8080).
>
>Coyote è responsabile di:
>
>Ricevere le richieste HTTP dai client (es. browser).
>
>Inviarle al contenitore Servlet (Catalina) per l'elaborazione.
>
>Restituire la risposta HTTP al client.
>
>🔁 In breve: Coyote = gestore del protocollo HTTP

>### 2. 🐱 Catalina → Il contenitore di Servlet
>È il core engine di Tomcat.
>
>È quello che implementa la specifica Java Servlet API.
>
>Esegue il codice delle applicazioni Java Web (Servlet, JSP, ecc).
>
>Quando riceve una richiesta da Coyote, la indirizza alla Servlet corretta, la esegue e crea una risposta.

Tomcat è il server incorporato predefinito per le applicazioni Spring Boot, viene incluso direttamente dentro l’applicazione, nel file JAR finale, e può essere configurato tramite proprietà per personalizzare le porte su cui ascolta, le connessioni, i timeout e i thread. **Rende l'applicazione autonoma**

**application.properties:**
>
>```xml
># Porta su cui l'applicazione sarà in ascolto
>server.port=9001
>
># Timeout massimo per ricevere una richiesta HTTP dopo che la connessione TCP è stata accettata
>server.tomcat.connection-timeout=2s
>
># Timeout massimo per mantenere viva una connessione HTTP in attesa di nuove richieste
>server.tomcat.keep-alive-timeout=15s
>
># Numero massimo di thread per gestire richieste contemporanee
>server.tomcat.threads.max=50
>
># Numero minimo di thread che devono essere sempre attivi (creati all'avvio)
>server.tomcat.threads.min-spare=5
>
>```
L'interazione request/response fornita da un contenitore Servlet come Tomcat è sia sincrona che bloccante. Ogni thread gestisce una richiesta HTTP fino a quando non viene restituita una risposta.

Spiegazione: Questo significa che ogni richiesta HTTP è gestita da un singolo thread, il quale rimane occupato fino alla restituzione di una risposta. Durante questo processo, il server non può gestire altre richieste con lo stesso thread.

Concetto | Spiegazione
-- | --
Thread-per-request | Ogni richiesta usa un thread.
Thread pool | Insieme di thread pronti a lavorare.
max | Numero massimo di thread → limita il numero di richieste simultanee.
min-spare | Numero minimo di thread creati all’avvio.
Tuning | Dipende dal carico, dalle risorse e dal contesto (locale vs produzione).

---
## 3. REST API con Spring MVC

### **-✅ Definizione delle API prima della logica (API First)**
>

Obiettivo | Strumento | Output
-- | -- | --
Esplorazione API rapida | springdoc-openapi | Swagger UI (interattiva)
Documentazione verificata e formale | Spring REST Docs | HTML/PDF via test e Asciidoc
API-First Design (manualmente o tool) | OpenAPI YAML + Swagger Codegen | Contratti, validazione e scaffolding

>Il principio "API first" raccomanda di progettare l'API prima di implementare la logica di business per stabilire un contratto. In questo modo, altri >team possono sviluppare i loro servizi per consumare la tua applicazione basandosi sul contratto stesso, senza dover aspettare che l'applicazione sia >completata.
>
>**Esempio: **Se si sta creando un'API , si possono definire i vari endpoint e i metodi HTTP associati (GET, POST) prima di implementare la logica che >gestisce questi dati.
>In Spring MVC, le API REST sono implementate nelle classi @RestController.
>
>**Esempio:** Una classe **@RestController** che gestisce le richieste per ottenere informazioni su eventi:
>```xml
>@RestController
>public class EventController {
>    @GetMapping("/events")
>    public List<Event> getEvents() {
>        return eventService.getAllEvents();
>    }
>}
>```
>Ogni metodo del controller REST gestisce una richiesta in ingresso con un metodo specifico (GET, POST, PUT, DELETE) e un endpoint (ad esempio, /books).
>
>**Esempio:** Un metodo del controller che gestisce una richiesta POST per creare un nuovo evento sportivo:
>
>```xml
>@PostMapping("/events")
>public Event createEvent(@RequestBody Event event) {
>    return eventService.createEvent(event);
>}
>```
>I metodi del controller possono dichiarare quali endpoint e operazioni gestiscono tramite le annotazioni @GetMapping, @PostMapping, @PutMapping, >@DeleteMapping e @RequestMapping.
>
>Esempio: Un metodo che gestisce una richiesta PUT per aggiornare un evento:
>```xml
>@PutMapping("/events/{id}")
>public Event updateEvent(@PathVariable Long id, @RequestBody Event event) {
>    return eventService.updateEvent(id, event);
>}
>```
### **-✅ Validazione dati con `@Valid`**

>I metodi di una classe @RestController possono convalidare il corpo della richiesta HTTP prima che avvenga l'elaborazione applicando l'annotazione @Valid.
>
>**Esempio:** Utilizzando @Valid per convalidare un oggetto Event prima che venga elaborato:
>```xml
>@PostMapping("/events")
>public Event createEvent(@Valid @RequestBody Event event) {
>    return eventService.createEvent(event);
>}
>```
>
>I vincoli di validazione per un determinato oggetto Java sono definiti utilizzando le annotazioni dell'API Java Bean Validation sui campi (ad esempio, @NotBlank, @Pattern, @Positive).
>
>**Esempio:** Per un oggetto Event che richiede un nome non vuoto e una data di inizio positiva:
>
>```xml
>public class Event {
>    @NotBlank
>    private String name;
>    
>    @Future
>    private LocalDateTime startDate;
>}
>```
### **-✅ Gestione errori centralizzata con `@ControllerAdvice`**


>Le eccezioni Java sollevate durante l'elaborazione di una richiesta HTTP possono essere mappate su un codice di stato HTTP e un corpo in una classe >centralizzata @RestControllerAdvice, separando la gestione delle eccezioni per l'API REST dal codice che solleva l'eccezione.
>
>**Esempio:** Gestire le eccezioni in una classe @RestControllerAdvice:
>
>```xml
>@RestControllerAdvice
>public class GlobalExceptionHandler {
>    @ExceptionHandler(EventNotFoundException.class)
>    public ResponseEntity<String> handleEventNotFound(EventNotFoundException ex) {
>        return new ResponseEntity<>("Event not found", HttpStatus.NOT_FOUND);
>    }
>}
>```

### **-✅  Evoluzione e versionamento delle API (versioning tramite URI e header)**
>Il versionamento delle API è fondamentale per permettere l’evoluzione del backend senza rompere la compatibilità con i client esistenti. I due approcci >più comuni sono:
>
>Versioning tramite URI: la versione è visibile direttamente nell’endpoint (es. /api/v1/events).
>
>Versioning tramite Header: la versione è specificata in un header personalizzato (es. Accept: application/vnd.company.v1+json).
>
>**Esempio con URI:**
>
>```xml
>@RestController
>@RequestMapping("/api/v1/events")
>public class EventControllerV1 {
>    @GetMapping
>    public List<Event> getEventsV1() {
>        return service.getEvents();
>    }
>}
>```
>
>**Esempio con Header:**
>
>```xml
>@RestController
>@RequestMapping("/api/events")
>public class EventControllerHeaderVersioning {
>
>    @GetMapping(produces = "application/vnd.myapp.v1+json")
>    public List<EventV1> getEventsV1() {
>        return service.getEventsV1();
>    }
>
>    @GetMapping(produces = "application/vnd.myapp.v2+json")
>    public List<EventV2> getEventsV2() {
>        return service.getEventsV2();
>    }
>}
>```
>**Nota:** L’approccio tramite URI è più semplice da implementare e più leggibile, mentre quello via header è più elegante e conforme a REST, ma può >complicare il supporto da parte di strumenti come Swagger o Postman.

---

## 4. Testing
### **-🧪 Unit test con JUnit 5 e Mockito**

>I test unitari non sono consapevoli della configurazione di Spring ma possono essere scritti come test Java standard utilizzando strumenti familiari >come JUnit, Mockito e AssertJ.
>
>**Esempio:** Un semplice test unitario con JUnit per un servizio che gestisce eventi:
>
>```xml
>@Test
>public void testCreateEvent() {
>    Event event = new Event("Match", LocalDateTime.now());
>    when(eventService.createEvent(any(Event.class))).thenReturn(event);
>    
>    Event createdEvent = eventController.createEvent(event);
>    assertThat(createdEvent.getName()).isEqualTo("Match");
>}
>```
>
### **-🧪 Test di integrazione con `@SpringBootTest`**

>I test di integrazione necessitano di un contesto applicativo Spring per essere eseguiti. Un contesto applicativo completo, incluso un server >incorporato opzionale, può essere inizializzato per il testing utilizzando l'annotazione @SpringBootTest.
>
>**Esempio:** Un test di integrazione che carica il contesto di Spring:
>
>```xml
>@SpringBootTest
>public class EventControllerIntegrationTest {
>    @Autowired
>    private EventController eventController;
>
>    @Test
>    public void testGetEvents() {
>        List<Event> events = eventController.getEvents();
>        assertThat(events).isNotEmpty();
>    }
>}
>```

### **-🧪 Test dei controller REST con `@WebMvcTest`**

>Quando i test si concentrano solo su una "parte" dell'applicazione e necessitano solo di una parte della configurazione, Spring Boot fornisce diverse >annotazioni per test di integrazione più mirati. Quando utilizzi queste annotazioni, viene inizializzato un contesto applicativo Spring, ma solo i >componenti e le parti di configurazione utilizzati dalla specifica funzionalità vengono caricati.
>
>**Esempio:** Utilizzare @WebMvcTest per testare solo i componenti di Spring MVC:
>
>```xml
>@WebMvcTest(EventController.class)
>public class EventControllerTest {
>    @Autowired
>    private MockMvc mockMvc;
>
>    @Test
>    public void testGetEvents() throws Exception {
>        mockMvc.perform(get("/events"))
>               .andExpect(status().isOk())
>               .andExpect(jsonPath("$.length()").value(3));
>    }
>}
>```
### **-🧪 Test JSON con `@JsonTest` per testare la serializzazione e deserializzazione JSON.**

>**Esempio:** Utilizzare @JsonTest per testare la corretta serializzazione di un oggetto Event:
>
>```xml
>@JsonTest
>public class EventJsonTest {
>    @Autowired
>    private JacksonTester<Event> json;
>
>    @Test
>    public void testSerializeEvent() throws Exception {
>        Event event = new Event("Match", LocalDateTime.now());
>        assertThat(this.json.write(event)).isEqualToJson("/event.json");
>    }
>}
>```
---
## 5. Automazione della pipeline
### **-🔄 Costruzione della CI pipeline con GitHub Actions e Automazione della fase di commit: build, test, lint**

>GitHub Actions è uno strumento fornito da GitHub per dichiarare pipeline (o workflow) per automatizzare i compiti. Può essere utilizzato per creare una >pipeline di deployment.
>
>**Esempio:** Un esempio di workflow YAML per GitHub Actions che esegue una build e un deployment:
>
>```xml
>name: Commit Stage
>on: push
>
>jobs:
>  build:
>    name: Build and Test
>    runs-on: ubuntu-22.04
>    permissions:
>      contents: read
>      checks: write
>      security-events: write
>    steps:
>      - name: Checkout del codice sorgente
>        uses: actions/checkout@v3
>
>      - name: Configura JDK
>        uses: actions/setup-java@v3
>        with:
>          java-version: '17'
>          distribution: temurin
>          cache: maven
>
>      - name: Scansione vulnerabilità del codice
>        uses: anchore/scan-action@v3
>        id: scan
>        with:
>          path: "${{ github.workspace }}"
>          fail-build: false
>          severity-cutoff: high
>#acs-report-enable: true
>
>      - name: Carica il report delle vulnerabilità
>        uses: github/codeql-action/upload-sarif@v3
>        if: success() || failure()
>        with:
>          sarif_file: ${{ steps.scan.outputs.sarif }}
>
>      - name: Build, test unitari e test di integrazione
>        run: |
>          mvn -X clean verify
>      - name: Salva risultati dei test
>        if: always()
>        uses: actions/upload-artifact@v4
>        with:
>          name: risultati-test
>          path: |
>            target/surefire-reports/
>            target/failsafe-reports/
>      - name: Riepilogo test unitari
>        if: always()
>        uses: dorny/test-reporter@v1
>        with:
>          name: Unit Test Report
>          path: target/surefire-reports/*.xml
>          reporter: java-junit
>          fail-on-error: false
>
>
>```

---
## 6. Gestione configurazioni

###📄 Spring Boot configuration model
### **✅ Astrazione Environment di Spring**
>L’astrazione Environment fornisce un’interfaccia unificata per accedere a:
>
>>Proprietà (key/value) definite esternamente
>
>>Profili attivi (gruppi logici di configurazioni)

### **🔑 Proprietà: configurazione esternalizzata**
>Le proprietà sono coppie chiave/valore utilizzate per memorizzare parametri di configurazione (es. porte, flag, URL di database).
>
>Possono essere accedute in due modi:
>
>Con l’annotazione @Value("${nome.proprieta}")
>
>Oppure mappandole in un bean Java con @ConfigurationProperties(prefix = "...")

>```xml
>@Value("${app.name}")
>private String appName;
>```

>```xml
>@ConfigurationProperties(prefix = "app")
>public class AppProperties {
>  private String name;
>  // getter e setter
>}
>```

📊 Ordine di Precedenza delle Proprietà
>Spring Boot carica le proprietà da più fonti, seguendo un ordine di precedenza (dalla più alta >alla più bassa):
>
>1.Argomenti da riga di comando
>
>2.Variabili di sistema JVM
>
>3.Variabili d’ambiente del sistema operativo
>
>4.File di configurazione specifici per profilo (es. application-dev.yml)
>
>5.File di configurazione generici (application.yml)

- Utilizzo di `.properties` e `.yml`
- Profili Spring per separare ambienti (dev, test, prod):

### **📦 Profili: gruppi logici di bean**
>I profili in Spring sono gruppi logici di bean o configurazioni che vengono caricati solo se il >profilo corrispondente è attivo.
>
>Si attivano in vari modi:
>
>Via file application.yml:
>
>```xml
>spring:
>  profiles:
>    active: dev
>```
>
>O via CLI:
>
>```xml
>mvn spring-boot:run -Dspring-boot.run.profiles=dev
>```
>Per limitare un bean a uno specifico profilo:
>
>```xml
>@Profile("dev")
>@Component
>public class DevOnlyBean { ... }
>```
---------------------------------------

### **✨ Alternativa ai Profili con @ConditionalOnProperty**
>Nel caso in cui non si vogliano gestire più file di configurazione per ciascun ambiente, si può >ricorrere a un approccio più dinamico e centralizzato utilizzando @ConditionalOnProperty.

>Questa annotazione permette di attivare o disattivare i bean in base a specifiche proprietà di configurazione, in modo simile a un "profilo falso". Puoi gestire la logica di attivazione direttamente all'interno del file di configurazione, senza dipendere dai profili.
>
>Esempio di utilizzo di @ConditionalOnProperty:
>```xml
>@Component
>@ConditionalOnProperty(name = "polar.testdata.enabled", havingValue = "true", matchIfMissing = >true)
>public class TestDataLoader {
>
>    public void loadTestData() {
>       // Carica i dati di test se la proprietà è abilitata
>    }
>}
>```
>
>E nel file **application.yml**:

>```xml
>polar:
>  testdata:
>    enabled: true
>```
>
>In questo esempio, il bean TestDataLoader verrà caricato solo se la proprietà polar.testdata.enabled è impostata a true o è assente (grazie all'opzione matchIfMissing).

### **✨Combinare @ConfigurationProperties con @ConditionalOnProperty**
>Un ulteriore miglioramento della gestione delle configurazioni esterne è l'uso combinato di @ConfigurationProperties e @ConditionalOnProperty.
>
>@ConfigurationProperties consente di raggruppare e centralizzare le configurazioni, mentre @ConditionalOnProperty può essere utilizzato per attivare o disattivare questi bean in base al valore delle proprietà.
>
>**Esempio:**
>
>Classe di configurazione con @ConfigurationProperties:
>
>```xml
>@ConfigurationProperties(prefix = "polar.testdata")
>public class TestDataProperties {
>    private boolean enabled;
>
>    // Getter e Setter
>}
>```
>Bean condizionale che usa @ConditionalOnProperty:
>
>```xml
>@Component
>@ConditionalOnProperty(name = "polar.testdata.enabled", havingValue = "true", matchIfMissing = true)
>public class TestDataLoader {
>
>    private final TestDataProperties testDataProperties;
>
>    public TestDataLoader(TestDataProperties testDataProperties) {
>        this.testDataProperties = testDataProperties;
>    }
>
>    @EventListener(ApplicationReadyEvent.class)
>    public void loadTestData() {
>        if (testDataProperties.isEnabled()) {
>            // Carica i dati di test
>        }
>    }
>}
>```
>In questo caso, i bean e le configurazioni vengono attivati o disattivati in base alle >proprietà, senza bisogno di configurare profili separati. Il comportamento dinamico viene >determinato dalle impostazioni nel file di configurazione (come application.yml).
>
>**Vantaggi dell'approccio con @ConditionalOnProperty**
>
>**Flessibilità:** Puoi attivare o disattivare comportamenti specifici senza modificare il codice dei bean.
>
>**Centralizzazione:** Tutte le modifiche sono centralizzate nel file di configurazione, migliorando la manutenibilità e riducendo la necessità di profili separati.
>
>**Semplicità:** Gestire le configurazioni diventa semplice e chiaro, senza dover fare affidamento su profili espliciti come dev, prod o test.

Questo aggiornamento permette di integrare la gestione dinamica delle configurazioni e dei bean nel progetto, aumentando la flessibilità senza complicare troppo la struttura. Ora, si può evitare l'uso eccessivo dei profili, centralizzando tutto nella configurazione tramite **@ConditionalOnProperty.**


---------------------------------------


### 7. Prossimi step 
## 👉🔗[Configurazione esterna e centralizzata](https://github.com/V-Merola/Cloud-Native-with-Spring/wiki/Configurazione-esterna-e-centralizzata)
- Parametri passati via CLI, variabili d’ambiente e JVM args
- Introduzione di **Spring Cloud Config Server**
- Git come backend della configurazione
- Setup di client resilienti e runtime refresh della config


