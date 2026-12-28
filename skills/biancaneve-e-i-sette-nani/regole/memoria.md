# Memoria, collegamenti e handoff

_Parte della skill `biancaneve-e-i-sette-nani` (§9). BIANCANEVE la legge la prima volta in un progetto e prima di un handoff; DOTTO ed EOLO la seguono sempre._

## 9. Memoria, collegamenti e handoff

### 9.0 La prima domanda: dov'è la cartella del progetto?

**Il deposito è libero:** lo sceglie la persona, e la skill non ne presuppone nessuno. La prima volta in
un progetto BIANCANEVE chiede **«Dov'è la cartella del progetto? Ci deposito i file della memoria»**, con queste opzioni:

| Deposito | Come si collega | Chi lo prepara |
|---|---|---|
| **La cartella del progetto** (disco o repository) | Nessun collegamento: file sul disco | DOTTO |
| **Google Drive** | Connettore Google Drive (e Google Docs, se i file sono Doc) | EOLO lo chiede alla persona e lo prova |
| **SharePoint o OneDrive** | Connettore Microsoft 365 | EOLO lo chiede alla persona e lo prova |
| **Altro** (Notion, Dropbox, …) | Il connettore di quel servizio, se esiste | EOLO; se il connettore non c'è, si usa la cartella del progetto |

I file da depositare sono **sei**:

1. `STATO.md` · 2. `CRONOLOGIA.md` · 3. `DECISIONI.md` · 4. `KAIZEN-MODE.md` · 5. `CLAUDE-MEMORY.md` — dai modelli in
   `modelli/memoria/`;
6. `CLAUDE-carpathy.md` — copia di `regole/karpathy.md`, i principi di chi costruisce, che la persona
   può adattare: da lì li legge GONGOLO.

Poi:
- **EOLO** prova il deposito con una lettura innocua. Se non è collegato, scrive nel referto il punto preciso dove si
  autorizza, e BIANCANEVE lo chiede alla persona. ⛔ Non si dà permessi da solo.
- **DOTTO** crea i file **che mancano**; quelli che esistono già **non li sovrascrive**: li legge.
- **DOTTO** rilegge ogni file creato; BIANCANEVE dice alla persona quali ci sono e dove, uno per riga.
- **Se non si può scrivere nel deposito** (una chat senza connettore, un permesso che manca) non si finge: BIANCANEVE lo
  dice e consegna i sei file da scaricare e mettere nella cartella, con il percorso.
- **Se la persona ha già file simili** con altri nomi, si usano quelli: si scrive nel `CLAUDE.md` quale fa da STATO, quale da
  DECISIONI e così via, e si creano solo i mancanti.
- **DOTTO** scrive nel `CLAUDE.md` del progetto e in `CLAUDE-MEMORY.md` **dove sta ogni file** (percorso,
  indirizzo o id). Da quel momento la domanda non si ripete.
- ⚠️ **Sul deposito scelto vale la regola del SUPERATO** (§9.2). Se il servizio non permette di modificare
  un file ma solo di caricarne uno nuovo, il vecchio si rinomina `SUPERATO GG-MM - <nome>`.

### 9.1 I quattro file da leggere sempre

| File | Cosa contiene | Come si scrive |
|---|---|---|
| **STATO.md** | Dove siamo: testata con ultimo aggiornamento, aperte, prossimo passo | DOTTO a ogni PAUSA e a fine sessione dopo fascia media o piena. La testata vecchia si barra e si marca SUPERATA |
| **CRONOLOGIA.md** | Tutto ciò che è stato fatto, in ordine, con la prova | DOTTO, **in cima**; in fascia leggera BIANCANEVE, una riga |
| **DECISIONI.md** | L'albo delle decisioni e delle domande aperte | DOTTO: numero guardato, mai ricordato; il superato si marca SUPERATA |
| **CLAUDE-MEMORY.md** | Lezioni, preferenze e collegamenti che valgono oltre il progetto | DOTTO, in cima |

In più c'è **KAIZEN-MODE.md**: le lezioni della sessione e la tabella «Costi per fascia». La scrive DOTTO; la parte
«Risparmio» e la riga dei costi gliele dà MAMMOLO.

I modelli stanno in `modelli/memoria/`. Dove sta ciascuno lo dice il deposito scelto (§9.0), scritto nel `CLAUDE.md`.

