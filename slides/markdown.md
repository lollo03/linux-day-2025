## Chi sono?

**Lorenzo Andreasi**

- Studente di Ingegneria Informatica
- Amante dell'open source 
- Sensibile alle tematiche riguardanti la privacy online
- Membro del POuL

<small>Tutte le opinioni espresse durante questo talk sono mie; possono differire da quelle del POuL o di altre associazioni coinvolte nel Linux Day</small> 

----

## Argomenti di oggi

<ul>
<li class="fragment"><strong>GDPR</strong> ed <strong>AI Act</strong></li>
<li class="fragment"><strong>Europe Going Dark</strong> & <strong>HLG</strong></li>
<li class="fragment"><strong>Chat Control</strong></li>
<li class="fragment">Impatto sul <strong>FOSS</strong></li>
</ul>

----

## Definizioni

- **Backdoor**: è un sistema che consente di bypassare un meccanismo di autenticazione, o di agire in deroga ad esso (e.g., leggere dati cifrati)

- **Crittografia end-to-end** (E2EE): è un modo per assicurarsi che i contenuti di un messaggio siano visibili solo a mittente e destinatario

---

## Come siamo arrivati ad oggi

----

### Facciamo un viaggio nel tempo

Siamo nel **1998**:
- Internet è esploso in popolarità, più di **150 milioni** di utenti
- Nasce **Google**
- **HTTPS** esisteva da solo 4 anni e **non era ancora molto diffuso**
- L'UE pubblica la direttiva **95/46/CE**<small>[](https://eur-lex.europa.eu/legal-content/IT/TXT/HTML/?uri=CELEX:31995L0046)</small>, un primo e timido tentativo per la protezioni dei nostri dati personali
<li class="fragment">Internet viene percepito come uno spazio <strong>libero ma potenzialmente pericoloso</strong></li>

<aside class="notes">
HTTPS praticamente solo per commercio online
</aside>


----

<x-section-title>ECHELON</x-section-title> 

### Progetto ECHELON

Nel 1998 il noto giornalista investigativo **Duncan Campbell**<small><a href="https://en.wikipedia.org/wiki/Duncan_Campbell_(journalist,_born_1952)"></a></small> pubblica un articolo nel *New Statesman*<small><a href="https://en.wikipedia.org/wiki/New_Statesman"></a></small> intitolato ***Somebody's Listening***<small><a href="https://web.archive.org/web/20130614020755/http://www.duncancampbell.org/menu/journalism/newstatesman/newstatesman-1988/They%27ve%20got%20it%20taped.pdf"></a></small> dove descrive un programma mirato all'intercettazione ed al raccoglimento di dati appartenenti alla **popolazione civile** anche tramite internet 

<span class="fragment">Il programma sarebbe stato attuato da **Australia**, **Canada**, **Nuova Zelanda**, **Regno Unito** e **Stati Uniti**, conosciuti come i ***Five Eyes***<small><a href="https://web.archive.org/web/20131226152235/http://www.europarl.europa.eu/sides/getDoc.do?pubRef=-%2F%2FEP%2F%2FNONSGML+REPORT+A5-2001-0264+0+DOC+PDF+V0%2F%2FEN&language=EN"></a></small></span>

----

<x-section-title>ECHELON</x-section-title> 

L'UE pubblica un report<small><a href="https://web.archive.org/web/20131226152235/http://www.europarl.europa.eu/sides/getDoc.do?pubRef=-%2F%2FEP%2F%2FNONSGML+REPORT+A5-2001-0264+0+DOC+PDF+V0%2F%2FEN&language=EN"></a></small> nel 2001 dove si legge che il progetto ECHELON **avrebbe reso possibile** intercettare:

- Telefonate
- Fax
- **Email**
- **Traffico internet**

