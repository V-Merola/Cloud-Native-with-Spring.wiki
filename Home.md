# Roadmap di sviluppo - Progetto Cloud Native con Spring Boot

Questo repository rappresenta il mio percorso pratico e teorico nell'apprendimento dello sviluppo di applicazioni cloud-native, seguendo il progetto "Polar Bookshop" ispirato al libro *Cloud Native Spring in Action* di Thomas Vitale. Di seguito appunti dei concetti e delle tecnologie che ho studiato e applicato.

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

Il primo microservizio sviluppato è `[catalog-service] (https://github.com/V-Merola/catalog-service)`, disponibile nella mia repo: [catalog-service](https://github.com/V-Merola/catalog-service):

- Ho adottato l’approccio **Domain Driven Design (DDD)**, strutturando il progetto in modo modulare.
- Ho costruito un'API REST semplice ma robusta per la gestione di un catalogo di libri, usando `Spring Web`, `Spring Validation` e `Spring Data JPA`.
- Ho introdotto test automatizzati a più livelli (unitari, slice, integrazione) per garantire l’affidabilità del servizio.
- Ho imparato a modellare correttamente le entità e i DTO per separare i livelli di dominio e presentazione.

