# Quanto consuma la skill

_Misure della versione 1.20.1 (24 dicembre 2026). I caratteri sono contati sui file; i token sono una
**stima** (in italiano circa un token ogni 3–3,5 caratteri), non una misura. Per la misura esatta: in
Claude Code il comando `/context`, prima e dopo «ATTIVA I nani»._

## In breve

| Quando | Cosa entra nel contesto | Token (stima) |
|---|---|---|
| La skill è installata ma non la usi | Solo la descrizione (890 caratteri) | 250–300 a conversazione |
| Dici «ATTIVA I nani» | `SKILL.md` (17.597 caratteri) | 5.000–5.900 |
| Prima volta in un progetto | + `regole/memoria.md` e il modello `CLAUDE-progetto-nani.md` | + 3.200–3.700 |
| Parte un nano (Claude Code, agenti veri) | La sua scheda, **nel contesto del nano**, non in quello principale | 1.600–3.500 per nano |
| In una chat senza agenti (claude.ai) | Le schede dei nani che BIANCANEVE interpreta | 1.600–3.500 per scheda |

Prima della 1.16.0 `SKILL.md` aveva 29.877 caratteri (8.500–10.000 token): ora il nucleo pesa circa la metà.

## La skill a strati

`SKILL.md` tiene solo il nucleo: avvio, ruoli, modalità, catena di controllo, fasce, regole di onestà,
mandato e referto. Il resto sta in file che si leggono **solo quando servono**:

| File | Caratteri | Token (stima) | Chi lo legge, e quando |
|---|---:|---:|---|
| `regole/skill-dei-nani.md` | 6.584 | 1.900–2.200 | EOLO prima di ogni lavoro; BIANCANEVE quando scrive un mandato |
| `regole/skill-eolo.md` | 5.162 | 1.500–1.700 | Solo EOLO, solo quando serve: skill fuori elenco e le loro condizioni |
| `regole/memoria.md` | 6.493 | 1.900–2.200 | BIANCANEVE la prima volta in un progetto e prima di un handoff |
| `regole/altri-usi.md` | 3.186 | 910–1.100 | Fuori dal codice, «nani in persona», progetto nuovo |
| `regole/di-guardia.md` | 6.981 | 2.000–2.300 | Solo nei giri «di guardia» |
| `regole/karpathy.md` | 2.479 | 710–830 | GONGOLO sempre; BIANCANEVE quando scrive un piano |
| `regole/scrittura-chiara.md` | 1.712 | 490–570 | DOTTO sempre |
| `regole/certezza.md` | 1.626 | 460–540 | Quando si dà il grado di certezza |
| `regole/cappelli/` (un file per nano) | 2.092–2.586 l'uno | 600–860 l'uno | Solo in modalità decisoria: ogni nano legge il suo |
| `modelli/` (mandato, referti, handoff) | 1.150–1.510 l'uno | 330–500 l'uno | Quando si scrive quel documento |

## Le schede dei nani

| Scheda | Caratteri | Token (stima) |
|---|---:|---:|
| BIANCANEVE | 6.195 | 1.800–2.100 |
| PISOLO | 7.631 | 2.200–2.500 |
| CUCCIOLO | 5.673 | 1.600–1.900 |
| GONGOLO | 6.246 | 1.800–2.100 |
| BRONTOLO | 6.677 | 1.900–2.200 |
| DOTTO | 7.497 | 2.100–2.500 |
| MAMMOLO | 9.519 | 2.700–3.200 |
| EOLO | 10.495 | 3.000–3.500 |

Con gli agenti veri (Claude Code) ogni scheda resta nel contesto del suo nano, più le skill precaricate
della scheda; nel contesto principale torna solo il referto.

## `nani-strumenti` (consigliata)

Non è precaricata. Quando un nano la apre entra `SKILL.md` (5.754 caratteri, 1.600–1.900 token), poi
**solo il file dello strumento** che serve: da 4.986 a 21.523 caratteri (1.400–7.200 token).

## Come spendere meno

1. **Lancia solo i nani che servono.** Ogni nano in più è una scheda in più, e un referto in più da leggere.
2. **Scegli la fascia giusta.** La fascia leggera fa meno controlli e meno referti; quella piena solo dove il danno lo giustifica.
3. **Dai i file della memoria letti a metà.** STATO, CRONOLOGIA e DECISIONI crescono: si legge la testata e ciò che serve, non tutto (§9.1). Sono loro, dopo qualche settimana, la voce più pesante.
4. **Disinstalla le skill che non usi.** Ogni skill installata costa la sua descrizione in ogni conversazione, anche quando non parte.
