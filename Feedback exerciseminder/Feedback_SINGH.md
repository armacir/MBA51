# Feedback sulla simulazione – ExerciseMinder SINGH

## Valutazione complessiva
Sono disponibili screenshot per tutti e 9 gli anni (decisioni, allocazione di canale, risultati e dashboard finali). Crescita clienti totale: 168% (da 2.000.000 a 5.368.696), sotto l'obiettivo del 200%. ROMI medio finale 1,1:1, sotto la soglia "realistica" di 1,5 e ben sotto il target 2,5. Andamento irregolare: crollo del ROMI nell'Anno 3 (0,29), ripresa lenta, miglior risultato nell'Anno 9 (2,33). Uso delle regressioni parziale e discontinuo (presenti solo per gli Anni 1, 2 e 4, quest'ultima incompleta); nessuno screenshot di A/B testing in tutta la cartella.

## Analisi anno per anno
### Anno 1
- Due campagne ("New Member Price Discount", "Remarketing"), $10M, allocazione piatta 20% su tutti i 5 canali per entrambe.
- Risultati: 454.534 nuovi clienti, 83.267 uscenti (4,2%), ROMI 1,42. Nessuna regressione disponibile a inizio anno: scelta esplorativa, coerente con un anno di partenza.

### Anno 2
- Stesso budget, allocazione ridisegnata: più Branded/Email (fino al 30%), Unbranded ridotto al 2-5%.
- Risultati: 509.644 nuovi, 98.527 uscenti (4,2%), ROMI 1,66 (miglior anno tra i primi sei).
- Coerente con la regressione dell'Anno 1 (impatto/dollaro più alto su Email 0,15 e TV 0,13). Due nuove regressioni (Exiting da TV/Branded, coeff. ~0; New Customers da FB/TV, 0,04/0,02) confermano il debole effetto diretto di TV/FB sull'acquisizione, ma non testano l'Email sulla retention.

### Anno 3
- Cambio drastico: "New Member Price Discount" ($7M) e "Emphasize Benefits of Healthy Lifestyle" ($3M), entrambe 75% TV/25% FB, 0% su Unbranded/Branded/Email.
- Risultati: nuovi clienti in calo a 361.056, uscenti a 128.762 (4,6%), ROMI crollato a 0,29.
- Incoerente con l'evidenza dell'Anno 2 e con le teaching notes (campagna "dud", azzeramento dello spillover TV/FB→Branded); nessuna regressione consultata: decisione basata su intuizione.

### Anno 4
- "10.000 Steps per Day Challenge" ($7M) e ripetizione di "Healthy Lifestyle" ($3M); reintrodotti Email e Branded, Unbranded resta a 0%.
- Risultati: 408.292 nuovi, 116.923 uscenti (3,9%), ROMI risalito a 0,63 ma insufficiente.
- Correzione parziale ma ripetizione di una campagna già debole. Aperti 4 scatter plot (Email/FB/TV/Branded vs New Customers) ma il menu equazione resta su "select": nessuna regressione effettivamente stimata, analisi incompleta.

### Anno 5
- "It's Easy to Get Started" ($4,5M), "Sign up a Friend" ($3,5M), "Features Appealing to Fitness-oriented Customers" ($2M); Unbranded reintrodotto (25-35%).
- Risultati: 487.927 nuovi, 122.351 uscenti (3,7%), ROMI 1,11. Scelte coerenti con le teaching notes (vincitori indicati per Anni 5-6), ma senza analisi esplicita a supporto; nessuna regressione documentata.

### Anno 6
- Ripetute "It's Easy to Get Started" e "Sign up a Friend", aggiunta "Reach out to Non-Exercisers" ($2,5M); allocazioni simili all'Anno 5.
- Risultati: 506.810 nuovi, uscenti in aumento a 150.218 (4,1%, massimo assoluto fino a qui), ROMI 1,02 in lieve calo.
- Continuità strategica positiva, ma l'aumento degli uscenti non è accompagnato da più Email; nessuna regressione a supporto in vista dello scenario competitivo dell'Anno 7.

