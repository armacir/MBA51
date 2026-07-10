# Feedback sulla simulazione – ExerciseMinder STARCHER

## Valutazione complessiva
La cartella contiene screenshot che coprono tutti e 9 gli anni di gioco, sia le schermate decisionali (campagne, budget, allocazione canali, risultati) sia le dashboard riepilogative finali (customer acquisition/retention, CLV, ROMI, revenue). A differenza di quanto tipicamente previsto dalle teaching notes, anche l'Anno 1 presenta scelte attive (due campagne, budget totale $10M, allocazione uniforme 20% su tutti i canali), non un semplice anno di baseline. Il percorso mostra un andamento altalenante: buoni risultati negli Anni 1-3, un deterioramento marcato negli Anni 4-5 e 7 (ROMI sotto 1, in un caso 0.72), seguito da un recupero negli Anni 8-9. Il risultato finale è una crescita clienti di circa il 186% (da 2.000.000 a 5.712.021) con un ROMI medio di 1.4:1, sotto la soglia minima di 2.5 indicata come obiettivo e anche sotto la soglia "realistica con impegno" di 1.5 citata nelle teaching notes. Il dato più rilevante dal punto di vista metodologico è che nella cartella compare un solo screenshot relativo allo strumento di regressione, con slider ai valori minimi/di default e un modello secondario non selezionato ("select"); non è presente alcuno screenshot di A/B testing.

## Analisi anno per anno
### Anno 1
- Due campagne (New Member Price Discount, Remarketing to Website Visitors), $10M totali, allocazione uniforme 20% su tutti i canali per entrambe.
- Risultati: 454.534 nuovi clienti, 83.267 uscenti, ROMI 1.42, revenue $132,2M.
- L'allocazione uniforme è comprensibile in assenza di dati storici; nessuna evidenza di analisi a supporto, coerente con l'assenza di dati pregressi.

### Anno 2
- Confermata New Member Price Discount (vincitrice attesa da TN) con budget ridotto a $5M; aggiunte Bike to Work e Promote Social Media Features, entrambe indicate dalle teaching notes come opzioni più deboli.
- Risultati: nuovi clienti 488.242 (+7%), uscenti 96.495, ROMI 1.51 (in miglioramento).
- Coerente in parte con le TN: mantenuta l'opzione vincente, ma il budget è stato diluito su due campagne deboli invece di rinforzare quella forte.

### Anno 3
- Scelte: Message Customers with Tips and Ideas, New Member Price Discount, 10.000 Steps per Day Challenge; evitata correttamente "Emphasize Benefits of Healthy Lifestyle" (dud secondo le TN).
- Risultati: nuovi clienti 501.556, uscenti in calo a 86.344, ROMI 1.54 (miglior anno fino a quel punto).
- Buona coerenza con le teaching notes: la combinazione scelta è tra quelle indicate come efficaci per acquisizione e retention in questo biennio.

### Anno 4
- Mantenute Message Customers with Tips e 10.000 Steps, ma introdotta "Emphasize Benefits of Healthy Lifestyle", esplicitamente indicata dalle TN come campagna poco efficace ("dud") per gli Anni 3-4.
- Risultati: nuovi clienti in calo (460.484), uscenti in aumento (99.320), ROMI in caduta a 1.06.
- Il peggioramento è coerente con l'introduzione della campagna debole; non risulta alcuna analisi (regressione) che avrebbe potuto segnalare il rischio prima della decisione.

### Anno 5
- Scelte: Features Appealing to Fitness-oriented Customers, It's Easy to Get Started, Reach Out to Non-Exercisers; non selezionata "Sign up a Friend", indicata dalle TN come la migliore opzione per gli Anni 5-6.
- Risultati: clienti uscenti quasi raddoppiati (140.931 da 99.320), ROMI sceso a 0.72, il valore più basso dell'intero percorso.
- Scostamento significativo dalle indicazioni delle teaching notes nell'anno in cui il ritorno è risultato peggiore; nessuna evidenza di analisi predittiva a supporto della scelta.

