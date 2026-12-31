# BetFlow: analisi di Satoshi Dice, un servizio di betting su Bitcoin

Relazione tecnica e Notebook Jupyter autosufficiente per l'esame di **Laboratorio di Web Scraping** (A.A. 2025/2026), Prof. Laura Ricci — Dipartimento di Informatica, Università di Pisa.

- **Autore**: Biagio Montelisciani — Matricola `676722`
- **Documenti principali**:
  - `BetFlow_SatoshiDice.ipynb`: Notebook Jupyter eseguito e completamente autosufficiente (include l'intera pipeline ETL, le analisi statistiche, il grafo NetworkX e lo scraper Selenium 4) con relazione integrata in italiano e grafici inline.
  - `BetFlow_SatoshiDice.pdf`: Esportazione integrale in formato PDF A4 compilata tramite XeLaTeX (Inter + Latin Modern Math + Consolas).

---

## Contenuto dell'archivio

```text
.
├── BetFlow_SatoshiDice.ipynb          # Notebook principale eseguito e autosufficiente
├── BetFlow_SatoshiDice.pdf            # Relazione completa esportata in PDF A4 (XeLaTeX)
├── README.md                          # Istruzioni di configurazione e riproducibilità
├── requirements.txt                   # Dipendenze Python del progetto (Python 3.12)
└── data/
    ├── raw/
    │   └── satoshiDiceInfos.tsv       # Catalogo dei 27 indirizzi vanity 1dice (3 KB)
    └── processed/
        ├── etl_benchmark.json         # Metriche benchmark lettura naive vs ottimizzata
        ├── data_quality.json          # Report Data Quality, regex, outer merge e BIP-30
        ├── chains_top20.json          # Sequenze txId e indirizzi delle Top 20 catene
        ├── wallet_cache.json          # Cache incrementale Selenium (3.253 indirizzi, TOP_H = 10)
        └── walletexplorer_robots.json # Verifica preliminare di robots.txt
```

*(I quattro CSV grezzi della blockchain da 1,72 GB e i file `.pkl` intermedi in `data/processed/` sono esclusi dall'archivio di consegna per mantenerne contenuta la dimensione; la procedura completa per rigenerarli direttamente dal Notebook è descritta di seguito.)*

---

## Istruzioni di riproducibilità

### 1. Configurazione dell'ambiente Python
```bash
python3.12 -m venv .venv
.venv/bin/pip install --upgrade pip
.venv/bin/pip install -r requirements.txt
.venv/bin/python -m ipykernel install --user --name betflow --display-name "Python (BetFlow)"
```

### 2. Esecuzione da zero sui CSV grezzi (tutto dal Notebook)
1. Posizionare i quattro file CSV della blockchain (`transactions.csv`, `inputs.csv`, `outputs.csv`, e `mapping.csv` oppure `mapAddr2Ids8708820.csv`) in `data/raw/` accanto a `satoshiDiceInfos.tsv`.
2. Aprire `BetFlow_SatoshiDice.ipynb` con il kernel **Python (BetFlow)** ed eseguire tutte le celle (**Run All**) senza dover modificare alcun flag (oppure da terminale):
   ```bash
   .venv/bin/jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=600 BetFlow_SatoshiDice.ipynb
   ```
   In assenza dei quattro dataset `.pkl` in `data/processed/`, il Notebook avvia **automaticamente** l'intera pipeline ETL (`load_bitcoin_csvs`, `build_tx_and_bets`, `match_payout_utxos`, `classify_bet_payouts`, `select_simple_bet_txs`, `build_simple_bets`) e li salva come cache locale. Nelle esecuzioni successive i `.pkl` vengono riutilizzati direttamente in meno di un secondo; impostare `RUN_FULL_ETL = True` solo per forzarne la rigenerazione.

### 3. Estensione dell'acquisizione su WalletExplorer (oltre `TOP_H = 10`)
La cache incrementale `data/processed/wallet_cache.json` contiene già tutti i **3.253 indirizzi unici** delle prime `TOP_H = 10` catene (`C000001`–`C000010`, 100% risolti). Per estendere ulteriormente l'analisi (es. `TOP_H = 20`) sfruttando il ripristino incrementale automatico, aggiornare `TOP_H = 20` e impostare `RUN_LIVE_SCRAPING = True` nella cella di configurazione del Notebook prima di rieseguirlo.
