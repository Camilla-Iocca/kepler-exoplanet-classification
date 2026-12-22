| Operazione | Decisione | Motivazione |
|---|---|---|
| Feature exclusion | 36 feature iniziali dopo le esclusioni | Eliminazione di identificatori, data leakage e colonne completamente vuote |
| Train-test split | 80% training, 20% test circa | Evitare che la stessa stella compaia in entrambi gli insiemi |
| Missing values | Median imputation | Preservare le osservazioni ed evitare possibili bias dovuti alla loro eliminazione |
| Outliers | Mantenimento | I valori estremi possono contenere informazioni utili alla classificazione |
| Log transformation | 5 feature | Riduzione della skewness |
| Feature scaling | StandardScaler | Rendere confrontabili le scale per i modelli sensibili alle distanze o alla scala |
| Mutual Information | Ranking delle feature | Valutare la relazione tra ciascuna feature e il target |
| Spearman correlation | Eliminazione di 4 feature | Rimozione delle informazioni perfettamente ridondanti |
| Feature selection | **32 feature** | Migliori risultati rispetto al sottoinsieme di 16 feature nella validazione del Decision Tree |