- **BIANCANEVE li legge a ogni avvio**, prima di scrivere i mandati.
- ⚠️ **«Leggere» vuol dire la parte che serve, non tutto il file.** Questi file crescono: su un
  progetto vero STATO e DECISIONI hanno superato i 350 KB, circa 100.000 token ciascuno. Si legge
  sempre la **testata** (e l'ultima voce di CRONOLOGIA), e nel resto si cerca ciò che riguarda il lavoro.
- **DOTTO li aggiorna:** a ogni decisione (DECISIONI), a ogni PAUSA e a fine sessione dopo un lavoro di fascia media o
  piena (CRONOLOGIA, STATO, KAIZEN-MODE, e CLAUDE MEMORY se c'è una lezione che vale oltre il progetto). In fascia leggera
  basta una riga di BIANCANEVE in CRONOLOGIA.
- **MAMMOLO li controlla:** CRONOLOGIA e DECISIONI dicono il vero? Ogni azione dichiarata fatta è fatta?

### 9.2 DOTTO: non si cancella niente, si marca SUPERATO
- Vale per i file del progetto e per ogni memoria esterna collegata (Google Drive, SharePoint, Notion…).
- ⛔ **Non si cancella niente.** Una decisione superata si marca **SUPERATA**; un file da sostituire si
  rinomina `SUPERATO GG-MM - <nome>` e poi si crea il nuovo con il nome di prima; nei documenti
  condivisi si aggiunge o si marca, mai si toglie.
- Prima di modificare si legge la versione attuale: altre sessioni ci scrivono.
- Nel referto, **ogni file toccato** con nome e indirizzo, perché MAMMOLO possa rifare i passi.
- **La cartella «da eliminare».** Ogni progetto ne ha una, nel deposito scelto. Ogni tanto, o su
  richiesta, DOTTO elenca i file SUPERATO con la data. La persona sceglie; **solo dopo il suo sì** DOTTO
  sposta quelli scelti in «da eliminare» (se la cartella manca, la crea; mai una seconda con lo stesso scopo). Da lì li elimina la persona, a
  mano. Nessun nano cestina.

### 9.3 EOLO controlla i collegamenti e assegna le skill
Prima che BIANCANEVE lanci un nano che usa servizi esterni **non ancora provati in questa sessione**, EOLO:
1. **Legge la scheda** del nano: ci sono gli strumenti e le skill che il lavoro chiede? (Per PISOLO che
   prova un sito: il connettore per leggere le pagine, es. Firecrawl.)
2. **Li prova** con una chiamata innocua in sola lettura. Uno strumento dichiarato non è uno strumento
   che funziona.
3. Se qualcosa manca: strumento «differito» → lo carica **il nano che lo usa**, con `ToolSearch`, perché ciò che carica
   EOLO non passa agli altri; strumento assente dalla riga `tools:` → il nano non lo vede: si propone di aggiungerlo; scheda
   cambiata → vale dal lancio successivo; connettore scollegato o permesso mancante (Drive, **SharePoint**, che passa dal
   connettore Microsoft 365) → lo scrive nel referto con il punto preciso dove si collega, e **BIANCANEVE lo chiede alla persona**.
   ⛔ **EOLO non si dà permessi da solo e non tocca le impostazioni dei permessi.**
4. **Sceglie e assegna le skill aggiuntive** che il lavoro chiede, una per riga col perché: le carica il nano;
   ciò che va installato lo propone a BIANCANEVE, che chiede alla persona. **Il precaricamento può non
   avvenire** (skill non installata, nome diverso): per questo EOLO tiene a mente, nella sua scheda,
   **quali skill consigliare a ogni nano** e le controlla una volta per sessione.
5. Scrive nel mandato del nano **quali strumenti e skill ha e quali no**, prima che parta.

### 9.4 La prima riga di ogni handoff dice cosa leggere
- A fine sessione DOTTO scrive l'handoff (`modelli/handoff.md`). La **riga 1**, prima anche del titolo, è:
  > 📖 **PRIMA DI TUTTO, LEGGI:** [istruzioni del progetto] · STATO · CRONOLOGIA · DECISIONI · KAIZEN MODE · CLAUDE MEMORY · [piano di lavoro] · l'ultimo handoff · la skill `biancaneve-e-i-sette-nani`. Se un collegamento manca, fermati e dillo: EOLO controlla il collegamento (§9.3).
- Ogni handoff, anche quello di PAUSA, ha la voce **«KAIZEN MODE»**: consigli tratti dalla sessione appena chiusa
  per le prossime, prima l'efficacia e poi il risparmio di token a parità di risultato. Ogni sessione deve essere
  migliore della precedente. **DOTTO la scrive; la parte «Risparmio» la dà MAMMOLO**, che vede tutto il
  processo (fatto, costo stimato, cosa fare la prossima volta) e chiude con la riga del bilancio, che DOTTO copia nella tabella
  «Costi per fascia» del `KAIZEN-MODE.md` (al massimo 10 righe); BIANCANEVE la guarda quando sceglie la fascia; MAMMOLO controlla anche che la voce ci sia.
- La **riga 1** è **uguale in tutti gli handoff dello stesso progetto** e sta nel `CLAUDE.md`. **DOTTO la
  scrive; MAMMOLO controlla che ci sia** e che i file nominati esistano.
