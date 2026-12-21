Il dataset contiene informazioni riguardo oggetti e/o segnali che mostrano caratteristiche compatibili con il transito di un pianeta davanti ad una stella. Questo passaggio provocare una temporanea diminuzione della luminosità osservata, e insieme alle stime sul periodo orbitale, la durata del transito e il raggio dell'ipotetico pianeta.

Non tutti i segnali sono causati da pianeti, alcuni possono dipendere da stelle binarie, contaminazioni o problemi strumentali. L'obbiettivo del modello è quello di imparare a distinguere i segnali dei candidati da quelli classificati come falsi positivi. 

del dataset sono presenti 50 colonne, tra cui molti identificatori, etichette o incertezze associate alla stessa misurazione: 
- rowid: numero identificativo della riga 
- kepid: identificativo della stella osservata 
- kepoi_name: codice dell'oggetto d'interesse 
- kepler_name: nome ufficiale assegnato a un pianeta
- koi_disposition: classificazione (CONFIRMED, CANDIDATE, FALSE POSITIVE) --> Classificazione riportata dall'Exoplanet Archive che non verrà inclusa nelle features da prendere in considerazione 
- koi_pdisposition: classificazione della pipeline (VARIABLE TARGET) --> Classificazione basata sui dati Kepler e sul processo di valutazione dei KOI. questa è quella che useremo per addestrare il modello 
- koi_score: punteggio di affidabilità della classificazione 


i falsi positivi vengono segnalati con 4 variabili binarie:
- koi_fpflag_nt: il segnale non compatibile con un vero transito planetario 
- koi_fpflag_ss: il segnale siggerisce un'eclissi stellare 
- koi_fpflag_co: il segnale sembra provenire da una stella vicina invece che dalla stella osservata
- koi_fpflag_ec: il segnale coincide temporalmente con quello di un'altra sorgente e può indicare contaminazione 

le variabili più interessanti per il progetto sono: 
- koi_period: tempo tra due transiti, quindi descrive la periodicità del segnale 
- koi_time0bk: istante del transito 
- koi_impact: geometria del transito (distanza tra il centro del pianeta e stella durante il transito)
- koi_duration: durata transito (ha un impatto sulla geometria e le forme)
- koi_depth: diminuzione della luminosità stellare durante il transito (intensità del segnale)
- koi_prad: raggio stimato del pianeta (valori grandi suggeriscono eventi non planetari)
- koi_teq: temperatura di equilibrio stimata 
- koi_insol: energia ricevuta dalla stella rispetto a quella ricevuta dalla terra dal sole 

per ogni dato sopra ci sono anche le variabili di incertezza (superiore e inferiore) 

informazioni sul segnale vengono date da:
- koi_model_snr: intensità del segnale rispetto al rumore 
- koi_tce_plnt_num: numero progressivo del segnale rilevato dal sistema 
- koi_tce_delivname: identificativo della verisone 

le indicazioni della posizione e della luminosità abbiamo:
- ra: ascensione retta della stella 
- dec: declinazione della stella 
- koi_kepmag: magnitudine apparente nella banda kepler (luminosità della stella, dove un valore basso indica una sorgente più luminosa)