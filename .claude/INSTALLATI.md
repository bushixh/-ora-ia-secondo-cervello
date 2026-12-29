# Componenti installati

Installati il 29 dicembre 2026 copiando i file, senza modificarli.
Nessuno script di installazione è stato eseguito. Non ci sono hook, server MCP o processi automatici.

## Da dove vengono

| Progetto | Indirizzo | Versione (commit) | Licenza |
| --- | --- | --- | --- |
| ECC | https://github.com/affaan-m/ECC | `b5aa19e15c8fd370319ea22f8d1104d42aa0af34` | MIT, in `licenze/ECC-LICENSE` |
| Replica | https://github.com/Jakeschincariol/replica-skill | `77c9436fb3d18c3d58169efb8caf4fe906b0dc51` | MIT, in `licenze/replica-skill-LICENSE` |

## 5 agenti (da ECC, in `agents/`)

| Nome | A cosa serve |
| --- | --- |
| `database-reviewer` | Controlla query, struttura, permessi e velocità di database PostgreSQL |
| `silent-failure-hunter` | Cerca errori nascosti o ignorati nel codice |
| `security-reviewer` | Cerca problemi di sicurezza e chiavi lasciate nel codice |
| `planner` | Prepara piani di lavoro per funzioni complesse |
| `react-reviewer` | Controlla il codice React: correttezza, accessibilità, velocità |

## 11 skill (da Replica, in `skills/`)

Servono a costruire una propria versione di un'app esistente, senza copiarne codice, testi o marchio.

| Nome | A cosa serve |
| --- | --- |
| `replica-recon` | Studia l'app di partenza: schermate, percorsi, funzioni |
| `replica-architect` | Sceglie le tecnologie e progetta database e API |
| `replica-design` | Crea colori, caratteri e componenti; controlla il contrasto |
| `replica-build` | Costruisce le schermate una alla volta |
| `replica-backend` | Costruisce accessi, database, pagamenti ed email |
| `replica-test` | Prova i percorsi e segnala gli errori |
| `replica-diff` | Confronta la propria app con l'originale |
| `replica-entrepreneur` | Analizza recensioni pubbliche per trovare miglioramenti |
| `replica-brand` | Definisce nome e identità propri; cerca resti dell'originale |
| `replica-launch` | Prepara pagina di lancio, prezzi e schede per gli store |
| `replica-deploy` | Guida la messa online, dopo la conferma dell'utente |

## Da sapere

- Claude può scegliere da solo un agente o una skill quando la richiesta è adatta.
- `database-reviewer` contiene esempi di comandi che si collegano al database indicato in `DATABASE_URL`. Usarlo su dati reali solo dopo averlo deciso.
- Alcuni agenti e skill suggeriscono comandi `npm` o `npx`, che possono scaricare pacchetti; `npm audit` invia l'elenco delle dipendenze al registro npm.
- `replica-backend`, `replica-launch` e `replica-deploy` citano servizi che possono essere a pagamento (per esempio Stripe e Vercel). Nessuno è stato attivato.
- Alcuni file citano altri componenti di ECC (per esempio `typescript-reviewer`) che non sono installati.
