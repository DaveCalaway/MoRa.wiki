(work in progress)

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

## Architettura
La nostra è una implementazione minimale ma completa di una rete [[LoRaWAN]] e quindi ne segue l'architettura
L'implementazione comprende un **nodo**, un **gateway** ed un server che include sia la funzione di **Network Server** che quella di Application Server. 

_figura_

## Il Nodo

## Il Gateway

## Il Network Server e Application Server

## Integrazione dell'applicazione demo