## Chi sono?

**Lorenzo Andreasi**

- Studente di ingegneria informatica
- Amante dell'open source 
- Sensibile alle tematiche riguardanti la privacy online
- Membro del POuL

<small>Tutte le opinioni espresse durante questo talk sono le mie che possono differire da quelle del POuL o di altre associazioni legate al Linux Day</small> 

----

## Obbiettivi del talk

- Analizzare lo **stato attuale** della normativa europea in tema di privacy come **GDPR** ed **AI Act**
- **Europe Going Dark** & **HLG**
- **Chat Control** ed esempi in altri paesi
- Impatto sull'**open source**

----

## Definizioni

- **Metadato**: è un dato che descrive una qualche proprietà di un altro dato
- **Backdoor**: è un metodo, spesso segreto, per passare oltre (aggirare, bypassare) la normale autenticazione in un prodotto, un sistema informatico, un crittosistema o un algoritmo
- **criptografia end-to-end**: è un modo per assicurasi che i contenuti di un messaggio siano visibili solo a mittente e destinatario

---

# Stato attuale

----

### Facciamo un viaggio nel tempo

Siamo nel **1998**:
- Internet è esploso in popolarità, più di **150 milioni** di utenti
- Nasce **Google**
- **HTTPS** era stato inventato da 4 anni e **non era ancora diffuso**
- L'UE pubblica la direttiva **95/46/CE**, un primo e timido tentativo per la protezioni dei nostri dati personali
- Internet viene percepito come uno **spazio libero ma potenzialmente pericoloso**

----

<x-section-title>ECHELON</x-section-title> 

### Progetto ECHELON

Nel 1998 **Duncan Campbell** pubblica un articolo intitolato ***Somebody's Listening*** dove descrive un programma mirato all'intercettazione ed al raccoglimento di dati appartenenti alla **popolazione civile** anche tramite internet

Il programma sarebbe stato attuato da: **Australia**, **Canada**, **Nuova Zelanda**, **Regno Unito** e **Stati Uniti**

----

<x-section-title>ECHELON</x-section-title> 

L'UE pubblica un report nel 2001 dove si legge che ECHELON **è capace** di intercettare:

- Telefonate
- Fax
- **Email**
- **Traffico internet**

Snowden nel 2015 conferma l'esistenza del programma e del **raccoglimento** e della **conservazione** di dati riguardanti anche cittadini **europei**

----

<x-section-title>PRISM</x-section-title> 

## PRISM
### Perchè il lupo perde il pelo ma non il vizio

----

<x-section-title>PRISM</x-section-title> 

Nel **2013** Snowden pubblica dei documenti che parlano di **PRISM**, viene descritto come un programma di sorveglianza globale sul **traffico internet**.

Il grande successo del programma è anche dovuto ad aziende come **Google**, **Facebook** e **Microsoft** e degli ISP americani

Anche in questo caso la privacy dei **cittadini europei** è stata messa a rischio

----

<x-section-title>GDPR</x-section-title> 

# GDPR

----

<x-section-title>GDPR</x-section-title> 

Nel maggio **2016** viene pubblicata sulla gazzetta ufficiale dell'UE la **GDPR** (*General Data Protection Regulation*)

L'obbiettivo è quello di **proteggere** i dati dei cittadini UE dalle aziende **a prescindere** dal luogo in cui i dati sono trattati e dalla sede legale

Si è cercato di introdurre il concetto di **“privacy by design and by default”**

<aside class="notes">
    "privacy by design and by default" concetto importantissimo per dopo
</aside>

----

<x-section-title>GDPR</x-section-title> 

In sintesi il regolamento ci protegge dai **colossi del web**

Anche le **autorità pubbliche** si devono attenere al regolamento, con deroghe per le finalità di **polizia**, **giustizia** e **sicurezza nazionale**

Le deroghe sono definite dalla GDPR stessa o altre disposizioni di legge, **è ragionevole** 

----

<x-section-title>GDPR</x-section-title> 

Il GDPR diventa un **esempio di legislazione** che viene ripreso da molti altri stati, un esempio è la legislazione in **California** e **Gran Bretagna**

