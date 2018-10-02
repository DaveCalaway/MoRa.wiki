# Benvenuto nel wiki di MoRa.

MoRa è un repository di software, configurazione hardware e documentazione relativi alle attività di sperimentazione della tecnologia **LoRa/LoRaWAN** effettuata a Modena da **Davide Gariselli** ed **Alberto Trentadue**.

Le risorse del repository sono utilizzate per la realizzazione di dimostrativi e/o basi iniziali per ulteriori progetti che utilizzino **LoRaWAN** come infrastruttura di comunicazione digitale per l'**Internet delle Cose (IoT)**.

Brevissima introduzione a [[LoRa]] e [[LoRaWAN]].

# Implementazione di riferimento

Lo sviluppo di MoRa è orientato a realizzare una delle tante possibili implementazioni di una infrastruttura di comunicazione per l'IoT che utilizzi [[LoRaWAN]] come architettura e [[LoRa]] come livello di comunicazione per l'ultimo miglio.

## Relazione con The Things Network

Un esempio autorevole di infastruttura LoRaWAN realizzata a livello mondiale in **Open Source** è il progetto [The Things Network (TTN)](https://www.thethingsnetwork.org/) a cui MoRa fa riferimento in molti aspetti fondamentali.

Abbiamo però voluto realizzare un'infrastruttura (per ora) indipendente da **TTN** per poter studiare nel dettaglio e sperimentare in prima persona alcuni aspetti e problemi a basso livello delle reti LoRaWAN che, in gran parte, sono già risolti e nascosti dai componenti software di **TTN**. 
E' auspicabile comunque che il progetto MoRa si integri con **TTN** nel prossimo futuro per contribuire attivamente alla realizzazione degli scopi di **TTN** che riteniamo molto importanti e meritevoli nelle motivazioni, nelle modalità e nelle ricadute che hanno nello sviluppo dell'IoT.

## Architettura generale di una rete LoRaWAN

Gli elementi fondamentali di una infrastruttura di rete LoRaWAN sono i seguenti:
* **Dispositivi**: Apparecchi di varia natura che realizzano la parte fisica di una rete IoT: sensori, attuatori, display e quant'altro, dotati di collegamento radio con modulazione [[LoRa]].
* **Gateway**: Sono elementi che fanno da tramite tra la comunicazione LoRa dei dispositivi e la rete Internet. Una rete LoRa può avere molti gateway per coprire diverse aree geografiche non raggiungibili con un singolo collegamento LoRa. La comunicazione tra gateway e dispositivi è **"a stella"**, nel senso che ciascun nodo comunica (in ogni istante) con uno e un solo gateway e non c'è instradamento tra nodi. Il gateway contiene un software chiamato **"Packet forwarder"** che traduce un pacchetto dati trasmesso in LoRa in un pacchetto dati [TCP/IP](https://it.wikipedia.org/wiki/Suite_di_protocolli_Internet) instradabile su Internet.
* **Network Server**: Un sistema software che gestisce i servizi fondamentali per integrare integrare i dispositivi con l'infrastruttura di rete. Si occupano, ad esempio, della gestione dello stato dei gateway, della sicurezza, dell'instradamento delle informazioni da e verso le applicazioni, ecc. Il Network Server comunica con i gateway attraverso la rete Internet.
* **Application Server**: Uno o più sistemi software che permettono la realizzazione di applicazioni IoT utilizzando l'infrastruttura LoRaWAN. Su di essi sono installate le componenti software legate alle singole applicazioni oppure software che traducono e/o inoltrano le comunicazioni verso server esterni all'infrastruttura.  