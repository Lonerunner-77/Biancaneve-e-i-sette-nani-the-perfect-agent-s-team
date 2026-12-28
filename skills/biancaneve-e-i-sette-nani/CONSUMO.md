# Quanto consuma la skill

_Misure della versione 1.21.0 (28 dicembre 2026). I caratteri sono contati sui file; i token sono una
**stima** (in italiano circa un token ogni 3–3,5 caratteri), non una misura. Per la misura esatta: in
Claude Code il comando `/context`, prima e dopo «ATTIVA I nani»._

## In breve

| Quando | Cosa entra nel contesto | Token (stima) |
|---|---|---|
| La skill è installata ma non la usi | Solo la descrizione (954 caratteri) | 270–320 a conversazione |
| Dici «ATTIVA I nani» | `SKILL.md` (19.543 caratteri) | 5.600–6.500 |
| Prima volta in un progetto | + `regole/memoria.md` e il modello `CLAUDE-progetto-nani.md` | + 3.700–4.300 |
| Parte un nano (Claude Code, agenti veri) | La sua scheda, **nel contesto del nano**, non in quello principale | 1.700–4.200 per nano |
| In una chat senza agenti (claude.ai) | Le schede dei nani che BIANCANEVE interpreta | 1.700–4.200 per scheda |

Prima della 1.16.0 `SKILL.md` aveva 29.877 caratteri (8.500–10.000 token): ora il nucleo pesa circa un terzo in meno.

## La skill a strati

`SKILL.md` tiene solo il nucleo: avvio, ruoli, modalità, catena di controllo, fasce, regole di onestà,
mandato e referto. Il resto sta in file che si leggono **solo quando servono**:

| File | Caratteri | Token (stima) | Chi lo legge, e quando |
|---|---:|---:|---|
| `regole/skill-dei-nani.md` | 6.745 | 1.900–2.200 | EOLO ogni volta che gira; BIANCANEVE quando scrive un mandato |
| `regole/skill-eolo.md` | 5.389 | 1.500–1.800 | Solo EOLO, solo quando serve: skill fuori elenco e le loro condizioni |
| `regole/memoria.md` | 8.002 | 2.300–2.700 | BIANCANEVE la prima volta in un progetto e prima di un handoff |
| `regole/altri-usi.md` | 3.208 | 920–1.100 | Fuori dal codice, «nani in persona», progetto nuovo |
| `regole/di-guardia.md` | 7.003 | 2.000–2.300 | Solo nei giri «di guardia» |
| `regole/karpathy.md` | 2.479 | 710–830 | GONGOLO sempre; BIANCANEVE quando scrive un piano |
| `regole/scrittura-chiara.md` | 1.712 | 490–570 | DOTTO sempre |
| `regole/certezza.md` | 1.626 | 460–540 | Quando si dà il grado di certezza |
| `regole/cappelli/` (un file per nano) | 2.092–2.662 l'uno | 600–890 l'uno | Solo in modalità decisoria: ogni nano legge il suo |
| `modelli/` (mandato, referti, handoff) | 1.152–1.749 l'uno | 330–580 l'uno | Quando si scrive quel documento |

## Le schede dei nani

| Scheda | Caratteri | Token (stima) |
|---|---:|---:|
| BIANCANEVE | 8.203 | 2.300–2.700 |
| PISOLO | 8.339 | 2.400–2.800 |
| CUCCIOLO | 6.033 | 1.700–2.000 |
| GONGOLO | 6.733 | 1.900–2.200 |
| BRONTOLO | 7.856 | 2.200–2.600 |
| DOTTO | 9.722 | 2.800–3.200 |
| MAMMOLO | 10.907 | 3.100–3.600 |
| EOLO | 12.518 | 3.600–4.200 |

Con gli agenti veri (Claude Code) ogni scheda resta nel contesto del suo nano, più le skill precaricate
della scheda; nel contesto principale torna solo il referto.

## `nani-strumenti` (consigliata)

Non è precaricata. Quando un nano la apre entra `SKILL.md` (6.244 caratteri, 1.800–2.100 token), poi
**solo il file dello strumento** che serve: da 5.024 a 21.648 caratteri (1.400–7.200 token).

## Come spendere meno

1. **Lancia solo i nani che servono.** Ogni nano in più è una scheda in più, e un referto in più da leggere.
2. **Scegli la fascia giusta.** La fascia leggera fa meno controlli e meno referti; quella piena solo dove il danno lo giustifica.
3. **Dai i file della memoria letti a metà.** STATO, CRONOLOGIA e DECISIONI crescono: si legge la testata e ciò che serve, non tutto (§9.1). Sono loro, dopo qualche settimana, la voce più pesante.
4. **Disinstalla le skill che non usi.** Ogni skill installata costa la sua descrizione in ogni conversazione, anche quando non parte.