<span class="fragment">Snowden nel 2015 conferma l'esistenza del programma<small><a href="https://web.archive.org/web/20150922172422/http://www.documentcloud.org/documents/2189960-nwp-nsa.html"></a></small> e del **raccoglimento** e della **conservazione** di dati riguardanti anche cittadini **europei** <small><a href="https://web.archive.org/web/20131226152235/http://www.europarl.europa.eu/sides/getDoc.do?pubRef=-%2F%2FEP%2F%2FNONSGML+REPORT+A5-2001-0264+0+DOC+PDF+V0%2F%2FEN&language=EN"></a></small></span>

----

## Patriot Act

Dopo gli attacchi del **2001** il presidente George W. Bush firma il **Patriot Act**<small><a href="https://www.ibtimes.co.uk/nsa-whistleblower-edward-snowden-479709"></a></small>


La legge tra i suoi punti cardine, dava più possibilità al governo di intercettare i cittadini, incluso il traffico **internet**

<span class="fragment">Una legge che facilitava la **sorveglianza** trova terreno fertile nel clima di **paura** post 2001</span>

----

<x-section-title>PRISM</x-section-title> 

## PRISM
#### Perchè il lupo perde il pelo ma non il vizio

----

<x-section-title>PRISM</x-section-title> 

Nel **2013** Snowden pubblica dei documenti che parlano di **PRISM** <small><a href="https://www.ibtimes.co.uk/nsa-whistleblower-edward-snowden-479709"></a></small>, che viene descritto come un programma di sorveglianza su scala globale sul **traffico internet**. <small><a href="https://www.theguardian.com/world/2013/jun/06/us-tech-giants-nsa-data"></a></small>

<span class="fragment">Il grande successo del programma è anche dovuto alla collaborazione di aziende come **Google**, **Facebook**, **Microsoft** e degli ISP americani <small><a href="https://www.theguardian.com/world/2013/jun/06/us-tech-giants-nsa-data"></a></small> che erano obbligati ad aiutare il governo dal **Patriot ACT**</span>


<span class="fragment">Anche in questo caso la privacy dei **cittadini europei** è stata messa a rischio <small><a href="https://archive.is/kXatk"></a></small></span>

----

Nel leak del 2013 si può trovare questa slide<small><a href="https://www.washingtonpost.com/world/national-security/nsa-infiltrates-links-to-yahoo-google-data-centers-worldwide-snowden-documents-say/2013/10/30/e51d661e-4166-11e3-8b74-d89d714ca4dd_story.html"></a></small> riferita al progetto **MUSCULAR** <small><a href="https://en.wikipedia.org/wiki/MUSCULAR"></a></small> 

<img src="img/NSA_Muscular_Google_Cloud.jpg" alt="slide google" width="80%"/>

<aside class="notes">
programma di NSA e UK, wiretap di traffico internet tra datacenter di google e yahoo
</aside>

----

<x-section-title>GDPR</x-section-title> 

# GDPR

----

<x-section-title>GDPR</x-section-title> 

Nel maggio **2016** viene pubblicata sulla gazzetta ufficiale dell'UE il **GDPR** (*General Data Protection Regulation*) <small><a href="https://eur-lex.europa.eu/eli/reg/2016/679/oj?locale=it"></a></small>

L'obbiettivo è quello di **proteggere** i dati dei cittadini UE restituendo la **proprietà** dei dati agli utenti. Le aziende devono garantire questo diritto **a prescindere** dal luogo in cui i dati sono trattati e dalla sede legale di queste

<span class="fragment">Si è cercato di introdurre il concetto di **“privacy by design and by default”**</span>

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

Il GDPR diventa un **esempio di legislazione** che viene ripreso da molti altri stati, come la **California**<small><a href="https://en.wikipedia.org/wiki/California_Consumer_Privacy_Act"></a></small> e la **Gran Bretagna**<small><a href="https://www.gov.uk/data-protection"></a></small>

----

<x-section-title>AI Act</x-section-title> 

# AI Act
### La legislatura che si evolve con l'informatica

----

<x-section-title>AI Act</x-section-title> 

