# 🏠 Home - Cloud Native con Spring Boot

Questa wiki rappresenta il mio percorso pratico e teorico nell'apprendimento dello sviluppo di applicazioni cloud-native, seguendo il progetto "Polar Bookshop" ispirato al libro *Cloud Native Spring in Action* di Thomas Vitale. Documenterò i passi intrapresi nella realizzazione di questo progetto, incluse le scelte tecniche, i concetti appresi e le sfide affrontate.

## 🗺️ Indice della Wiki

[**🛠️ 1. Introduzione al Progetto e Note Teoriche**](https://github.com/V-Merola/Cloud-Native-with-Spring/wiki/Introduzione-al-progetto-e-note-teoriche)

[**⚙️ 2. Configurazione Esterna e Centralizzata**](https://github.com/V-Merola/Cloud-Native-with-Spring/wiki/Configurazione-esterna-e-centralizzata)

[**🗃️ 3. Persistenza e Gestione dei dati nel cloud**](https://github.com/V-Merola/Cloud-Native-with-Spring/wiki/Persistenza-e-Gestione-dei-dati-nel-cloud)
## 🌍 Panoramica del progetto

Il progetto si propone di costruire un'applicazione in grado di gestire un negozio online in un contesto cloud-native, seguendo i principi e le tecnologie più moderne. Ogni microservizio ha una propria logica e database, con una comunicazione asincrona tra i vari componenti tramite Kafka.

## ✨ Obiettivo del progetto
Apprendere i principi del Cloud Native Development

Sviluppare un’app basata su microservizi con Spring Boot

Integrare strumenti come Docker, Kubernetes, Grafana, Prometheus, etc.

## ⚙️ Tecnologie principali e Principi di sviluppo
- **Spring Boot** - Per la creazione dei microservizi.
- **Docker** - Per la containerizzazione dei servizi.
- **Kubernetes** - Per l'orchestrazione e il deploy dei container.
- **Kafka** - Per la gestione della comunicazione asincrona tra i microservizi.
- **Spring Cloud** - Per la gestione dei microservizi e delle configurazioni centralizzate.
- **Prometheus & Grafana** - Per il monitoraggio e la raccolta di metriche.
- **Eureka** - Per il Service Discovery.
### 12-Factor App e oltre
Principi alla base dello sviluppo moderno, come l’approccio **12 Factor App**, arricchito da:
- API-first design
- Separazione netta tra configurazione e codice
- Logging strutturato e centralizzato
- Statelessness e disposability dei processi
- Feature toggle con Spring Profiles

Pilastri fondamentali:

- Scalabilità automatica per gestire carichi variabili
- Resilienza e gestione elegante degli errori
- Loose Coupling tra componenti
- Observability tramite logs, metrics, tracing
- DevOps e CI/CD per iterazioni rapide e sicure

## 📦 Microservizi inclusi nel progetto
Al momento il progetto include i seguenti microservizi:

- **Catalog Service** - Gestisce il catalogo dei prodotti.  
  [Vai alla repo del Catalog Service](https://github.com/V-Merola/catalog-service)

_Nota: Altri microservizi verranno aggiunti in futuro._


## 🚀 Manutenzione
Questo progetto è in evoluzione. La wiki verrà aggiornata durante il percorso di apprendimento.

Ogni microservizio verrà documentato separatamente nella sua rispettiva repo. Per il momento l'unico servizio implementato è Catalog Service**

## 📚 Risorse e Materiale di riferimento

- [Repo originale del libro *Cloud Native Spring in Action* di Thomas Vitale](https://github.com/ThomasVitale/cloud-native-spring-in-action/tree/main)
- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [Docker Documentation](https://docs.docker.com/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Kafka Documentation](https://kafka.apache.org/documentation/)



## ✍️ Autore
[V-Merola](https://github.com/V-Merola)
Appunti personali pubblici per condividere esperienze, errori e soluzioni reali.


## 💬 Contatti
Per qualsiasi domanda o suggerimento, sentiti libero di aprire un issue o scrivimi direttamente.

