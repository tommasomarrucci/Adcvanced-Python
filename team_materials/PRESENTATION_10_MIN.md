# Speech di 10 minuti

Le slide sono in inglese, come nella versione da cinque minuti. Il copione è in italiano e compare anche nelle note del PowerPoint. I tempi includono le transizioni e circa 30 secondi di azioni al terminale durante la demo. Il testo è pensato per una prova ad alta voce di circa dieci minuti.

| Relatore | Slide | Tempo | Argomento |
|---|---|---|---|
| 1 | 1–2 | 0:00–1:35 | Problema e architettura |
| 2 | 3–4 | 1:35–3:25 | Integrità dei dati e generazione della domanda |
| 3 | 5–6 | 3:25–5:30 | Esempio numerico e vincolo di capacità |
| 4 | 7–8 | 5:30–7:55 | Demo e risultati |
| 5 | 9–10 | 7:55–10:00 | Analisi su più seed e conclusione |

## 1. Inventory and Profitability Simulator · 0:00–0:40

Immaginate un negozio che deve decidere ogni sera quanto riordinare. Con poca merce perde vendite. Con troppa merce paga più giacenza e occupa spazio che potrebbe usare per altri prodotti. Il nostro simulatore incrocia due politiche di riordino con due regole per assegnare lo spazio. Il negozio ha otto prodotti, parte con 270 unità e può contenerne al massimo 300. Per ciascuna delle quattro combinazioni misuriamo quanto guadagna il negozio dopo i costi e quanta domanda riesce a soddisfare.

## 2. Data, simulation and results · 0:40–1:35

I CSV contengono catalogo e vendite. Nel TOML cambiamo soglie e costi senza toccare il codice. SQLite conserva i dati e NumPy aggiorna lo stock di tutti i prodotti nello stesso giorno. Il ciclo sui giorni resta sequenziale, perché ogni mattina dipende dagli ordini della sera prima. La classe base contiene il controllo dello stock sotto 20 unità e il motore chiama sempre `order_quantities`. Per esempio, se a fine giornata restano 12 unità, fixed quantity ne richiede 40 e order up to ne richiede 48, cioè 60 meno 12. È l’unica decisione che cambia fra le sottoclassi. L’ordine richiesto passa poi al controllo di capacità.

## 3. Data validation and SQLite · 1:35–2:35

Prendiamo P002. Il 1° gennaio lo storico riporta 16 penne vendute. Per SQLite la chiave di quella riga è la coppia data e prodotto. Se un nuovo file porta quella quantità a 17, l’import si ferma prima di scrivere. Il report indica la coppia e le due quantità. Anche un giorno mancante blocca l’import. Un giorno senza vendite va registrato con uno zero, perché entra comunque nel denominatore della media. Per calcolare il fatturato, SQLite usa la chiave del prodotto per unire vendite e catalogo. Per quella riga moltiplica 16 unità per 80 centesimi. Il raggruppamento per categoria somma quei 12 euro e 80 al fatturato di Stationery.

## 4. Shared demand across scenarios · 2:35–3:25

P001 ha venduto 733 unità in 90 giorni, quindi stimiamo una media di circa 8,14 unità al giorno. La distribuzione di Poisson usa questa media per estrarre ogni volta un numero intero, che può essere più alto o più basso. NumPy costruisce una matrice di 60 giorni per otto prodotti. Ciascuna cella rappresenta la domanda prima di sapere quanto stock sarà disponibile. Lo stesso valore va a tutte e quattro le configurazioni. Se due scenari registrano un numero diverso di vendite per quella cella, possiamo attribuire la differenza allo stock prodotto dalle loro decisioni precedenti.

## 5. Four days of stock and orders · 3:25–4:35

