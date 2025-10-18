## Chi sono?

**Lorenzo Andreasi**

- Studente di Ingegneria Informatica
- Amante dell'open source 
- Sensibile alle tematiche riguardanti la privacy online
- Membro del POuL

<small>Tutte le opinioni espresse durante questo talk sono le mie che possono differire da quelle del POuL o di altre associazioni legate al Linux Day</small> 

----

## Obiettivi del talk

- Analizzare lo **stato attuale** della normativa europea in tema di privacy come **GDPR** ed **AI Act**
- **Europe Going Dark** & **HLG**
- **Chat Control** ed esempi in altri paesi
- Impatto sull'**open source**

----

## Definizioni

- **Backdoor**: è un metodo, spesso segreto, per passare oltre (aggirare, bypassare) la normale autenticazione in un prodotto, un sistema informatico, un crittosistema o un algoritmo
- **crittografia end-to-end** (E2EE): è un modo per assicurarsi che i contenuti di un messaggio siano visibili solo a mittente e destinatario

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

Nel maggio **2016** viene pubblicata sulla gazzetta ufficiale dell'UE il **GDPR** (*General Data Protection Regulation*)

L'obbiettivo è quello di **proteggere** i dati dei cittadini UE dalle aziende **a prescindere** dal luogo in cui i dati sono trattati e dalla sede legale

Si è cercato di introdurre il concetto di **“privacy by design and by default”**

<aside class="notes">
    "privacy by design and by default" concetto importantissimo per dopo
</aside>

----

<x-section-title>GDPR</x-section-title> 

In sintesi il regolamento ci protegge dai **colossi del web**

Anche le **autorità pubbliche** si devono attenere al regolamento, con deroghe per le finalità di **polizia**, **giustizia** e **sicurezza nazionale**

Le deroghe sono definite dal GDPR stesso o altre disposizioni di legge

<aside class="notes">
    dire che è ragionevole
</aside>

----

<x-section-title>GDPR</x-section-title> 

Il GDPR diventa un **esempio di legislazione** che viene ripreso da molti altri stati, un esempio è la legislazione in **California** e **Gran Bretagna**

----

<x-section-title>AI Act</x-section-title> 

# AI Act
### La legislatura che si evolve con l'informatica

----

<x-section-title>AI Act</x-section-title> 

Proposta nel **2021** e approvata nel **2024** punta a regolare i possibili **rischi** che comporta l'**intelligenza artificiale** per i cittadini UE

----

<x-section-title>AI Act</x-section-title> 

Alcune delle pratiche vietate da questa legge includono:
- sfruttamento della **vulnerabilità** legate a età, disabilità o condizione socio-economica
- riconoscimento delle **emozioni** in ambiente lavorativo e istituzioni educative
- **categorizzazione biometrica** per dedurre caratteristiche sensibili come orientamento sessuale, convinzioni religiose o opinioni politiche
- **riconoscimento facciale** mediante **scraping**
- **riconoscimento facciale in tempo reale** in spazi pubblici

Le autorità statali devono sottostare a questi obblighi

<aside class="notes">
    approfondimento su ultimo punto
</aside>

----

<x-section-title>AI Act</x-section-title> 

Il riconoscimento facciale in tempo reale è formalmente vietato **ma** può essere utilizzato con previa **autorizzazione** da parte di un’autorità giudiziaria o amministrativa, ma solo **in casi specifici** definiti dallo stesso AI Act

Inoltre, AI Act **non** si applica a sistemi IA "usati esclusivamente per scopi militari o di difesa"

Il cambio di rotta dal GDPR inizia a farsi vedere <!-- .element: class="fragment" -->

---

<x-section-title>Europe going dark</x-section-title> 

# Europe going dark
### No, non parliamo del meme

----

<x-section-title>Europe going dark</x-section-title> 

Il termine si riferisce ad un **acceso dibattito** in Europa: 

Le **agenzia di sicurezza** sono **preoccupate** dal fatto che tecnologie come la crittografia end-to-end **non permettono** un accesso immediato ai contenuti delle conversazioni


----

<x-section-title>HLG</x-section-title> 

## La soluzione?

La Commissione Europea ha istituito un **High-Level Group** (HLG) composto principalmente da rappresentanti delle forze dell'ordine per esplorare vie **legali e tecniche** per permettere alle autorità di **aggirare la crittografia**

<aside class="notes">
    WTF??!
</aside>

----

<x-section-title>HLG</x-section-title> 

Nella pratica, alcune delle **raccomandazioni** dell'HLG che si possono leggere nel documento pubblicato il 15 novembre 2024 includono:

