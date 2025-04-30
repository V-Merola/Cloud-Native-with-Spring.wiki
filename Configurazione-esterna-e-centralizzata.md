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

Spring Cloud Config Server è un progetto che permette di creare un server di configurazione per gestire in modo centralizzato le configurazioni di diverse applicazioni. In un sistema a microservizi, ciascun microservizio può avere una propria configurazione, ma la gestione di queste configurazioni può diventare complessa e dispendiosa. Utilizzando un Config Server, tutte le configurazioni vengono centralizzate in un singolo punto, riducendo la complessità.

Nel caso di Polar Bookshop, il Config Service fornirà configurazioni centralizzate all'applicazione Catalog Service, che gestisce il catalogo dei libri.

Repository del Config Server : https://github.com/V-Merola/config-service

### **3.1 Architettura e Flusso Dati**
1. **Config Service** (un'applicazione Spring Boot con Spring Cloud Config Server) fornisce configurazioni centralizzate.
2. Il **Config Service** interagisce con un repository Git (**Config Repo**), dove sono memorizzati i file di configurazione (ad esempio, application.yml).
3. Il **Catalog Service**, che è il microservizio per la gestione dei libri nel catalogo, richiede le configurazioni dal **Config Service** via HTTP/REST.

### **3.2 Creazione del Config Service**
Nel caso specifico, viene utilizzato Gradle come strumento di build, e nel file build.gradle sono configurate le dipendenze per:

1. Spring Cloud Config Server: Questa dipendenza fornisce le librerie per abilitare il server di configurazione.

2. Spring Boot Test: Utilizzato per testare l'applicazione, includendo JUnit, AssertJ, e Mockito.

### **3.3 Abilitare il Config Server**
Per abilitare il Config Server in Spring Boot, basta aggiungere l'annotazione `@EnableConfigServer` alla classe di configurazione principale (`ConfigServiceApplication`). 

Questo permette al progetto di funzionare come un server di configurazione.

>```java
>@SpringBootApplication
>@EnableConfigServer
>public class ConfigServiceApplication {
>     public static void main(String[] args) {
>         SpringApplication.run(ConfigServiceApplication.class, args);
>     }
>}
>```

### **3.4 Configurare il Config Server**

Questo viene fatto nel file `application.yml` situato nella cartella `src/main/resources`.
>```yaml
>server:
>  port: 8888
>  tomcat:
>    connection-timeout: 2s
>    keep-alive-timeout: 15s
>    threads:
>      max: 50
>      min-spare: 5
>
>spring:
>  application:
>    name: config-service
>  cloud:
>    config:
>      server:
>        git:
>          uri: <your-config-repo-github-url>
>          default-label: main
>
>```

>`server.port`: Imposta la porta sulla quale il server di configurazione ascolterà le richieste (in questo caso, 8888).
>
>`spring.cloud.config.server.git.uri`: Specifica l'URL del repository Git che contiene i file di configurazione.
>
>Questo è il Config Repo. Nell'esempio si fa riferimento a un repository pubblico su GitHub, ma per i repository privati è necessario configurare l'autenticazione.
>
>`spring.cloud.config.server.git.default-label`: Definisce quale ramo del repository Git utilizzare per le configurazioni. Di default, viene utilizzato il ramo main.

### **3.5 Configurazioni per migliorare la resilienza**

- Timeout della connessione: Si può configurare il timeout per evitare che il Config Service rimanga in attesa troppo a lungo per stabilire una connessione con il repository remoto. L’opzione `spring.cloud.config.server.git.timeout` consente di impostare il timeout per la connessione.

- Clonazione del repository all'avvio: Per evitare che il Config Service tenti di clonare il repository remoto durante la prima richiesta, che potrebbe ritardare la risposta, si consiglia di impostare la proprietà `spring.cloud.config.server.git.clone-on-start` a true. Questo fa sì che il repository venga clonato all'avvio del servizio, e in caso di problemi, l'errore viene rilevato immediatamente, migliorando la velocità di fallimento.

- Uso di una copia locale del repository: Una volta clonato, il Config Service utilizza una copia locale del repository per rispondere alle richieste. Se la connessione con il repository remoto fallisce, il Config Service può continuare a servire le configurazioni dalle copie locali.

- Forzare il pull del repository: È importante garantire che la copia locale del repository sia sempre allineata con quella remota. L'opzione `spring.cloud.config.server.git.force-pull` forza il `Config Service` a fare un pull dal repository remoto e rimuovere eventuali modifiche locali, assicurando che non ci siano conflitti tra la versione remota e quella locale.

- Configurare il percorso di clonazione: Il repository viene clonato in una cartella con un nome casuale. Se necessario, si può configurare il percorso di clonazione usando `spring.cloud.config.server.git.basedir`.

**Codice di esempio**

 Esempio di come configurare il Config Service per migliorare la resilienza:

```yaml
spring:
  application:
    name: config-service
  cloud:
    config:
      server:
        git:
          uri: <your-config-repo-github-url>
          default-label: main
          timeout: 5
          clone-on-start: true
          force-pull: true
```
- `timeout`: 5: Imposta un timeout di 5 secondi per la connessione al repository remoto.

- `clone-on-start`: true: Clona il repository all'avvio per evitare ritardi nelle richieste.

- `force-pull`: true: Forza un pull dal repository remoto per aggiornare la copia locale

### **3.6 Verifica del funzionamento del Config Service**
Una volta configurato, il Config Service espone una serie di endpoint REST per servire le configurazioni. L’autore mostra come testare il Config Service tramite una richiesta HTTP, ad esempio:

- **Per ottenere la configurazione predefinita (senza un profilo attivo):**

```bash
http :8888/catalog-service/default
```

- **Per ottenere la configurazione con il profilo prod attivo:**

```bash
http :8888/catalog-service/prod
```

**In base al profilo specificato (es. prod), il Config Service restituirà la configurazione appropriata (ad esempio, catalog-service.yml e catalog-service-prod.yml).**

### - Flessibilità dell'API REST del Config Service
Il Config Service espone una serie di endpoint REST standard che possono essere utilizzati anche da applicazioni scritte con tecnologie diverse da Spring. Alcuni esempi di endpoint sono:

- `/catalog-service/default`

- `/catalog-service/prod`

- `/prod/catalog-service.yml`

Questi endpoint possono essere consumati sia da applicazioni Spring Boot (utilizzando il Config Client) che da altre applicazioni, permettendo di centralizzare la configurazione e rendere la gestione più semplice.


Endpoint | Descrizione | Esempio
-- | -- | --
/{application}/{profile}[/{label}] | Recupera la configurazione di un'applicazione per un determinato profilo e, opzionalmente, una label. | http://localhost:8888/catalog-service/dev (senza label) http://localhost:8888/catalog-service/dev/main (con label)
/{application}-{profile}.yml | Recupera la configurazione dell'applicazione e del profilo specificato in formato YAML. | http://localhost:8888/catalog-service-dev.yml
/{label}/{application}-{profile}.yml | Recupera la configurazione dell'applicazione per un profilo specifico, utilizzando una label (versione). | http://localhost:8888/main/catalog-service-dev.yml
/{application}-{profile}.properties | Recupera la configurazione dell'applicazione e del profilo specificato in formato .properties. | http://localhost:8888/catalog-service-dev.properties
/{label}/{application}-{profile}.properties | Recupera la configurazione dell'applicazione per un profilo specifico e una versione specificata tramite label, in formato .properties. | http://localhost:8888/main/catalog-service-dev.properties

---

## 4. Setup di client resilienti e runtime refresh della config
Usare `Spring Cloud Config Client` per collegare un'applicazione Spring Boot (nel caso specifico, `Catalog Service`) a un config server centralizzato.

Questo server (`Config Service`) contiene i file di configurazione delle varie applicazioni (ad esempio: `catalog-service.yml`, `catalog-service-prod.yml`, ecc.), e li espone via `API REST`. In questo modo, le configurazioni non sono più salvate dentro ogni singola applicazione, ma gestite centralmente.
### 🔧 1. Come collegare un'applicazione Spring al Config Server

✅ Aggiunta della dipendenza nel pom:
Nel file `pom.xml` del progetto aggiungere questa dipendenza:
>```xml
> <dependency>
>	<groupId>org.springframework.cloud</groupId>
>	<artifactId>spring-cloud-starter-config</artifactId>
> </dependency>
>```
E il BOM di Spring Cloud:

>```xml
><dependencyManagement>
>    <dependencies>
>        <dependency>
>            <groupId>org.springframework.cloud</groupId>
>            <artifactId>spring-cloud-dependencies</artifactId>
>            <version>2024.0.1</version>
>            <type>pom</type>
>            <scope>import</scope>
>        </dependency>
>    </dependencies>
></dependencyManagement>
>```

✅ Configurazione del `application.properties` o `application.yml`

Nel file `application.properties` dell’app `Catalog Service` :

>```xml
>#Config Server
>spring.application.name=catalog-service
>spring.config.import=optional:configserver:
>spring.cloud.config.uri=http://localhost:8888
>```
oppure `application.yml`:

>```xml
>spring:
>  application:
>    name: catalog-service        # questo è importante: serve per trovare catalog->service.yml nel config-repo
>  config:
>    import: "optional:configserver:"  # importa da config server, ma in modo facoltativo
>  cloud:
>    config:
>     uri: http://localhost:8888       # URL del config server
>```
>📌 Nota importante:
>
>`spring.application.name` serve al `config server` per capire quale file caricare (`catalog-service.yml`, `catalog-service-prod.yml`, ecc.).
>
>`optional`: fa in modo che l'app non si blocchi se il config server non è disponibile (utile in sviluppo locale!).

### 🛡 2. Rendere l’integrazione resiliente (più robusta)
Anche se il config server è online, possono capitare problemi di rete o ritardi. Quindi:
⏱ Timeout
Nel file application.yml aggiungere:
>```xml
>spring:
>  cloud:
>    config:
>      request-connect-timeout: 5000      # 5 secondi per stabilire la connessione
>      request-read-timeout: 5000         # 5 secondi per leggere la configurazione
>```
🔁 Retry automatico
Se si vuole che, in caso di errore, l'app provi a riconnettersi al config server (es. 6 volte):

**1.Aggiungere la dipendenza:**

 ` org.springframework.retry:spring-retry `

**NOTA:** Con le nuove versioni di spring cloud non c'è bisogno di importare la dipendenza

**2.Configurare il retry:**
>```xml
>spring:
>  cloud:
>    config:
>      fail-fast: true                    # fallisce subito se non riesce a contattare il >server
>      retry:
>        max-attempts: 6                 # massimo 6 tentativi
>        initial-interval: 1000          # parte con 1 secondo di attesa
>        max-interval: 2000              # attesa massima tra tentativi: 2 secondi
>        multiplier: 1.1                 # aumenta del 10% ogni volta (backoff esponenziale)
>```
📌 Attenzione:

- `fail-fast`: true fa sì che l’app fallisca immediatamente se il config server è giù.

- In locale è meglio tenerlo false, così l’app funziona anche senza config server.

- In produzione è meglio true, così eviti che l’app parta con configurazioni sbagliate.

### 🔁 Refresh della configurazione a runtime con Spring Cloud Config
Quando si aggiorna la configurazione in un repository Git usato da Spring Cloud Config Server, non è necessario riavviare le applicazioni client per applicare i cambiamenti. Spring Cloud Config consente di aggiornare le configurazioni a runtime tramite diversi meccanismi.

✅ Meccanismo base: Endpoint HTTP /actuator/refresh
- Richiesta manuale di refresh:

Dopo aver committato e pushato i cambiamenti nel repository Git, si può inviare una richiesta `HTTP POST` all'endpoint `/actuator/refresh` del microservizio (es. catalog-service) per forzare il ricaricamento delle proprietà aggiornate.

- Dipendenza necessaria: libreria `Actuator` nel progetto:

>```xml
>implementation 'org.springframework.boot:spring-boot-starter-actuator'
>```
- **Esposizione dell’endpoint:** 

Nel file `application.yml` del servizio, abilitare l’esposizione dell’endpoint:

>```xml
>management:
>  endpoints:
>    web:
>      exposure:
>        include: refresh
>```

**Effetto dell’evento di refresh:** 
L’endpoint `/actuator/refresh` genera l’evento `RefreshScopeRefreshedEvent` . 

I bean annotati con `@RefreshScope ` o creati tramite `@ConfigurationProperties` ascoltano automaticamente questo evento e ricaricano i valori aggiornati.

👉 Se si usa @ConfigurationProperties (es. PolarProperties), non serve fare altro: è già compatibile con il refresh automatico.

### ⚙️ Alternative in produzione: Spring Cloud Bus
In ambienti di produzione, è poco pratico inviare manualmente richieste HTTP per ogni istanza. È meglio utilizzare Spring Cloud Bus insieme a un webhook del repository Git che:

Notifica automaticamente il Config Server in caso di cambiamenti.

Il Config Server, a sua volta, pubblica un messaggio su un broker (es. RabbitMQ).

Tutti i client ricevono l’evento e ricaricano la configurazione.

Questo approccio verrà approfondito più avanti.