Proposta nel **2021** e approvata nel **2024**, punta a regolare i possibili **rischi** che l'**intelligenza artificiale** comporta per i cittadini UE

----

<x-section-title>AI Act</x-section-title> 

Alcune delle pratiche vietate da questa legge includono:
<ul>
<li> Sfruttamento della <strong>vulnerabilità</strong> legate a età, disabilità o condizione socio-economica</li>
<li class="fragment"> Riconoscimento delle <strong>emozioni</strong> in ambiente lavorativo e istituzioni educative</li>
<li class="fragment"> <strong>Categorizzazione biometrica</strong> per dedurre caratteristiche sensibili come orientamento sessuale, convinzioni religiose o opinioni politiche</li>
<li class="fragment"> <strong>Riconoscimento facciale</strong> mediante <strong>scraping</strong></li>
<li class="fragment"> <strong>Riconoscimento facciale in tempo reale</strong> in spazi pubblici</li>
</ul>

<span class="fragment">Anche le autorità statali devono sottostare a questi obblighi</span>

<aside class="notes">
approfondimento su ultimo punto
</aside>

----

<x-section-title>AI Act</x-section-title> 

Il *riconoscimento facciale in tempo reale* è formalmente vietato **ma** può essere utilizzato previa **autorizzazione** da parte dell’autorità giudiziaria o amministrativa, ma solo **in casi specifici** definiti dallo stesso AI Act

Inoltre, AI Act **non** si applica a sistemi IA "usati esclusivamente per scopi militari o di difesa"

Un cambio di rotta dal GDPR inizia a farsi vedere <!-- .element: class="fragment" -->

---

<x-section-title>Europe going dark</x-section-title> 

# Europe going dark
### No, non parliamo del meme

----

<x-section-title>Europe going dark</x-section-title> 

Il termine si riferisce ad un **acceso dibattito** in Europa: 

Le **agenzie di sicurezza** sono **preoccupate** dal fatto che tecnologie come la crittografia end-to-end **non permettono** un accesso immediato ai contenuti delle conversazioni


----

<x-section-title>HLG</x-section-title> 

## La soluzione?

La Commissione Europea ha istituito un **High-Level Group** (HLG) composto principalmente da rappresentanti delle forze dell'ordine per esplorare vie **legali e tecniche** per permettere alle autorità di **aggirare la crittografia**

<aside class="notes">
WTF??!
</aside>

----

<x-section-title>HLG</x-section-title> 

Nella pratica, alcune delle **raccomandazioni** dell'HLG che si possono leggere nel documento pubblicato il 15 novembre 2024<small><a href="https://home-affairs.ec.europa.eu/document/download/4802e306-c364-4154-835b-e986a9a49281_en?filename=Concluding%20Report%20of%20the%20HLG%20on%20access%20to%20data%20for%20effective%20law%20enforcement_en.pdf"></a></small> includono:

- L'**alleggerimento** delle leggi sulla **conservazione dei dati**
<li class="fragment"><strong>"Lawful Access by Design"</strong> ovvero, l'<strong>obbligo</strong> di strutturare l'applicazione in modo da consentire sempre l'<strong>accesso</strong> alle forze dell'ordine</li>

<aside class="notes">
spiegare conservazione dei dati #todo
In pratica, una backdoor di stato
come siamo arrivati qua dal privacy by design?!
Non più store now, decrypt later... ma direttamente decrypt and store?!
</aside>

----

<x-section-title>HLG</x-section-title> 

Ma non è finita qui, HLG è stato **criticato** su altri due importantissimi punti:

- La **completa mancanza di trasparenza** nel processo di definizione delle raccomandazioni
- Durante le riunioni hanno partecipato **prevalentemente** organi di polizia, e sono state escluse **associazioni** a difesa dei diritti dei cittadini
- La **mancanza di esperti** durante le consultazioni