- L'**alleggerimento** delle leggi sulla **conservazione dei dati**
- **"Lawful Access by Design"** ovvero, l'**obbligo** di strutturare l'applicazione in modo da consentire sempre l'**accesso** alle forze dell'ordine

<aside class="notes">
    spiegare conservazione dei dati #todo

    In pratica, una backdoor di stato

    come siamo arrivati qua dal privacy by design?!
    Non più store now, decrypt later... ma direttamente decrypt and store?!
</aside>

----

<x-section-title>HLG</x-section-title> 

Ma non è finita qua, HLG è stato **criticato** su altri due importantissimi punti:

- La **completa mancanza di trasparenza** nel processo di definizione delle raccomandazioni
- Durante le riunioni hanno partecipato **prevalentemente** organi di polizia, e sono state escluse **associazioni** a difesa dei diritti dei cittadini
- La **mancanza di esperti** durante le consultazioni

> Si è passato da HLEG (High-Level Expert Group) ad HLG (High-Level Group)

<aside class="notes">
    non ironicamente

    quest'ultima cosa da prendere con le pinze, EDRi affidabile ma non ho trovato troppe prove
</aside>

----

Ci sono stati **casi simili**?

Nel **2006** l'NSA ha presentato un algoritmo chiamato **Dual Elliptic Curve** che era fondamentalmente fallato. Nel 2013 dai Leak di **Snowden** si è iniziato a parlare di una **backdoor** inserita all'interno dell'algoritmo.

[Fonte](https://en.wikipedia.org/wiki/Dual_EC_DRBG)

---

<x-section-title>Chat Control</x-section-title> 

# Chat Control
### Qualcuno pensi ai bambini

----

<x-section-title>Chat Control</x-section-title> 

La **Child Sexual Abuse Regulation** (CSAR) o **Chat Control** è un proposta di regolamento Europeo che mira a prevenire la diffusione di materiale pedopornografico tramite una serie di misure di scansione dei **messaggi privati** sulle varie piattaforme digitali

**Inclusa** l'implementazione di un sistema di **rivelazione automatico** del materiale pedopornografico (**CSAM**) da parte delle piattaforme digitali che operano in Unione Europea

<aside class="notes">
    sottolineare il paradosso tra child sexual abuse regulation e l'obbiettivo pratico

    e che questa è l'idea di partenza
</aside>

----

<x-section-title>Chat Control</x-section-title> 

Quali sono le principali **critiche** mosse?

- Chat Control è un rischio per la **privacy**
- Chat Control **non** risolve il problema
- Chat Control diventerebbe un **pericoloso** precedente

----

<x-section-title>Chat Control</x-section-title> 

É un rischio per la **privacy** perché: 
- Il "**Client Side Scanning**" (CSS) andrebbe a minare la base fondamentale della **E2EE**
- Se effettivamente questa tecnologia venisse implementata, c'è un altissimo rischio di **abuso**
- Il rischio di **falsi positivi** è troppo alto, si parlerebbe di migliaia di falsi positivi al giorno

<aside class="notes">
    spiega che intendi per abuso

    secondo gli accademici (807) della CSA Academia Open Letter, la tecnologia necessaria per CSAR arriverà tra 10-20 anni
    il perchè viene spiegato molto in dettaglio nella suddetta lettera

    lettera firmata anche da: Agosta, Barenghi, Pelosi, Periello, Zanero
</aside>

----

<x-section-title>Chat Control</x-section-title> 

Perché mi devo preoccupare dei falsi positivi? 

## Io non ho nulla da nascondere <!-- .element: class="fragment" -->

----

<x-section-title>Chat Control</x-section-title> 

Un rilevamento **positivo** comporta:

1) La verifica **manuale** del contenuto da parte di un ente esterno
2) In caso di conferma, la **segnalazione** alle forze dell'ordine
3) **Segnalazione** da parte delle forze dell'ordine al **PM** che provvede all'iscrizione della notizia di reato
4) Avvio delle **indagini preliminari**

----

<x-section-title>Chat Control</x-section-title> 

Cosa potrebbe andare storto nel **condividere** materiale con un **ente terzo**?

- Il materiale smette di essere **confidenziale**
- **Una persona** entra in possesso e **visiona** il materiale 

<span class="fragment">Nota bene: i falsi positivi sono ancora più probabile con materiale a **sfondo sessuale**</span>

----

<x-section-title>Chat Control</x-section-title> 

Possiamo fidarci del fatto che il materiale **non venga divulgato**?

