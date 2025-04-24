# Roadmap di sviluppo - Progetto Cloud Native con Spring Boot

Questo repository rappresenta il mio percorso pratico e teorico nell'apprendimento dello sviluppo di applicazioni cloud-native, seguendo il progetto "Polar Bookshop" ispirato al libro *Cloud Native Spring in Action* di Thomas Vitale. Di seguito una roadmap documentata dei concetti e delle tecnologie che ho studiato e applicato.

## 🌩️ Fondamenti Cloud Native

Ho iniziato comprendendo cosa significhi "cloud native" oggi: un approccio che unisce architetture distribuite, automazione e cultura DevOps. Non si tratta solo di dove viene eseguita l’app, ma di **come viene progettata e gestita**. I pilastri fondamentali:
- **Scalabilità automatica** per gestire carichi variabili
- **Resilienza** e gestione elegante degli errori
- **Loose Coupling** tra componenti
- **Observability** tramite logs, metrics, tracing
- **DevOps e CI/CD** per iterazioni rapide e sicure

Ho approfondito anche i diversi modelli del cloud computing: IaaS, PaaS, CaaS, FaaS, SaaS e le implicazioni architetturali di ciascuno.

## 🧰 Principi di sviluppo e tecnologie

### 12-Factor App e oltre
Ho studiato i principi alla base dello sviluppo moderno, come l’approccio **12 Factor App**, arricchito da:
- API-first design
- Separazione netta tra configurazione e codice
- Logging strutturato e centralizzato
- Statelessness e disposability dei processi
- Feature toggle con Spring Profiles

### Spring Boot e container
Ho creato le prime applicazioni Spring Boot, preparandole per ambienti containerizzati:
- Creazione di immagini Docker leggere (con `spring-boot-maven-plugin` e `Dockerfile` personalizzato)
- Deploy simulato in ambiente Kubernetes tramite concetti come pod, service e ingress controller

## 📦 Catalog Service - Applicazione reale

Il primo microservizio sviluppato è `[catalog-service](https://github.com/V-Merola/catalog-service)`, disponibile nella mia repo: [catalog-service](https://github.com/V-Merola/catalog-service). Questa è stata la mia prima esperienza concreta nell'applicare i principi cloud-native:

- Ho adottato l’approccio **Domain Driven Design (DDD)**, strutturando il progetto in modo modulare.
- Ho costruito un'API REST semplice ma robusta per la gestione di un catalogo di libri, usando `Spring Web`, `Spring Validation` e `Spring Data JPA`.
- Ho introdotto test automatizzati a più livelli (unitari, slice, integrazione) per garantire l’affidabilità del servizio.
- Ho imparato a modellare correttamente le entità e i DTO per separare i livelli di dominio e presentazione.

## 🚀 Sviluppo dell'applicazione

### Bootstrapping e struttura del progetto
Ho avviato il progetto seguendo il principio "One codebase per app". Ho utilizzato Gradle e Maven per la gestione delle dipendenze, scegliendo Gradle per il mio progetto `catalog-service`.

### Embedded server e modello di threading
Studio delle differenze tra servlet container (es. Tomcat) e WebFlux, con focus sulla gestione delle richieste HTTP e tuning di configurazioni per ambienti di produzione. In questa fase ho scelto Tomcat + Spring MVC per semplicità.

### REST API con Spring MVC
- Definizione delle API prima della logica (API First)
- Validazione dati con `@Valid`
- Gestione errori centralizzata con `@ControllerAdvice`
- Evoluzione e versionamento delle API (versioning tramite URI e header)

### Testing
- Unit test con JUnit 5 e Mockito
- Test di integrazione con `@SpringBootTest`
- Test dei controller REST con `@WebMvcTest`
- Test JSON con `@JsonTest`

### Automazione della pipeline
- Costruzione della CI pipeline con GitHub Actions
- Automazione della fase di commit: build, test, lint

## ⚙️ Gestione configurazioni esterne

### Spring Boot configuration model
- Utilizzo di `.properties` e `.yml`
- Profili Spring per separare ambienti (dev, test, prod)

### Configurazione esterna e centralizzata
- Parametri passati via CLI, variabili d’ambiente e JVM args
- Introduzione di **Spring Cloud Config Server**
- Git come backend della configurazione
- Setup di client resilienti e runtime refresh della config

---

Prossimi step: approfondire comunicazione asincrona con Kafka, Service Discovery con Eureka e gestione dei segreti con Vault. Ogni milestone viene documentata qui per condividere il percorso e mostrare concretamente le mie competenze in ambito Spring, DevOps e cloud native.