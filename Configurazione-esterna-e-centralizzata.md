### **🗺️ Indice:**

[💻 1.Parametri passati via CLI, variabili d’ambiente e JVM args](#1-parametri-passati-via-cli-variabili-dambiente-e-jvm-args)

[🐙 2.Git come backend della configurazione](#2-git-come-backend-della-configurazione)

[☁️ 3.Introduzione di Spring Cloud Config Server](#3-introduzione-di-spring-cloud-config-server)

[🔄 4.Setup di client resilienti e runtime refresh della config](#4-setup-di-client-resilienti-e-runtime-refresh-della-config)

---

## **1. Parametri passati via CLI, variabili d’ambiente e JVM args**

### **1.1. Configurare un'applicazione Spring Boot con argomenti da linea di comando (CLI arguments)**
Quando lanci l'applicazione con ` java -jar ` aggiungendo argomenti tipo:

>```xml
>java -jar build/libs/catalog-service-0.0.1-SNAPSHOT.jar --polar.greeting="Welcome to the catalog from CLI"
>```
>Gli argomenti ` --nome.proprieta=valore ` vengono automaticamente convertiti in proprietà `(polar.greeting = Welcome to the catalog from CLI)` da Spring >Boot.
>
>Spring li inserisce nell'oggetto Environment interno dell'app.
>
>Hanno la priorità più alta → quindi sovrascrivono tutto quello che hai messo in ` application.yml `  o ` application.properties `.
>
>**Esempio:**
>
>Se in ` application.yml  `avevi ` polar.greeting: Hello ` , prende quello da CLI ` (Welcome to the catalog from CLI) `.

### **1.2. Configurare con proprietà di sistema JVM (-D option)**

>Un altro modo è usare proprietà JVM:
>
>```xml
>java -Dpolar.greeting="Welcome to the catalog from JVM" -jar build/libs/catalog-service-0.0.1-SNAPSHOT.jar
>```
>Qui l'argomento ` -Dnome.proprieta=valore ` è una **system property** di Java.
>
>Anche questa viene letta da Spring Boot all'avvio e inserita nell'Environment.
>
>Ha priorità minore rispetto agli argomenti CLI, ma superiore rispetto ai file YAML/Properties.
>
>Quindi: se passi sia un ` -D JVM property ` sia un ` -- CLI argument `, vince il ` CLI argument `.
>
### **1.3. Se usi entrambi insieme (CLI + JVM)**

>**Esempio:**
>
>```xml
>java -Dpolar.greeting="Welcome to the catalog from JVM" -jar build/libs/catalog-service-0.0.1-SNAPSHOT.jar --polar.greeting="Welcome to the catalog from CLI"
>```
>Spring Boot sceglie il valore del CLI argument, perché ha la precedenza.
>
>**Risultato:**
>
>```xml
>>Welcome to the catalog from CLI
>```

### **1.4. Configurare tramite variabili di ambiente (Environment Variables)**
>
>Un metodo ancora migliore (soprattutto in produzione) è usare variabili d'ambiente, per esempio:
>
>```xml
>POLAR_GREETING="Welcome to the catalog from ENV" \
>java -jar build/libs/catalog-service-0.0.1-SNAPSHOT.jar
>```
>- **Come funziona:**
>
>1. Prima di lanciare l'app, definisci una variabile d'ambiente nel sistema operativo.
>
>2. Spring Boot la legge automaticamente all'avvio e la mappa sulla proprietà Spring polar.greeting (grazie alla "relaxed binding").
>
>3. **Relaxed binding = cambia i nomi:** da polar.greeting ➔ POLAR_GREETING
>
>- **Vantaggi delle env variables:**
>
>1. Sono portabili tra sistemi operativi (Linux, Windows, Mac).
>
>2. Non devi cambiare il comando ` java -jar ... ` ogni volta.
>
>3. Sono il metodo raccomandato dal 15-Factor App (una metodologia per creare app cloud-native).
>
>4. Funzionano bene su server, container Docker, Kubernetes.

### **📚 Riassunto delle priorità (da più alta a più bassa):**
>1. Command-line arguments ` --polar.greeting=...` 
>
>2. JVM system properties ` -Dpolar.greeting=... ` 
>
>3. Environment Variables ` POLAR_GREETING=... ` 
>
>4. `application.properties `  o ` application.yml ` 

## **2. Git come backend della configurazione**
### **🏛️ Perché Git?**
[Spring Cloud Config Server](#3-introduzione-di-spring-cloud-config-server) può usare diversi backend per gestire la configurazione.

Git è uno dei più usati perché:

- È versionato (puoi tracciare ogni modifica).

- È distribuito (puoi avere copie locali e remote).

- È affidabile e scalabile.

### **🛠️ Creazione del repository di configurazione**
> 1. Creazione del repository Git : [configuration-repo](https://github.com/V-Merola/configuration-repo)
> 2. I file possono essere `.yml` o `.properties `
> 3. Per il progetto e per comprendere come il Config Server "decide" quale file di configurazione utilizzare, ho creato due file:
> -  `catalog-service.yml ` (default)
>```xml 
>polar:
>  greeting: "Welcome to the catalog from the config server"
>```
> -  `catalog-service-prod.yml `  (per il profilo prod)
>```xml
>polar:
>  greeting: "Welcome to the production catalog from the config server"
>```
### **🧩 Come Spring Cloud Config Server trova la configurazione?**
>
- **Si basa su 3 parametri:**

Parametro | Significato
-- | --
{application} | Il nome dell'app (valore di spring.application.name)
{profile} | Profilo attivo (es: dev, prod, test)
{label} | Branch, tag o commit ID su Git (default: main)

**Formula:**
>**/{application}-{profile}.yml**
>
>**/{application}.yml**
>
>**/application-{profile}.yml**
>
>**/application.yml**
>
>oppure dentro una cartella /application/application.yml.

**Priorità:**

>**Spring cerca il file più specifico prima (application + profilo), poi va in fallback su file più generici.**

### **🏷️ Uso dei label (branch/tag)**
Puoi avere branch diversi per ambienti diversi.

>main ➔ produzione
>
>dev ➔ sviluppo
>
>feature-x ➔ test di nuove funzionalità

Spring Cloud Config Server permette di chiedere configurazioni di un label specifico.

Esempio URL di richiesta:

>```xml 
>/{application}/{profile}/{label}
>```
>Es.: /catalog-service/prod/dev ➔ recupera configurazione per Catalog Service, profilo
prod, branch dev.

### **Conclusioni:**
- Il Config Server è centralizzato.

- Tutte le app recuperano la configurazione da lì.

- Possibile replicarlo per alta disponibilità.

---
## **3. Introduzione di Spring Cloud Config Server**