### Anno 6
- Introdotta "Sign up a Friend" (con un anno di ritardo rispetto all'indicazione delle TN), insieme a Features Appealing to Fitness-oriented Customers e It's Easy to Get Started.
- Risultati: nuovi clienti in forte ripresa (544.580, il valore più alto tra gli Anni 1-8), uscenti ancora elevati (135.063), ROMI risalito a 1.32.
- Recupero parziale coerente con l'adozione tardiva della campagna raccomandata; la retention resta debole, segnale non colto in modo esplicito dallo studente.

### Anno 7
- Con l'ingresso del competitor SmartFit, scelte Expand to Canadian Market (indicata dalle TN come inefficace) e Sign up a Friend con budget quasi interamente su TV/Facebook (75%/25%), nessuna quota su email o search; non scelta "Support your Local Park", la migliore opzione retention-oriented per questo anno secondo le TN.
- Risultati: nuovi clienti in calo (476.708), ROMI sceso a 0.78.
- Decisione poco allineata con il principio delle TN secondo cui, dall'Anno 7, il focus dovrebbe spostarsi verso la retention (soprattutto email); qui il budget resta sbilanciato su top-of-funnel.

### Anno 8
- Scelte: Goals with Friends (indicata dalle TN come la campagna a maggior impatto dell'anno) affiancata da Fashionwear, esplicitamente segnalata come inefficace.
- Risultati: nuovi clienti in ripresa (568.307), uscenti in calo (100.411), ROMI in ripresa a 1.44.
- Miglioramento coerente con l'adozione della campagna raccomandata; metà del budget resta però su una campagna nota come poco efficace.

### Anno 9
- Scelte: Loyalty Points for Usage e Fitness and Diet Recommendations, entrambe indicate dalle TN come le migliori opzioni dell'anno (efficaci se la CLV è già buona); allocazione spostata su email/branded/unbranded, azzerando la TV.
- Risultati: miglior anno del gioco, nuovi clienti 722.203, tasso di uscita più basso registrato (2,0%), ROMI 2.46.
- Risultato coerente con l'indicazione delle TN e con la CLV cumulata cresciuta progressivamente nel corso del gioco (da $90 a $151 secondo il grafico CLV), condizione segnalata dalle TN come necessaria per il successo di queste campagne.

## Utilizzo delle regressioni
Nella cartella è presente un solo screenshot riferito allo strumento di analisi predittiva (tab "details"), verosimilmente consultato tra l'Anno 6 e l'Anno 7. Gli slider di Email/Facebook/Television Impressions risultano ai valori minimi/di default, il secondo modello di regressione (Website Visits) non risulta configurato (menu a tendina su "select") e i grafici "Impact per Dollar Spent" non mostrano output. Non vi è alcuno screenshot di A/B testing. Questo indica che lo strumento non è stato utilizzato in modo sistematico per generare ipotesi da validare: le decisioni sembrano basate prevalentemente sull'osservazione descrittiva dei risultati (nuovi clienti, uscenti, ROMI) anno per anno piuttosto che su un'analisi causale delle determinanti di acquisizione e retention. Questo è un limite metodologico rilevante alla luce delle teaching notes, che indicano nelle squadre di maggior successo un uso combinato di regressioni e test A/B per orientare le decisioni successive.

## Punti di forza
- Nella maggior parte degli anni (2, 3, 6, 8, 9) è stata scelta la campagna indicata dalle teaching notes come la più efficace per quell'anno.
- Il miglior risultato dell'intero percorso (Anno 9: ROMI 2.46, tasso di uscita 2.0%) coincide con la scelta delle campagne raccomandate e con una CLV cumulata già cresciuta nel tempo.
- Capacità di correggere la rotta dopo un anno negativo (es. recupero del ROMI da 0.72 nell'Anno 5 a 1.32 nell'Anno 6 dopo l'introduzione di Sign up a Friend).

## Aspetti migliorabili
- Assenza di un uso sistematico di regressioni e A/B testing: le decisioni non risultano supportate da evidenza causale, come raccomandato dalle teaching notes.
- In più anni (4, 7, 8) parte del budget è stata destinata a campagne esplicitamente segnalate come poco efficaci (Emphasize Benefits of Healthy Lifestyle, Expand to Canadian Market, Fashionwear), riducendo il ritorno complessivo.
- Il pivot verso la retention dall'Anno 7 (ingresso del competitor) non è stato adottato tempestivamente: nell'Anno 7 il budget resta concentrato su TV/Facebook invece che su email/canali di retention.
- La crescita clienti finale (~186%) e il ROMI medio (1.4) restano sotto gli obiettivi dichiarati (200% di crescita, ROMI ≥2.5, o almeno ≥1.5 come soglia realistica).

## Conclusione
Il percorso mostra una comprensione parziale delle dinamiche di acquisizione e retention descritte nelle teaching notes, con scelte spesso allineate alle campagne raccomandate ma con un'esecuzione irregolare, specialmente negli anni di transizione (4, 5, 7) e in assenza di un uso strutturato degli strumenti di analisi predittiva e sperimentale messi a disposizione dalla simulazione.
