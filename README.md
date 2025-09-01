# Analisi performance e salari dei giocatori NBA (2017-2018)

Questo progetto analizza la relazione tra **performance statistiche** e **salari dei giocatori NBA** durante la stagione 2017-2018.  
L’analisi è stata sviluppata come progetto universitario da **Giulia de Innocentiis** e **Tommaso Pozzi**.

## 📊 Dataset
Sono stati utilizzati due dataset (fonte Kaggle):
- [NBA Season 2017-18 Salary](https://www.kaggle.com/code/koki25ando/nba-salary-prediction-using-multiple-regression/input?select=NBA_season1718_salary.csv)  
- [NBA Season 2017-18 Player Stats](https://www.kaggle.com/code/koki25ando/nba-salary-prediction-using-multiple-regression/input?select=Seasons_Stats.csv)  

I dataset sono stati uniti tramite il nome univoco del giocatore e ripuliti da valori mancanti.  
Successivamente è stata effettuata una **selezione di variabili tramite PCA**, mantenendo le più rilevanti.

## 🔍 Metodologia
Il progetto si articola in tre fasi principali:

1. **Model-based Clustering**  
   - Identificazione di possibili gruppi di giocatori utilizzando misture gaussiane.  
   - Confronto tra modelli (BIC e ICL).  
   - Interpretazione dei cluster in base a età, rimbalzi, percentuali di tiro e partite giocate.

2. **Model-based Classification**  
   - Suddivisione dei giocatori in tre classi salariali: **Low**, **Medium**, **High**.  
   - Stima di modelli EDDA e confronto tramite Cross Validation, BIC e Classification Error Rate.  
   - Valutazione predittiva su **training/test set** con accuracy ≈ **87%**.

3. **Mixture of Experts Model (MoE)**  
   - Utilizzo di covariate (selezionate con PCA) per spiegare la variabile **salary** (trasformata log).  
   - Identificazione di 3 cluster salariali distinti (top player, giocatori medi, riserve).  

## 📈 Risultati principali
- Il salario dei giocatori è **strettamente legato alla performance**.  
- Sono stati individuati **cluster ben definiti**:  
  - **Giovani emergenti** (salario basso, poche partite giocate).  
  - **Giocatori medi** (salario medio, statistiche intermedie).  
  - **Top player** (salario alto, ottime performance: es. LeBron James, Stephen Curry).  
- I modelli utilizzati mostrano una **buona capacità predittiva** nonostante l’inevitabile presenza di variabili latenti (infortuni, fattori psicologici, ecc.).

## 🛠️ Tecnologie e librerie
- **R** (analisi statistica e modelli)  
- **Plotly** per la visualizzazione interattiva  
- Metodi: PCA, Model-based Clustering, EDDA, Mixture of Experts  

## 📂 Struttura del progetto
- `report.pdf` → Relazione completa con introduzione, analisi, risultati e conclusioni.  
- `data/` → Dataset originali (non inclusi per dimensioni, scaricabili da Kaggle).  
- `scripts/` → Script in R per riprodurre l’analisi.  

## 👥 Autori
- Giulia de Innocentiis (Matricola 865084)  
- Tommaso Pozzi (Matricola 864654)  

## 📜 Licenza
Questo progetto è a scopo puramente **didattico e accademico**.  
I dataset appartengono a **Kaggle** e alla **NBA**.
