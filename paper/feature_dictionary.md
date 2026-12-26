Il dataset raccoglie informazioni su oggetti e segnali con caratteristiche compatibili con il transito di un pianeta davanti a una stella, un passaggio che provoca una temporanea diminuzione della luminosità osservata. Le misurazioni permettono di stimare proprietà come il periodo orbitale, la durata del transito e il raggio dell'ipotetico pianeta, ma non tutti i segnali sono effettivamente causati da pianeti: alcuni possono dipendere da stelle binarie, dalla luce di altre sorgenti o da problemi strumentali. L'obiettivo del modello è quindi imparare a distinguere i segnali classificati come candidati da quelli classificati come falsi positivi.

Nel dataset sono presenti 50 colonne, che comprendono identificatori, classificazioni, misurazioni e relative incertezze; le principali variabili descritte di seguito sono raggruppate in base al tipo di informazione che forniscono.

**Identificatori e classificazioni**

Queste colonne permettono di riconoscere la stella e l'oggetto osservato, oltre a riportare le classificazioni già disponibili. Per il progetto, `koi_pdisposition` è la variabile obiettivo da prevedere, mentre `koi_disposition` non viene utilizzata come variabile di ingresso del modello.

| Variabile | Significato |
| --- | --- |
| `rowid` | Numero identificativo della riga |
| `kepid` | Identificativo della stella osservata |
| `kepoi_name` | Codice dell'oggetto di interesse Kepler, indicato anche come KOI |
| `kepler_name` | Nome ufficiale assegnato al pianeta |
| `koi_disposition` | Classificazione riportata dall'Exoplanet Archive, con le categorie `CONFIRMED`, `CANDIDATE` e `FALSE POSITIVE` presenti nel dataset |
| `koi_pdisposition` | Classificazione basata sui dati Kepler e sulla valutazione dei KOI, utilizzata come variabile obiettivo per distinguere `CANDIDATE` e `FALSE POSITIVE` |
| `koi_score` | Punteggio associato alla classificazione, che esprime il grado di fiducia nell'assegnazione della categoria `CANDIDATE` |

**Indicatori di possibile falso positivo**

Quattro variabili binarie segnalano caratteristiche che possono indicare un falso positivo, descrivendo il tipo di anomalia osservata nel segnale.

| Variabile | Significato |
| --- | --- |
| `koi_fpflag_nt` | Il segnale non è compatibile con un transito planetario |
| `koi_fpflag_ss` | Il segnale suggerisce un'eclissi stellare |
| `koi_fpflag_co` | Il segnale sembra provenire da una stella vicina anziché da quella osservata |
| `koi_fpflag_ec` | Il periodo e l'istante del transito corrispondono a quelli di un'altra sorgente, suggerendo una possibile contaminazione |

**Proprietà del transito e dell'ipotetico pianeta**

Queste variabili descrivono il transito e alcune proprietà stimate dell'oggetto che potrebbe averlo prodotto, fornendo informazioni utili per confrontare candidati e falsi positivi.

| Variabile | Significato |
| --- | --- |
| `koi_period` | Tempo tra due transiti consecutivi, che descrive la periodicità del segnale |
| `koi_time0bk` | Istante di riferimento del transito |
| `koi_impact` | Distanza apparente tra il centro del pianeta e quello della stella al centro del transito, espressa rispetto al raggio stellare |
| `koi_duration` | Durata del transito, legata alla geometria del passaggio davanti alla stella |
| `koi_depth` | Diminuzione relativa della luminosità stellare durante il transito, che descrive la profondità del segnale |
| `koi_prad` | Raggio stimato del pianeta; valori molto grandi possono suggerire un evento non planetario, ma non bastano da soli a classificarlo |
| `koi_teq` | Temperatura di equilibrio stimata dell'ipotetico pianeta |
| `koi_insol` | Flusso di energia ricevuto dalla stella, rispetto a quello che la Terra riceve dal Sole |

A queste misurazioni sono associate anche colonne che riportano le incertezze superiori e inferiori, riconoscibili rispettivamente dai suffissi `_err1` e `_err2`, anche se i relativi valori non sono sempre disponibili.

**Informazioni sul segnale e sulla sua rilevazione**

Altre variabili descrivono quanto il segnale si distingue dal rumore e permettono di collegarlo alla rilevazione e alla versione del catalogo di provenienza.

| Variabile | Significato |
| --- | --- |
| `koi_model_snr` | Rapporto tra il segnale del transito e il rumore |
| `koi_tce_plnt_num` | Numero progressivo del segnale rilevato per la stella |
| `koi_tce_delivname` | Identificativo della versione del catalogo di rilevazioni associata al segnale |

**Posizione e luminosità apparente della stella**

Le coordinate individuano la posizione della stella nel cielo, mentre la magnitudine descrive quanto appare luminosa nella banda osservata da Kepler.

| Variabile | Significato |
| --- | --- |
| `ra` | Ascensione retta della stella |
| `dec` | Declinazione della stella |
| `koi_kepmag` | Magnitudine apparente nella banda Kepler: un valore più basso indica una sorgente apparentemente più luminosa |