[Tesla](https://www.reuters.com/technology/tesla-workers-shared-sensitive-images-recorded-by-customer-cars-2023-04-06/) <!-- .element: class="fragment" -->

<aside class="notes">
    successa in california (simil GDPR)
    le tesla registrano sempre => dipendenti accedevano senza problemi =>tra il 2019 e il 2022 si mandano i funny moments su whatsapp
</aside>

----

<x-section-title>Chat Control</x-section-title> 


Che cosa succede nel momento in cui un ente terzo **conferma** un **falso positivo**?


[Google](https://www.forbesindia.com/article/news/a-dad-took-photos-of-his-naked-toddler-for-the-doctor-google-flagged-him-as-a-criminal/79159/1) <!-- .element: class="fragment" -->

<aside class="notes">
    ente terzo non ha il contesto

    nel 2021 un papà di San Francisco ha mandato al pediatra una foto dei genitali del figlio neonato per motivi medici=>google foto che scansiona tutto ha flaggato la foto=>indagato per pedofilia con danno di immagine e non è mai riuscito a riottenere l'account indietro
</aside>

----

<x-section-title>Chat Control</x-section-title> 

**Non** risolve il problema perché:

- Esistono mezzi molto accessibili per bypassare questo filtro, ad esempio **TOR**
- Allo stato attuale la tecnologia di detection può essere **facilmente aggirata**
- Le **risorse** delle forze dell'ordine sarebbero dirottate nell'inseguimento dei **falsi positivi**
- La tecnologia che **non** da falsi negativi **non esiste**

----

<x-section-title>Chat Control</x-section-title> 

Ma la cosa più importante è che:

## questa legge non protegge i bambini dagli abusi

----

<x-section-title>Chat Control</x-section-title> 

Nella revisione del 24 luglio 2025 nel comma 16 e 16a si parla della **possibilità** di includere un sistema di **verifica dell'età**

Anche su questo punto sono state mosse importanti **critiche**

----

<x-section-title>Chat Control</x-section-title> 

Per esempio:
- Rischi ancora maggiori per la **privacy**
- Potrebbe limitare **fortemente** la libertà di informazione

----

<x-section-title>Chat Control</x-section-title> 

**Purtroppo**, abbiamo degli **esempi** concreti:
- Nel Regno Unito sono stati "**censurati**" video riguardanti la guerra Russo-Ucraina ed il genocidio in Palestina <small>[](https://www.bbc.com/news/articles/cj3l0e4vr0ko)</small>
- In Australia i cittadini dovranno verificare l'eta **prima** di usare un **motore di ricerca** <small>[](https://www.abc.net.au/news/2025-07-11/age-verification-search-engines/105516256)</small>
- Nel Regno Unito si sta già parlando ad una **stretta legislativa** sulle VPN <small>[](https://www.bbc.com/news/articles/cn438z3ejxyo)</small>

----

<x-section-title>Chat Control</x-section-title> 

## Cosa possiamo fare?

- **Informarci**
- Informare gli **altri**
- Avvalerci dei nostri **diritti** da cittadini UE

[fightchatcontrol.eu](https://fightchatcontrol.eu/) per tutte le info

<aside class="notes">
    parla della possibilità di mandare email ai MEP
</aside>

----

<x-section-title>Chat Control</x-section-title> 

Alcuni paesi sono **fortemente contrari**, altri sono ancora **indecisi** e questo sta portando a continui rinvii e modifiche della proposta

L'ultimo è avvenuto il 14 ottobre per il cambio di schieramento della **Germania** che si è nuovamente opposta

---

<x-section-title>Ruolo del FOSS</x-section-title> 

# FOSS
### Ed il suo ruolo in tutto questo

----

<x-section-title>Ruolo del FOSS</x-section-title> 

La **reazione** mondo FOSS è stata **unita e decisa**:

- Bisogna fare qualcosa, ed in fretta
- Ad esempio, Signal minaccia di **non operare** più in UE in caso di Chat Control

<aside class="notes">
    d'altronde, Free come free speech 
</aside>

----

<x-section-title>Ruolo del FOSS</x-section-title> 

App di messaggistica FOSS e Self-hosted **bypasserebbero** la legge:

- Cosa potrebbe fare poi l'UE? **Obbligarci** ad usare app di messaggistica approvate?
- **Esattamente** cosa ricade in questa legge? Il mio client mail che supporta **PGP** dovrebbe essere incluso?

----

<x-section-title>Ruolo del FOSS</x-section-title> 

Oggi più che mai è importante **mobilitarsi** per proteggere il FOSS

----

Fonti e altre letture:

- [Sito UE HLG going dark](https://home-affairs.ec.europa.eu/networks/high-level-group-hlg-access-data-effective-law-enforcement_en)
- [EDRi](https://edri.org/)
- [CSA Open letter](https://csa-scientist-open-letter.org/Sep2025)
- [fightchatcontrol.eu](https://fightchatcontrol.eu/)

