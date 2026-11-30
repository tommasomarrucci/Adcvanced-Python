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

Il progetto parte da due CSV e un file TOML. I CSV contengono il catalogo e le vendite giorno per giorno. Il TOML specifica percorsi, seed, orizzonte, soglie, costi e capacità. La validazione separa i record utilizzabili dagli errori. SQLite conserva i dati e calcola lo storico, mentre NumPy genera la domanda e aggiorna lo stock dei prodotti. Una classe base contiene il controllo della soglia. Le due sottoclassi rispondono alla stessa domanda del motore: quante unità richiedere dato lo stock di fine giornata? Sotto 20 unità, la prima chiede sempre 40 pezzi, la seconda chiede quanto manca per arrivare a 60. Il motore usa la stessa sequenza giornaliera per entrambe. I risultati tornano in SQLite e da lì vengono aggregati ed esportati.

## 3. Data validation and SQLite · 1:35–2:35

Prendiamo la vendita del 1° gennaio per il prodotto P001. Nel database la chiave è la coppia data e prodotto. La validazione controlla che il prodotto esista, che la quantità sia un intero non negativo e che quella coppia compaia una sola volta. Ogni prodotto deve coprire la stessa finestra, con una riga esplicita anche nei giorni a zero. Se la riga manca, il programma produce un report di errore e interrompe l’import. Dentro una transazione confrontiamo le quantità del file con quelle già salvate. La stessa vendita viene saltata. Una quantità diversa per la stessa coppia blocca l’import. Per lo storico, una query unisce vendite e catalogo, moltiplica le unità per il prezzo e somma per categoria. Questo è il passaggio dal CSV a un risultato verificabile.

## 4. Shared demand across scenarios · 2:35–3:25

Per la domanda futura prendiamo la media storica giornaliera di ciascun prodotto. Per P001 abbiamo 733 unità vendute in 90 giorni, quindi una media di circa 8,14. La distribuzione di Poisson genera conteggi interi attorno a quella media. Con il seed 2026 NumPy costruisce una matrice con 60 righe, una per giorno, e otto colonne, una per prodotto. Generiamo questa matrice una sola volta. Il giorno 12, per esempio, ciascuna politica vede esattamente la stessa domanda di P001. Questo rende leggibili le differenze di stock, vendite e costi. Le ipotesi sono medie costanti, domande indipendenti e vendite storiche rappresentative della domanda.

## 5. Four days of stock and orders · 3:25–4:35

Questa tabella riprende un test calcolato a mano. C’è un prodotto, partiamo da cinque pezzi, la soglia è tre e, ogni volta che scendiamo sotto soglia, ordiniamo quattro. Il primo giorno arrivano tre richieste: vendiamo tre pezzi, ne restano due e ne ordiniamo quattro. Il secondo giorno i quattro arrivano al mattino, perciò partiamo da sei. Dopo le vendite restiamo esattamente a tre, quindi la condizione stretta sotto soglia lascia l’ordine a zero. Il terzo giorno chiedono cinque pezzi: ne abbiamo tre, vendiamo tre e perdiamo due vendite. A fine simulazione abbiamo venduto nove unità, per 18 euro di ricavi e 9 euro di costo del venduto. Sottraendo 90 centesimi di giacenza e due euro di ordini, rimangono 6 euro e 10. Il test controlla ogni passaggio, compreso l’arrivo degli ordini il giorno dopo.

## 6. Orders under the 300-unit limit · 4:35–5:30

Quando più prodotti sono sotto soglia, gli ordini richiesti possono superare lo spazio disponibile. Supponiamo che a fine giornata ci siano 240 unità a scaffale. Restano 60 posti e, con la politica a quantità fissa, due prodotti chiedono 40 pezzi ciascuno. Serviamo il primo in graduatoria con 40 e il secondo con 20. Domattina iniziamo con 300 unità. Le due graduatorie sono ID crescente e margine unitario decrescente, con l’ID come spareggio. Per esempio, P003 ha un margine di 40 centesimi, P008 di sei euro. Con la priorità per margine P008 passa davanti. Anche un ordine parziale ha un costo fisso. Gli ordini dell’ultima sera risultano già addebitati e ancora in arrivo.

## 7. CLI demo and outputs · 5:30–6:55