Questa tabella riprende un test calcolato a mano. C’è un prodotto, partiamo da cinque pezzi, la soglia è tre e, ogni volta che scendiamo sotto soglia, ordiniamo quattro. Il primo giorno arrivano tre richieste: vendiamo tre pezzi, ne restano due e ne ordiniamo quattro. Il secondo giorno i quattro arrivano al mattino, perciò partiamo da sei. Dopo le vendite restiamo esattamente a tre, quindi la condizione stretta sotto soglia lascia l’ordine a zero. Il terzo giorno chiedono cinque pezzi: ne abbiamo tre, vendiamo tre e perdiamo due vendite. A fine simulazione abbiamo venduto nove unità, per 18 euro di ricavi e 9 euro di costo del venduto. Sottraendo 90 centesimi di giacenza e due euro di ordini, rimangono 6 euro e 10. Il test controlla ogni passaggio, compreso l’arrivo degli ordini il giorno dopo.

## 6. Orders under the 300-unit limit · 4:35–5:30

Al giorno uno della demo, con fixed quantity, quattro prodotti scendono sotto soglia e chiedono 40 unità ciascuno. A fine giornata sono rimaste 222 unità in magazzino. Dei 160 pezzi richiesti, quindi, ne possono entrare solo 78. Con priorità per ID, P005 riceve tutti i suoi 40 pezzi e P006 i 38 rimanenti. Con priorità per margine, i primi 40 vanno a P008, che ha un margine unitario di sei euro, e 38 vanno ancora a P006. Partiamo dalla stessa giacenza e usiamo tutti i posti in entrambi i casi. Cambia quale prodotto avrà merce disponibile la mattina successiva. Un ordine parziale paga lo stesso costo fisso di un ordine intero.

## 7. CLI demo and outputs · 5:30–6:55

*[Demo. Esegui import due volte, summary e run. Dopo run, mostra la prima riga di daily_simulation.csv.]*

Parto da un database vuoto. Il primo import aggiunge 720 righe e il secondo zero. Dopo il riepilogo storico lancio run e apro la prima riga di daily simulation. È P001, giorno uno, con fixed quantity e priorità per ID. Parte con 40 pezzi, ne vende nove e chiude a 31. Il costo di giacenza è due centesimi per ciascuna delle 31 unità, quindi 62 centesimi. Da 22 euro e 50 di ricavi sottraiamo 10 euro e 80 di costo del venduto e la giacenza. Rimangono 11 euro e 8 centesimi. Il risultato operativo del negozio somma valori come questo per tutti i prodotti e i giorni della stessa simulazione.

## 8. Operating profit by scenario · 6:55–7:55

Con priorità per ID, order up to guadagna 4 euro e 52 in più di fixed quantity, pur perdendo sei vendite in più. Il conto si ricostruisce in tre voci. Risparmia 15 euro sugli ordini, spende 6 euro e 58 in più in giacenza e realizza 3 euro e 90 in meno di margine lordo. L’effetto della regola di allocazione è più grande. Per order up to, passando dall’ID al margine, le unità perse salgono da 15 a 171. Da solo, P003 passa da zero a 115 unità perse. P008, che con la regola per margine ha priorità, soddisfa tutte le sue 32 richieste con entrambe le regole.

## 9. Results across 100 seeds · 7:55–9:05

Abbiamo cambiato il seed cento volte, mantenendo fissi catalogo, costi e capacità. La priorità per ID ha ottenuto un risultato operativo superiore a quella per margine in tutti i confronti, con entrambe le politiche. Con la priorità per ID, invece, fixed quantity vince 51 volte, order up to 48 e una volta pareggiano. Conta anche di quanto cambia il risultato. Nelle 100 simulazioni il divario fra le due politiche va da un vantaggio di 45 euro e 44 per fixed quantity a un vantaggio di 29 euro e 12 per order up to. Per questo catalogo darei più peso alla scelta della regola di allocazione. Per scegliere la politica valuterei insieme il risultato operativo e le vendite perse.

## 10. Limits of the model · 9:05–10:00

