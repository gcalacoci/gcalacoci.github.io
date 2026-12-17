---
title: Curriculum
url: /resume/it/
description: "Giulio Calacoci, Principal Software Engineer: esperienza, open source, talk e competenze."
---

[Scarica il PDF](/cv/giulio-calacoci-cv-it.pdf) · ultimo aggiornamento ottobre 2026 · [English version](/resume/)

**Principal Software Engineer · Tech Lead · Infrastruttura per agenti AI, PostgreSQL, Platform Engineering**

Firenze · Disponibile da remoto (UE) · asdmaster@gmail.com  
[linkedin.com/in/gcalacoci](https://www.linkedin.com/in/gcalacoci) · [github.com/gcalacoci](https://github.com/gcalacoci) · [gcalacoci.com](https://gcalacoci.com)

*20 anni nel software, 15 su PostgreSQL · infrastruttura per agenti AI dal 2025 · ho progettato, guidato e costruito le piattaforme CI/CD da cui passava il rilascio di ogni prodotto · tech lead*

---

## Profilo

Principal engineer, 20 anni nel software, 15 su PostgreSQL. Per due volte ho progettato, guidato e costruito la piattaforma di continuous delivery da cui passava ogni prodotto: in 2ndQuadrant e poi con Foundation in EDB. Ho guidato il team di Barman, il backup manager open source di PostgreSQL. Ho realizzato proof of concept per l'executive leadership: un ottimizzatore per PostgreSQL e, dal 2025, agenti AI, da cui sono nati pg-airman-mcp e il team AI di EDB. Cerco un nuovo ruolo come Staff o Principal engineer che guida ancora un team, oppure come Head of Engineering, da remoto o nell'area di Firenze.

---

## Esperienza

### EDB (EnterpriseDB) · Principal DevOps Architect → Principal Software Engineer
*set 2020 – ago 2026 · Firenze (da remoto)*

Entrato in EDB con l'acquisizione di 2ndQuadrant.

**AI e infrastruttura per agenti (mar 2025 – ago 2026)**

- Da marzo 2025, in parallelo al ruolo di lead di Barman: R&D e proof of concept con il VP della business unit su agenti AI e PostgreSQL. Uno di questi è diventato pg-airman-mcp, il fork EDB del progetto postgres-mcp, che ho portato alla 1.0 e in produzione (vedi Open Source).
- Team AI (mar 2026 – ago 2026): spostato dal team Barman al team AI per la mia seniority, il mio lavoro su MCP e il mio approccio all'AI; parte del gruppo che rivedeva le decisioni architetturali con VP e SVP.
- Parte del team dei Principal che ha riprogettato l'architettura di EDB AIDB insieme al VP AI Architect.
- Ho costruito il layer delle connessioni e co-progettato il layer dei tool per gli agenti di EDB AIDB; parte del team di AIDB 7.7, che ha aggiunto a Postgres un endpoint MCP e agenti in-database per i clienti enterprise di EDB.
- Ho progettato session tracing e purpose logging, un audit trail che collega ogni query alla sessione dell'agente e allo scopo dichiarato; ho lavorato alla governance degli agenti con ruoli, grant e row-level security di Postgres. Ho sviluppato componenti Python per il fork interno di Langflow di EDB.

**Tech lead: Barman e progetto di ottimizzazione PostgreSQL (2023 – mar 2026)**

- Ho guidato la direzione tecnica di [Barman](https://github.com/EnterpriseDB/barman), il backup and recovery manager open source per PostgreSQL (oltre 3.200 stelle su GitHub), scritto in Python: archiviazione e streaming dei WAL, base backup e point-in-time recovery, con backup su disco locale o cloud storage (S3, Azure Blob, Google Cloud Storage). Team fino a sei ingegneri; design doc (RFC) e review delle PR; 25 release (dalla 3.4 alla 3.18), con la decisione go/no-go presa insieme al director.
- Ho reso il prodotto più affidabile: integrazione con il failover di PostgreSQL, testata su cluster Kubernetes che simulano failover e switchover; backup incrementali e ripristinabili dal punto di interruzione; ho progettato e guidato il supporto a storage di backup immutabile (WORM).
- Support engineer di secondo livello (esperto) per backup e recovery su installazioni dei clienti, diverse con Very Large Database (VLDB), con analisi post-incidente/post-mortem regolari.
- Progetto di ottimizzazione PostgreSQL (2024 – mar 2026): nato come proof of concept per il VP della business unit; dopo una presentazione all'executive leadership è diventato un progetto, che ho guidato facendo da mentor a sviluppatori junior. Gira nel control plane del servizio Postgres gestito multi-tenant di EDB (DBaaS) su Kubernetes.
- Ho progettato il colloquio tecnico usato dai miei team per le assunzioni. Ho assunto quattro ingegneri nel team Barman e li ho seguiti come mentor; oggi scrivono la maggior parte del codice di Barman.
- Primo ad adottare GitHub Copilot nel team Barman, sul GitHub enterprise di EDB; ho presentato la configurazione al team.

**Principal DevOps Architect: Foundation, continuous delivery (2020 – 2023)**

- Lead architect e creatore di **Foundation**, il framework EDB basato su GitHub per compilare, testare, firmare e pubblicare ogni prodotto EDB: 7 famiglie di sistemi operativi e 4 architetture CPU, su GitHub Actions, AWS e Cloudsmith. L'ho portato da zero all'adozione da parte di tutti i team di prodotto; la preparazione di una release è passata da giorni a circa un giorno.
- Uno dei titolari dell'account AWS di Foundation; ne ho gestito l'infrastruttura come codice con Terraform e Helm, comprese le funzioni AWS Lambda che verificavano e distribuivano i pacchetti. Controlli sui rilasci: review e firma prima della pubblicazione, code scanning con SonarQube, inventario di componenti e licenze (SBOM) dei pacchetti con Black Duck, penetration test.
- Technical lead del team che ha unificato le infrastrutture CI/CD di EDB e 2ndQuadrant, lavorando con l'SVP sulle decisioni infrastrutturali.
- Responsabile diretto di collaboratori, di cui ho condotto le valutazioni delle performance.

### 2ndQuadrant · Continuous Delivery Manager
*set 2016 – set 2020 · Prato*

- Ho progettato, costruito e gestito la piattaforma di continuous delivery dell'azienda: un framework basato su Jenkins, Groovy e Docker che ha standardizzato le build di ogni prodotto su ogni distribuzione Linux supportata, con firma, pubblicazione e scansione dei pacchetti automatizzate. Il tempo di rilascio è passato da giorni a ore.

### 2ndQuadrant · Python Developer e PostgreSQL Consultant
*ago 2011 – set 2020 · Prato*

- Sviluppatore di Barman dal 2013, per un periodo unico sviluppatore del progetto e suo principale contributor.
- Support engineer PostgreSQL (L1 e L2) nei turni di reperibilità, weekend compresi: gestivo le call con i clienti durante i disservizi o vi partecipavo come esperto.
- Consulente di disaster recovery e alta affidabilità: supporto in situazioni di crisi, consulenza, formazione e progettazione di database ad alte prestazioni.

### Esperienze precedenti
- **Devise.IT s.r.l.**, Software Analyst (2009–2011): applicazioni web in Java, PHP e JavaScript. **grafica-web**, Chief Web Application Developer (2008–2009): guida di un piccolo team.

---

## Open Source

- **[Barman](https://github.com/EnterpriseDB/barman)**: contributor principale dal 2013, tech lead 2023–2026.
- **[pg-airman-mcp](https://github.com/EnterpriseDB/pg-airman-mcp)**: server MCP che dà agli agenti AI un accesso governato a PostgreSQL. Ho portato il fork EDB alla 1.0 e oltre (sviluppato con l'aiuto dell'AI): OAuth 2.0, session tracing e purpose logging, container hardened, cinque release. Presentato in una [serie di Red Hat Developer](https://developers.redhat.com/articles/2026/06/09/integrate-openshift-ai-and-pg-airman-mcp-server) su OpenShift AI, scritta insieme all'AI lead di EDB.

---

## Progetti indipendenti (2026)

- **Orchestratore di agenti:** Claude pianifica e guida modelli più economici o gratuiti in una sandbox; i task di sviluppo partono da un test che fallisce, i controlli vengono rieseguiti e io rivedo il risultato. Classi di dati decidono quali modelli possono vedere quali dati; i percorsi si basano sui tassi di successo registrati, e replay bench rieseguono feature reali già sviluppate confrontandole con la build di riferimento.
- **Guardrail:** un hook pre-tool blocca la lettura di segreti, i push e i comandi distruttivi, con test e audit log; un fact gate verifica le affermazioni nelle bozze rispetto ai documenti sorgente.
- **Pipeline di dati autonome:** pipeline notturne di agenti raccolgono dati dal web da oltre 400 fonti (circa 18.000 elementi in una notte tipica, fino a circa 36.000), rallentano davanti ai rate limit, rilevano i blocchi anti-bot e lasciano agli agenti il triage dei risultati.
- **[session-council](https://github.com/gcalacoci/session-council)** (open source, MIT): regole e una skill di giudizio per sessioni Claude Code di lunga durata che si rivedono il lavoro a vicenda. Primi round alla cieca, motivazioni etichettate come fatto o ipotesi, un fatto verificato pesa più di una maggioranza, e i voti sono solo raccomandazioni: ogni decisione la approvo io. Usato per ristrutturare questo CV.

## Articoli e talk

- **Blog** su [gcalacoci.com](https://gcalacoci.com/posts/), ripubblicato su dev.to: la serie *Searching for a job in the AI era*, scritta mentre la ricerca è in corso, e [un post sulle sessioni Claude Code che si rivedono a vicenda](https://gcalacoci.com/posts/letting-my-claude-code-sessions-argue/).
- **Talk** ([dettagli e slide](https://gcalacoci.com/talks/)):
    - *Barman, past, present, and future of a pioneer community project*, PGConf.EU 2025, Riga
    - *From 0 to 100: Business continuity with PostgreSQL*, e un workshop in due parti su backup e disaster recovery di PostgreSQL, DataOps Barcelona 2019
    - *PostgreSQL and Python, a match made in heaven*, EuroPython 2017
    - *Step up and face the disaster*, Dalibo PG Session #8, 2016
    - In italiano: PyCon Italia dal 2015 al 2018, PgDay.IT 2017, 5432...MeetUs! 2016

---

## Competenze

- **PostgreSQL:** alta affidabilità, replica, failover, backup e point-in-time recovery, disaster recovery, performance tuning, ruoli, grant e RLS
- **Piattaforma:** Kubernetes in lavori di architettura e sviluppo, Terraform, Helm, GitHub Actions, Jenkins, CI/CD e automazione dei rilasci, Docker e Docker Compose, Linux; AWS (EC2, S3, IAM, VPC, ECR, RDS, Lambda, CloudWatch, App Runner; ampio utilizzo pratico); monitoraggio con Nagios, Zabbix, Grafana, un po' di Prometheus
- **AI engineering:** agenti LLM in produzione, server MCP e accesso ai tool, controllo degli accessi degli agenti (OAuth 2.0, ruoli, grant e RLS di Postgres), session tracing e purpose logging, Langflow; orchestrazione multi-agente, eval e replay bench, guardrail con revisione umana, sviluppo spec-driven e TDD con agenti; lavoro agentico quotidiano con Claude Code (skill, memoria, subagent)
- **Linguaggi:** Python (senior), SQL, Go (conoscenza operativa)
- **Metodo di lavoro:** responsabilità end-to-end; partire senza una specifica chiara e darle forma (piattaforma CD di 2ndQuadrant, proof of concept per il VP); documenti di design e di decisione; confronto regolare con product manager e altri principal engineer sui loro progetti; cicli di feedback con i clienti; maintainership open source; assunzioni e mentoring; team remoti e asincroni, documentazione per tutto

## Formazione e lingue

- Informatica, Università degli Studi di Firenze, 2002–2008 · interrotta per lavorare come sviluppatore
- **Italiano** (madrelingua) · **Inglese** (competenza professionale piena)