*[Demo. Usa il terminale già aperto. Esegui import due volte, summary e run. Mostra poi il CSV di confronto già aperto.]*

La configurazione della demo è quella storage. Parto da un database vuoto. Il primo import legge otto prodotti e registra 720 vendite giornaliere. Ripeto lo stesso comando: ora le 720 righe risultano già presenti. Poi il comando summary interroga lo storico. Possiamo vedere, per esempio, che Stationery totalizza 3.452 euro e 50. Con run il programma riparte dalla validazione e produce le quattro simulazioni. Nel terminale vediamo subito risultato operativo e unità perse. Nel CSV delle policy troviamo anche tasso di servizio, giacenza finale e ordini in arrivo. Il CSV giornaliero ha 1.920 righe, una per ciascuna combinazione di scenario, giorno e prodotto. Per risalire a un risultato aggregato possiamo partire da una riga di quel file.

## 8. Operating profit by scenario · 6:55–7:55

Tutti gli scenari della demo ricevono le stesse 2.655 unità di domanda. Con priorità per ID, order up to raggiunge 2.775 euro e perde 15 unità. Fixed quantity arriva a 2.770 euro e 48 e ne perde nove. Il vantaggio di 4 euro e 52 viene dal risparmio di 15 euro sui costi d’ordine, ridotto dal maggior costo di giacenza e dal margine lordo inferiore. Nello stesso esperimento la priorità per margine peggiora entrambe le politiche. In order up to si passa da 15 a 171 unità perse. Il prodotto P003 ne spiega 115: il suo margine basso lo fa aspettare fino alla fine della graduatoria. Questo collega il risultato del negozio alla scelta che facciamo su ogni singolo ordine.

## 9. Results across 100 seeds · 7:55–9:05

Abbiamo ripetuto il confronto sui seed da zero a 99, lasciando fissi il catalogo, l’orizzonte, i costi e la capacità. Per ogni seed abbiamo rigenerato la domanda una sola volta e l’abbiamo condivisa tra gli scenari, come nella demo. La priorità per ID ha dato un risultato operativo più alto di quella per margine in tutti i 100 confronti per fixed quantity e in tutti i 100 per order up to. Tra le due politiche con priorità per ID, fixed quantity vince 51 volte, order up to 48 e una volta pareggiano. Questo spiega come leggere il vantaggio di 4 euro e 52 del seed 2026. Nei nostri dati, la preferenza per una regola di allocazione è stabile tra le simulazioni. Il risultato tra le due politiche è molto più sensibile alla domanda generata. L’esperimento varia la casualità all’interno dello stesso modello.

## 10. Limits of the model · 9:05–10:00

Il modello assume che lo storico rappresenti la domanda: se il negozio avesse avuto stockout, le medie sarebbero distorte verso il basso. La Poisson indipendente a media costante semplifica il confronto, ma perde stagionalità, picchi settimanali e legami tra prodotti. Inoltre, i prezzi, i costi e il tempo di consegna restano fissi. Per verificare quanto il risultato regga, il passo successivo è usare periodi storici diversi e variare la capacità, oltre ai seed. Per questo catalogo possiamo difendere la priorità per ID tra le due regole testate. La scelta fra le due politiche richiede di esplicitare il peso che il negozio dà al servizio e al risultato operativo. Il valore del progetto è poter ricostruire quella scelta, dalle vendite storiche fino al singolo ordine. Grazie.

## Preparazione della demo

Esegui i comandi dalla radice del repository, con l’ambiente Python attivo. Prepara una copia temporanea del campione, così puoi provare la presentazione con un database vuoto ogni volta.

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

Apri `$DEMO_DIR/results/storage/policy_comparison.csv` dopo il comando `run`. Se il tempo della demo è stretto, mostra i [risultati già salvati](inventory_student_sample_files/results/storage/policy_comparison.csv). Il primo import deve mostrare 720 righe nuove, il secondo zero.

## Riproduzione del confronto su 100 seed

Dalla radice del repository:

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
    if fixed > upto:
        policy_wins["fixed_quantity"] += 1
    elif upto > fixed:
        policy_wins["order_up_to"] += 1
    else:
        ties += 1

print("ID rule wins:", rule_wins)
print("Policy wins under the ID rule:", policy_wins, "| ties:", ties)
PY
```