----

<x-section-title>AI Act</x-section-title> 

# AI Act
### La legislatura che si evolve con l'informatica

----

<x-section-title>AI Act</x-section-title> 

Proposta nel **2021** e approvata nel **2024** punta a regolare i possibili **rischi** che comporta l'**intelligenza artificiale** per i i cittadini UE

----

<x-section-title>AI Act</x-section-title> 

Alcune delle pratiche vietate da questa legge includono:
- sfruttamento della **vulnerabilità** legate a età, disabilità o condizione socio-economica
- riconoscimento delle **emozioni** in ambiente lavorativo e istituzioni educative
- **categorizzazione biometrica** per dedurre caratteristiche sensibili come orientamento sessuale, convinzioni religiose o opinioni politiche
- **riconoscimento facciale** mediante **scraping**
- **riconoscimento facciale in tempo reale** in spazi pubblici*

Le autorità statali devono sottostare a questi obblighi

----

<x-section-title>AI Act</x-section-title> 

Il riconoscimento facciale in tempo reale è formalmente vietato **ma** può essere utilizzato con previa **autorizzazione** da parte di un’autorità giudiziaria

Inoltre, AI Act **non** si applica a sistemi IA "usati esclusivamente per scopi militari o di difesa" e può essere sovrascritto da legislazione locale per motivi di **sicurezza nazionale** o **attività di intelligence**

Il cambio di rotta dal GDPR inizia a farsi vedere <!-- .element: class="fragment" -->

---

<x-section-title>Europe going dark</x-section-title> 

# Europe going dark
### No, non parliamo del meme

----

<x-section-title>Europe going dark</x-section-title> 

Il termine si riferisce ad **accesso dibattito** in Europa: 

le **agenzia di sicurezza** sono **preoccupate** sulla diffusione di tecnologie come la criptografia **end-to-end** che permettono solo al mittente ed al destinatario di leggere un messaggio.

----

<x-section-title>HLG</x-section-title> 

## La soluzione?

La Commissione Europea ha istituito un **High-Level Group** (HLG) composto principalmente da rappresentanti delle forze dell'ordine per esplorare vie **legali e tecniche** per permettere alle autorità di **aggirare la criptografia**

<aside class="notes">
    WTF??!
</aside>

----

<x-section-title>HLG</x-section-title> 

Nella pratica, alcune delle **raccomandazione** dell'HLG che si possono leggere nel documento pubblicato il 15 novembre 2024 includono:

- L'**alleggerimento** delle leggi sulla **conservazione dei dati**
- **"Lawful Access by Design"** ovvero l'integrazione di un modo per permettere alle forze dell'ordine di aggirare la criptografia

In pratica, una **backdoor** di stato

<aside class="notes">
    come siamo arrivati qua dal privacy by design?!
    Non più store now, decrypt later... ma direttamente decrypt and store?!
</aside>

----

<x-section-title>HLG</x-section-title> 

Ma non è finita qua, HLG è stato **criticato** su altri due importantissimi punti:

- La **completa mancanza di trasparenza** nel processo
- Secondo **l'European Digital Rights association** (EDRi) sono stati invitate nelle riunioni private esponenti dell'industria della sorveglianza

<aside class="notes">
    quest'ultima cosa da prendere con le pinze, EDRi affidabile ma non ho trovato troppe prove
</aside>

----

Ci sono stati **casi simili** di tentativi di inserire una backdoor di stato? Ovviamente **si**

Senza andare troppo nel dettaglio:
- **NSA**
- **Dual elliptic curve**
- **Snowden** 

---

<x-section-title>Chat Control</x-section-title> 

# Chat control
### Qualcuno pensi ai bambini

----

<x-section-title>Chat Control</x-section-title> 

La **Child Sexual Abuse Regulation** (CSAR) o **Chat Control** è un proposta di legge Europea che mira a prevenire l'abuso minorile tramite una serie di misure, **inclusa** l'implementazione di un sistema di **rivelazione automatico** del materiale pedopornografico (**CSAM**) da parte delle piattaforme digitali che operano in Unione Europea