Il primo limite è nello storico. Se il negozio esaurisce un prodotto a metà giornata, le vendite di quel giorno misurano soltanto ciò che ha potuto servire. La media sottostima così la domanda. Registrare i giorni di stockout ci permetterebbe di identificare quelle osservazioni. Il secondo limite è una sola media per prodotto, anche nei giorni della settimana con volumi diversi. Come verifica successiva, confronterei le due regole a 270, 300 e 350 unità di capacità, mantenendo la stessa domanda in ciascun confronto. Se a 350 unità il limite interviene di rado, mi aspetto che cambi meno l’ordine assegnato ai singoli prodotti. Questo ci direbbe quanto valore aggiunge la graduatoria quando lo spazio è scarso. Grazie.

## Preparazione della demo

Esegui i comandi dalla cartella [submission](../submission/), con l’ambiente Python attivo. Prepara una copia temporanea del campione, così puoi provare la presentazione con un database vuoto ogni volta.

```sh
DEMO_DIR=$(mktemp -d)
cp -R inventory_student_sample_files/config inventory_student_sample_files/data "$DEMO_DIR/"
CONFIG="$DEMO_DIR/config/storage.toml"
```

Poi, durante la slide 7:

```sh
python -m inventory_simulator --config "$CONFIG" import
python -m inventory_simulator --config "$CONFIG" import
python -m inventory_simulator --config "$CONFIG" summary
python -m inventory_simulator --config "$CONFIG" run
```

Mostra la prima riga con `head -n 2 "$DEMO_DIR/results/storage/daily_simulation.csv"` oppure apri lo stesso file in un foglio di calcolo. Se il tempo è stretto, usa il [CSV giornaliero già salvato](../submission/inventory_student_sample_files/results/storage/daily_simulation.csv). Il primo import deve mostrare 720 righe nuove, il secondo zero.

## Riproduzione del confronto su 100 seed

Dalla cartella `submission/`:

```sh
python - <<'PY'
from contextlib import closing
from pathlib import Path
from tempfile import TemporaryDirectory

from inventory_simulator import database, workflow
from inventory_simulator.config import load_config
from inventory_simulator.simulation import StorageLimit, generate_demand, simulate

config = Path("inventory_student_sample_files/config/storage.toml")
with TemporaryDirectory() as folder:
    settings = load_config(config)._replace(
        database_path=Path(folder) / "inventory.sqlite",
        output_dir=Path(folder) / "results",
    )
    with closing(database.connect(settings.database_path)) as connection:
        workflow.import_inputs(connection, settings)
        catalogue = workflow.load_catalogue(connection)

id_rule = "product_id_ascending"
margin_rule = "unit_margin_descending"
rule_wins = {policy.name: 0 for policy in settings.policies}
policy_wins = {policy.name: 0 for policy in settings.policies}
ties = 0
profit_gaps = []

for seed in range(100):
    demand = generate_demand(catalogue.mean_demand, settings.days, seed)
    scores = {}
    for policy in settings.policies:
        for rule in settings.allocation_rules:
            result = simulate(
                catalogue, demand, policy, settings.holding_cost_cents,
                settings.order_cost_cents, StorageLimit(settings.storage_capacity, rule),
            )
            scores[policy.name, rule] = result.total_operating_result_cents()
        if scores[policy.name, id_rule] > scores[policy.name, margin_rule]:
            rule_wins[policy.name] += 1

    fixed = scores["fixed_quantity", id_rule]
    upto = scores["order_up_to", id_rule]
    profit_gaps.append(upto - fixed)
    if fixed > upto:
        policy_wins["fixed_quantity"] += 1
    elif upto > fixed:
        policy_wins["order_up_to"] += 1
    else:
        ties += 1

print("ID rule wins:", rule_wins)
print("Policy wins under the ID rule:", policy_wins, "| ties:", ties)
print("Order up to minus fixed quantity, in cents:", min(profit_gaps), max(profit_gaps))
PY
```