<blockquote class="fragment">Si è passato da HLEG (High-Level Expert Group) ad HLG (High-Level Group)</blockquote>

<aside class="notes">
non ironicamente
quest'ultima cosa da prendere con le pinze, EDRi affidabile ma non ho trovato troppe prove
</aside>

----

Che aspetto ha dall'esterno una **backdoor deployata**?

Nel **2006** l'NSA ha presentato un algoritmo chiamato **Dual Elliptic Curve** (Dual EC-DRBG) <small><a href="https://en.wikipedia.org/wiki/Dual_EC_DRBG"></a></small> . L'algoritmo consente a solo chi ha conoscenza di un segreto crittograficamente non indovinabile di romperlo: è un esempio di **No-One But Us** (NOBUS) backdoor 

**Snowden** nel 2013 ne conferma l'esistenza <small><a href="https://www.theguardian.com/world/2013/sep/05/nsa-gchq-encryption-codes-security"></a></small> <small><a href="https://archive.nytimes.com/bits.blogs.nytimes.com/2013/09/10/government-announces-steps-to-restore-confidence-on-encryption-standards/"></a></small>

----

In uno dei **documenti**<small><a href="https://www.eff.org/files/2014/04/09/20130905-guard-sigint_enabling.pdf"></a></small> trapelati si legge come lo scopo dell'NSA fosse quello di 

<span class="fragment">"**influenzare segretamente e/o sfruttare apertamente i design dei prodotti commerciali**"</span>

---

<x-section-title>Chat Control</x-section-title> 

# Chat Control
### Qualcuno pensi ai bambini

----

<x-section-title>Chat Control</x-section-title> 

La **Child Sexual Abuse Regulation** (CSAR) o **Chat Control** è un proposta di regolamento Europeo che mira a prevenire la diffusione di materiale pedopornografico tramite una serie di misure di scansione dei **messaggi privati** sulle varie piattaforme digitali

**Inclusa** l'implementazione di un sistema di **rilevazione automatico** del materiale pedopornografico (**CSAM**) da parte delle piattaforme digitali che operano in Unione Europea

<aside class="notes">
sottolineare il paradosso tra child sexual abuse regulation e l'obbiettivo pratico
e che questa è l'idea di partenza
</aside>

----

<x-section-title>Chat Control</x-section-title> 

Quali sono le principali **critiche**?

- Chat Control è un rischio per la **privacy**
- Chat Control **non** risolve il problema
- Chat Control diventerebbe un **pericoloso** precedente

----

<x-section-title>Chat Control</x-section-title> 

È un rischio per la **privacy** perché: 
<ul>
<li> Il "<strong>Client Side Scanning</strong>" (CSS) andrebbe a minare la base fondamentale della <strong>E2EE</strong></li>
<li class="fragment"> Se effettivamente questa tecnologia venisse implementata, c'è un altissimo rischio di <strong>abuso</strong> da parte dell'autorità giudiziaria</li>
<li class="fragment"> Il rischio di <strong>falsi positivi</strong> è troppo alto, si parlerebbe di migliaia di falsi positivi al giorno</li>
</ul>

<span class="fragment">Questi rischi sono evidenziati da una lettera aperta<small><a href="https://csa-scientist-open-letter.org/Sep2025"></a></small> firmata da 807 professori ed esperti dell'ambito</span>

<aside class="notes">
più che minare E2EE fa side-stepping: legge in chiaro prima che parta
spiega che intendi per abuso, o anche di sfiga, che succede se si perde una copia del tool per la bakdoor?
conta che 1 su 10k è già un bello score per un classificatore, ma 1 su 10k su una popolazione di 50M persone sono 5k innocenti garantiti sospettati
secondo gli accademici (807) della CSA Academia Open Letter, la tecnologia necessaria per CSAR arriverà tra 10-20 anni
lettera firmata anche da: Agosta, Barenghi, Pelosi, Periello, Zanero
</aside>

----

<x-section-title>Chat Control</x-section-title> 

