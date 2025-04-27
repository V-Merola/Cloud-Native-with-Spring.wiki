### **🗺️ Indice:**

[💻 1.Parametri passati via CLI, variabili d’ambiente e JVM args](#1-parametri-passati-via-cli-variabili-dambiente-e-jvm-args)

[☁️ 2.Introduzione di Spring Cloud Config Server](#2-introduzione-di-spring-cloud-config-server)

[🐙 3.Git come backend della configurazione](#3-git-come-backend-della-configurazione)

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

## **2. Introduzione di Spring Cloud Config Server**