### Anno 7
- Inizio scenario competitivo (SmartFit). "New Member Price Discount" ($4,5M), "Expand to Canadian Market" ($3,5M), "Sign up a Friend" ($2M); Email marginale (5%).
- Risultati: 499.320 nuovi, 144.839 uscenti (3,6%), ROMI in calo a 0,89.
- Incoerente con le teaching notes: "Expand to Canadian Market" è un dud, "New Member Price Discount" meno efficace che in Anno 2; nessun aumento di Email nonostante l'ingresso del competitor. Nessuna regressione o A/B test a supporto.

### Anno 8
- "Encourage Everyday Use" ($3,5M, Email 45%), "Protect you in Emergency" ($3M), "College Campus Outreach" ($2M), "Goals with Friends" ($1,5M).
- Risultati: 535.213 nuovi (massimo fino a qui), uscenti 138.814 (3,2%, in miglioramento), ROMI 1,08.
- "Goals with Friends" (vincitore per le teaching notes) è incluso, ma metà budget resta su due campagne indicate come inefficaci, diluendone l'effetto. Nessuna analisi statistica documentata.

### Anno 9
- "Fitness and Diet Recommendations" ($5M), "Loyalty Points for Usage" ($2,5M), ripetizione di "Protect you in Emergency" ($2,5M, già inefficace in Anno 8).
- Risultati: 696.939 nuovi (massimo del gioco), 107.339 uscenti (2,2%, minimo storico), ROMI 2,33, migliore dell'intera simulazione.
- Il CLV nuovi clienti sale a $245 (da $124 in Anno 7): condizione che le teaching notes richiedono per rendere efficaci le due campagne principali, il che spiega il risultato migliore. Ripetere "Protect you in Emergency" nonostante il segnale negativo dell'Anno 8 resta incoerente con un uso sistematico dei dati.

## Utilizzo delle regressioni
Uso sporadico: nell'Anno 1 un'equazione sull'Unbranded Search (impatto più alto di Email e TV) risulta coerente con la riallocazione dell'Anno 2. Nell'Anno 2 due regressioni (Exiting/New Customers) confermano il debole effetto diretto di TV/FB, ma non testano l'Email sulla retention, la relazione più rilevante secondo le teaching notes. Nell'Anno 4 lo strumento è aperto ma l'equazione non viene mai selezionata: nessun output utilizzabile. Per gli Anni 3, 5, 6, 7, 8 e 9 non risultano analisi statistiche riconducibili alle decisioni: le scelte appaiono basate su intuizione e osservazione descrittiva. **Non è presente alcuno screenshot di A/B testing**: carenza metodologica rilevante, poiché le teaching notes indicano l'A/B test come fonte di evidenza causale (a differenza della correlazione delle regressioni) e come pratica delle squadre di maggior successo, specialmente per validare interazioni tra canali (es. Facebook x Email).

## Punti di forza
- Copertura completa dei 9 anni, con dati di decisione e risultato leggibili per ciascuno.
- Uso dell'equazione di regressione dell'Anno 1 per orientare l'Anno 2, con effetto positivo osservabile (ROMI 1,42 → 1,66).
- Continuità strategica tra Anno 5 e Anno 6, coerente con il principio di "goodwill" cumulativo delle teaching notes.
- Inclusione delle campagne indicate come più efficaci in più anni ("Sign up a Friend", "Goals with Friends", "Fitness and Diet Recommendations"/"Loyalty Points").

## Aspetti migliorabili
- Evitare la concentrazione estrema su due soli canali (Anno 3), scelta coincisa con il crollo del ROMI a 0,29.
- Completare sempre la selezione dell'equazione di regressione (Anno 4: grafici aperti ma nessuna equazione stimata).
- Introdurre A/B test per validare le ipotesi delle regressioni, assenti in tutta la simulazione.
- Aumentare la quota Email dall'Anno 7 in poi, quando le teaching notes indicano un focus più marcato sulla retention.
- Non ripetere campagne già segnalate come inefficaci (es. "Protect you in Emergency" in Anni 8 e 9).

## Conclusione
Percorso con una fase iniziale ragionevole (Anni 1-2), un errore di allocazione marcato nell'Anno 3 con effetti trascinati fino all'Anno 4, e un recupero progressivo culminato nel miglior risultato dell'intera simulazione nell'Anno 9. Il risultato complessivo (crescita 168%, ROMI medio 1,1) resta sotto gli obiettivi delle teaching notes, soprattutto per l'uso discontinuo delle analisi predittive e l'assenza totale di test A/B.
