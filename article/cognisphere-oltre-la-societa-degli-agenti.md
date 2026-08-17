---
title: "Cognisphere: oltre la società degli agenti, verso una mente computazionale condivisa"
slug: "cognisphere-oltre-la-societa-degli-agenti"
language: "it"
status: "draft"
author: "Marco Bramato"
date: "2026-08-17"
excerpt: "Un paradigma per sistemi LLM complessi: una sola identità logica, processi cognitivi temporanei, awareness selettiva, memoria consolidata e topologia dinamica."
category: "Intelligenza artificiale"
tags:
  - Intelligenza artificiale
  - LLM
  - Sistemi agentici
  - Architettura software
  - Ricerca
featured_image: "https://raw.githubusercontent.com/bramato/CogniSphere/main/assets/figures/01-one-mind-many-processes.png"
seo_title: "Cognisphere: architettura per sistemi LLM concorrenti"
seo_description: "Cognisphere propone un’alternativa ai sistemi multi-agent a ruoli fissi: processi temporanei, awareness selettiva e memoria con provenienza."
---

![Una sola identità logica genera molti processi cognitivi temporanei](https://raw.githubusercontent.com/bramato/CogniSphere/main/assets/figures/01-one-mind-many-processes.png)

Quando costruiamo sistemi basati su modelli linguistici, tendiamo a organizzarli come organizziamo noi stessi.

Creiamo un manager, un ricercatore, un revisore, un programmatore, un esperto di marketing. Diamo a ogni agente un ruolo permanente, una personalità, una responsabilità. Poi facciamo parlare questi agenti tra loro e affidiamo a un altro agente il compito di mettere insieme il risultato.

È un modello intuitivo. In molti casi funziona. Ma contiene un’assunzione che vale la pena mettere in discussione: **perché una macchina dovrebbe essere organizzata come un’azienda?**

Le organizzazioni umane esistono per compensare limiti molto concreti. Siamo individui separati, con memoria privata, attenzione limitata, esperienze diverse e disponibilità finita. Abbiamo bisogno di ruoli, riunioni, deleghe e gerarchie perché non possiamo condividere direttamente ciò che sappiamo e non possiamo moltiplicare la nostra capacità cognitiva quando serve.

Il software ha vincoli differenti. Può creare un processo, avviarne di nuovi, sospenderli, terminarli, rifocalizzarli. Può assemblare il contesto in modo programmatico, conservare la memoria all’esterno del modello e recuperare soltanto l’informazione pertinente. Lo stesso sistema può occuparsi di problemi diversi senza dover diventare, ogni volta, una nuova persona artificiale.

Da questa osservazione nasce **Cognisphere**.

È una proposta architetturale e un programma di ricerca, non un runtime già validato né una rivendicazione di superiorità. Proprio per questo il paradigma è formulato in modo da poter essere misurato, criticato e, se necessario, confutato.

## Una sola Mind, molti processi cognitivi

La proposta centrale è semplice: invece di pensare a una società di agenti, possiamo pensare a **una sola identità logica che alloca dinamicamente la propria cognizione**.

Questa identità è la **Mind**. È il soggetto logico che riceve un obiettivo, opera entro vincoli e permessi espliciti, e restituisce il risultato finale. Non è una persona giuridica: responsabilità operative, legali e organizzative restano assegnate a esseri umani e istituzioni identificabili.

Una Mind non coincide necessariamente con un singolo modello: processi diversi possono usare modelli e strumenti differenti, purché politica, memoria, provenienza e responsabilità dell’esito restino unificate.

Quando l’obiettivo è complesso, la Mind crea un **Cognitive Cluster**: l’intero episodio operativo necessario per affrontarlo. Dentro il cluster nascono diversi **Cognitive Processes**, ciascuno concentrato su ciò che in quel momento è utile.

Un processo può cercare evidenze. Un altro può provare a smentire l’ipotesi dominante. Un altro ancora può interrogare uno strumento, verificare un vincolo o costruire una sintesi intermedia.

Non sono dipendenti artificiali. Non hanno bisogno di un curriculum, di un reparto o di un titolo permanente. Sono **fuochi d’attenzione computazionali temporanei**.

Se una direzione di ricerca smette di essere utile, il processo può terminare. Se emerge una contraddizione, il sistema può creare un nuovo ramo. Se un’assunzione viene invalidata, il runtime può interrompere il lavoro divenuto obsoleto, conservandone la traccia consentita dalle policy di retention e cancellazione. La forma della cognizione non è un organigramma statico: è un grafo che cambia mentre il sistema impara.

## Il parallelismo non basta

Lanciare dieci chiamate a un modello in parallelo e unire le risposte alla fine non crea una mente condivisa. Crea soltanto calcolo parallelo.

Per parlare di cognizione condivisa deve accadere qualcosa di più: **una scoperta fatta da un processo deve poter influenzare un altro processo prima che il lavoro sia terminato**.

La soluzione più ovvia sarebbe condividere tutto. Ogni processo potrebbe ricevere le conversazioni complete degli altri. Ma questa strada produce rapidamente un sovraccarico di contesto: costi elevati, distrazione, ripetizioni, informazioni sensibili diffuse senza necessità e, soprattutto, convergenza prematura.

Se tutti leggono continuamente la conclusione dominante, i processi smettono di essere davvero indipendenti. Iniziano a produrre variazioni della stessa idea.

Cognisphere propone quindi un meccanismo diverso: l’**Awareness Layer**.

## Awareness prima del retrieval

![I processi ricevono puntatori compatti e recuperano la profondità soltanto quando serve](https://raw.githubusercontent.com/bramato/CogniSphere/main/assets/figures/02-awareness-before-retrieval.png)

Ogni processo pubblica segnali compatti quando scopre qualcosa di rilevante. Il protocollo tiene separati tre aspetti: lo stato epistemico di una tesi (osservazione, ipotesi o inferenza), il tipo di evento (per esempio, richiesta, risultato, decisione o cambiamento di stato) e la priorità di controllo. Una decisione è un atto autorizzato, non una condizione di verità; un interrupt segnala urgenza, ma non rende automaticamente vera la tesi che lo ha generato.

Il segnale non contiene necessariamente tutta l’analisi. Comunica prima di tutto che **un’informazione esiste** e da dove proviene. Se contiene una tesi, ne indica la base: le evidenze disponibili oppure, per un’ipotesi ancora priva di supporto, le assunzioni e i test proposti.

Il sistema valuta poi quel segnale dal punto di vista di ogni possibile destinatario. Quanto è pertinente per il suo focus? Quanto è urgente? È nuovo? Risolve una dipendenza? Contraddice un’assunzione? Se contiene una tesi, quanto è solida la sua base? Il destinatario lo ha già visto?

Da qui derivano tre livelli di consegna:

- **Index**: il processo sa che l’informazione esiste e riceve un puntatore;
- **Context**: riceve un riassunto compatto perché l’informazione è probabilmente utile;
- **Interrupt**: il segnale è abbastanza importante da richiedere una rivalutazione immediata.

È il principio che chiamo **awareness before retrieval**: prima rendere visibile l’esistenza dell’informazione, poi recuperarne la profondità soltanto quando serve.

L’awareness, in questo modello, non è una chat condivisa. È un sistema di allocazione dell’attenzione.

## Un interrupt può cambiare la forma del pensiero

Immaginiamo un cluster che stia valutando l’ingresso in un nuovo mercato. Un processo analizza la domanda, uno i concorrenti, uno i vincoli normativi e un altro cerca attivamente evidenze contrarie.

Il processo normativo scopre che una certificazione obbligatoria richiede dodici mesi. Il processo che calcola i ricavi non ha bisogno di leggere l’intera analisi legale: riceve un puntatore, recupera le evidenze utili e aggiorna la propria stima dei ricavi.

Poco dopo, un altro processo scopre che quella certificazione può essere acquisita attraverso l’acquisto di un operatore locale. Non è un dettaglio: rende obsoleta l’ipotesi di ingresso diretto. Il sistema genera un **Cognitive Interrupt**.

![Un interrupt riconfigura il grafo in modo controllato e verificabile](https://raw.githubusercontent.com/bramato/CogniSphere/main/assets/figures/05-cognitive-interrupt.png)

L’interrupt non dà al modello il potere di modificare direttamente il sistema. Chiede al runtime di rivalutare. Il runtime può mettere in pausa un ramo, annullarne l’esecuzione preservando la traccia consentita dalle policy di retention e cancellazione, creare un processo dedicato all’acquisizione e riallocare il budget.

Il piano iniziale, quindi, non è una costituzione. È un’ipotesi operativa.

## Due piani di cognizione condivisa

Dentro lo stesso cluster, i processi lavorano per un unico risultato. La loro **Cluster Awareness** può essere frequente e molto reattiva.

Ma Cognisphere prevede anche un secondo livello. Cluster diversi della stessa Mind possono essere associati da una **Cognitive Key**: una chiave esplicita che identifica un dominio cognitivo comune.

![Cluster distinti mantengono i propri confini mentre alcuni segnali attraversano un piano federato separato](https://raw.githubusercontent.com/bramato/CogniSphere/main/assets/figures/03-two-awareness-planes.png)

Una scoperta fatta durante l’analisi di un mercato può diventare rilevante, mesi dopo, per un altro obiettivo collegato. Il segnale può attraversare il piano di **Global Awareness**, ma conserva sempre il cluster di origine, le fonti, lo scope e le valutazioni di affidabilità e incertezza; l’accesso viene rivalutato per ogni destinatario.

I due piani non devono confondersi. Un’informazione locale dice: “questo conta per l’episodio che stiamo eseguendo”. Un’informazione globale dice: “un episodio collegato ha prodotto qualcosa che potrebbe contare qui”.

E “globale” non significa visibile a tutti. Significa limitato dalla chiave, dai permessi e dalla provenienza.

La chiave associa; non autorizza. Ogni trasferimento resta soggetto alle policy di accesso.

## La memoria non è un log infinito

Molti sistemi dichiarano di avere memoria perché conservano tutto. Ma accumulare cronologia non significa imparare.

Un archivio grezzo contiene duplicati, conclusioni ormai obsolete, contraddizioni, riassunti di riassunti e affermazioni del modello che rischiano di diventare “vere” solo perché sono state ripetute.

Cognisphere distingue il contesto di lavoro, la memoria episodica e la memoria semantica a lungo termine. Gli episodi registrano ciò che è accaduto. La conoscenza durevole nasce invece da un ciclo di **Consolidation**.

![Gli episodi grezzi diventano conoscenza semantica senza perdere i fili della provenienza](https://raw.githubusercontent.com/bramato/CogniSphere/main/assets/figures/04-memory-consolidation.png)

Il consolidamento raggruppa le evidenze, riconosce i duplicati, conserva le contraddizioni, separa osservazioni e inferenze, collega i concetti, marca le credenze superate e aggiorna gli indici di ricerca.

L’analogia informale è il sogno, non in senso biologico, ma computazionale: agire e riorganizzare l’esperienza sono due attività differenti.

Senza consolidamento, la memoria persistente diventa soltanto un log più grande, non una mente migliore.

## Condividere senza creare un’eco

Una mente condivisa ha un rischio strutturale: trasformarsi in una camera dell’eco.

Per questo Cognisphere richiede di distinguere osservazioni, ipotesi e inferenze dagli atti decisionali. Conserva la provenienza delle fonti, protegge alcuni rami indipendenti, prevede processi dedicati alla falsificazione e introduce controlli affinché dieci riassunti della stessa fonte non vengano considerati dieci conferme.

Il consenso è uno stato del sistema. Non è una fonte epistemica.

Questa disciplina è centrale perché un errore isolato è limitato; un errore propagato attraverso l’intera Mind può contaminare processi, memoria e risultati futuri.

## I modelli propongono, il runtime dispone

Un’altra separazione decisiva riguarda l’autorità.

Il modello può proporre di creare un processo, usare uno strumento, cambiare una dipendenza, dichiarare il lavoro completo o pubblicare un interrupt. Ma non applica direttamente queste decisioni.

Un **control plane con autorità sullo stato e vincolato dalle policy** verifica permessi, budget, stato corrente, versioni, idempotenza e conseguenze prima di modificare il sistema o produrre effetti esterni. I singoli controlli dovrebbero essere deterministici o riproducibili quando possibile; non è invece richiesto il determinismo globale di inferenza, scheduling distribuito e ranking appreso.

Questo significa che un retry non deve pubblicare due volte lo stesso articolo, inviare due volte lo stesso messaggio o ripetere un acquisto. L’autorizzazione viene ricontrollata subito prima dell’effetto esterno, perché permessi e stato possono cambiare fra proposta ed esecuzione. Significa anche che un processo non ottiene strumenti perché si è autodefinito “manager” o “amministratore”: riceve soltanto le capacità autorizzate per il proprio focus.

L’autonomia non è assenza di governo. È libertà operativa dentro confini verificabili.

## Un’interfaccia dichiarativa non implica opacità

Dal punto di vista di chi usa il sistema, si specificano l’obiettivo, i vincoli e la forma del risultato, senza dover progettare manualmente un’azienda di agenti.

Ma il funzionamento interno deve restare osservabile. Il sistema deve poter mostrare il grafo dei processi, le transizioni, gli strumenti utilizzati, le evidenze, i segnali pubblicati e consumati, i costi, gli interrupt, le letture di memoria e la validazione finale.

Non serve esporre il chain-of-thought privato del modello. Serve registrare decisioni, evidenze e stato operativo.

## Un’ipotesi, non un dogma

È importante essere molto chiari: Cognisphere oggi è una proposta architetturale e un programma di ricerca. Non sto presentando un runtime già validato né sostenendo che sia sempre superiore.

Il paradigma deve essere confrontato almeno con:

1. un singolo agente molto capace, dotato degli stessi strumenti;
2. processi paralleli isolati, uniti soltanto alla fine;
3. un sistema multi-agent tradizionale basato su ruoli;
4. un sistema che condivide ampie porzioni della trascrizione.

Le metriche non possono limitarsi alla qualità apparente della risposta. Occorre misurare copertura e qualità delle evidenze, completezza della provenienza, contraddizioni, trasferimento utile tra processi, velocità di adattamento, lavoro duplicato, diversità delle ipotesi, costi, latenza, sicurezza e utilità della memoria nel tempo.

Se la cognizione condivisa non produce un vantaggio sufficiente a giustificare coordinamento, complessità e nuovi rischi, l’architettura va corretta o abbandonata.

## Da dove viene e dove vuole andare

Cognisphere non nasce nel vuoto. Condivide intuizioni con le architetture a lavagna come [Hearsay-II](https://doi.org/10.1145/356810.356816), con sistemi agentici che alternano ragionamento e azione come [ReAct](https://arxiv.org/abs/2210.03629), con la [retrieval-augmented generation](https://arxiv.org/abs/2005.11401), con modelli di memoria e riflessione come [Generative Agents](https://arxiv.org/abs/2304.03442) e [Reflexion](https://arxiv.org/abs/2303.11366), e con sistemi multi-agent dinamici come [DyLAN](https://arxiv.org/abs/2310.02170), [AMAS](https://aclanthology.org/2025.emnlp-industry.144/) e [MAS-GPT](https://proceedings.mlr.press/v267/ye25g.html). Il grafo dinamico, da solo, non è quindi una rivendicazione di novità.

La sua proposta specifica sta nel modo in cui questi elementi vengono composti: **una sola identità logica, processi temporanei, awareness specifica per il destinatario, due piani separati, controllo autorevole, provenienza obbligatoria e consolidamento della memoria**.

La [repository pubblica di Cognisphere](https://github.com/bramato/CogniSphere) contiene il manifesto, la formalizzazione concettuale, il protocollo di awareness, il modello delle minacce, l’architettura di riferimento e un protocollo sperimentale pensato per rendere l’ipotesi falsificabile.

## Una macchina non deve fingere di essere un’azienda

Il punto finale non è che le macchine pensino come noi. È quasi il contrario.

Se la cognizione artificiale possiede vincoli e possibilità differenti, dobbiamo permettere anche alla sua architettura di essere differente.

Possiamo continuare a costruire società di agenti quando quel modello è utile. Ma possiamo anche esplorare sistemi in cui l’identità resta una, la cognizione diventa parallela, l’attenzione viene condivisa selettivamente, la memoria migliora invece di accumularsi e la forma del pensiero cambia insieme alle evidenze.

Questa è l’ipotesi di Cognisphere: **non un’azienda artificiale che coordina dipendenti artificiali, ma una Mind computazionale che alloca dinamicamente la propria cognizione**.

Vuoi mettere alla prova questa ipotesi? Parti dal [protocollo sperimentale](https://github.com/bramato/CogniSphere/blob/main/docs/07-evaluation-protocol.md) e apri una issue con benchmark, controesempi o failure mode riproducibili: in questa fase, confutare Cognisphere è utile quanto implementarla.