Perché mi devo preoccupare dei falsi positivi? 

## Io non ho nulla da nascondere <!-- .element: class="fragment" -->

----

<x-section-title>Chat Control</x-section-title> 

Un rilevamento **positivo** comporta:

<ol>
<li>La verifica <strong>manuale</strong> del contenuto da parte di un ente esterno
<li class="fragment">In caso di conferma, la <strong>segnalazione</strong> alle forze dell'ordine
<li class="fragment"><strong>Segnalazione</strong> da parte delle forze dell'ordine al <strong>PM</strong> che provvede all'iscrizione della notizia di reato
<li class="fragment">Avvio delle <strong>indagini preliminari</strong>
</ol>

----

<x-section-title>Chat Control</x-section-title> 

Cosa potrebbe andare storto nel **condividere** materiale con un **ente terzo**?

- Il materiale smette di essere **confidenziale**
- **Una persona** entra in possesso e **visiona** il materiale 

<span class="fragment">Nota bene: i falsi positivi sono ancora più probabili con materiale a **sfondo sessuale**</span>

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

<ul>
<li>Esistono mezzi molto accessibili per bypassare questo filtro, ad esempio <strong>TOR</strong>
<li class="fragment">Allo stato attuale la tecnologia di detection può essere <strong>facilmente aggirata</strong>
<li class="fragment">Le <strong>risorse</strong> delle forze dell'ordine sarebbero dirottate nell'analisi dei <strong>falsi positivi</strong>
<li class="fragment">Una tecnologia che <strong>non</strong> restituisca falsi positivi <strong>non esiste</strong>
</ul>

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
- Nel Regno Unito (dove è attivo un sistema simile) sono stati "**censurati**" video riguardanti la guerra Russo-Ucraina ed il genocidio in Palestina <small>[](https://www.bbc.com/news/articles/cj3l0e4vr0ko)</small>
- In Australia i cittadini dovranno verificare l'eta **prima** di usare un **motore di ricerca** <small>[](https://www.abc.net.au/news/2025-07-11/age-verification-search-engines/105516256)</small>
- Nel Regno Unito si sta già pensando ad una **stretta legislativa** sulle VPN <small>[](https://www.bbc.com/news/articles/cn438z3ejxyo)</small>

----

<x-section-title>Chat Control</x-section-title> 

## Cosa possiamo fare?

- **Informarci**
- Informare gli **altri**
- Avvalerci dei nostri **diritti** da cittadini UE

[fightchatcontrol.eu](https://fightchatcontrol.eu/) per ulteriori informazioni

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

- Bisogna fare qualcosa, ed in fretta per fermare Chat Control
- Ad esempio, Signal minaccia di **non operare** più in UE in caso di entrata in vigore di Chat Control

<aside class="notes">
d'altronde, Free come free speech 
</aside>

----

<x-section-title>Ruolo del FOSS</x-section-title> 

App di messaggistica FOSS e Self-hosted **bypasserebbero** la legge:

<ul>
<li>Cosa potrebbe fare poi l'UE? <strong>Obbligare</strong> ad usare app di messaggistica approvate? Si rischia di avere la versione europea di <strong>WeChat</strong>?
<li class="fragment"><strong>Esattamente</strong> cosa viene coperto da questa legge? Il mio client mail che supporta <strong>PGP</strong> dovrebbe essere incluso?
<ul>

----

<x-section-title>Ruolo del FOSS</x-section-title> 

Oggi più che mai è importante **mobilitarsi** per proteggere il FOSS ed i **propri dati**

----

Letture consigliate:

- [Sito UE HLG going dark](https://home-affairs.ec.europa.eu/networks/high-level-group-hlg-access-data-effective-law-enforcement_en)
- [EDRi](https://edri.org/)
- [CSA Open letter](https://csa-scientist-open-letter.org/Sep2025)
- [fightchatcontrol.eu](https://fightchatcontrol.eu/)

