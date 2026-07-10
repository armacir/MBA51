# Feedback sulla simulazione – ExerciseMinder CASHEN

## Valutazione complessiva
La cartella contiene 31 file (30 screenshot più .DS_Store, escluso dal conteggio), tutti letti in ordine cronologico. Il dataset copre l'intero arco di gioco (Anno 1-Anno 9) sia nella dashboard finale riepilogativa (Campaign Performance, Customer Acquisition and Retention, Campaign Engagement, CLV, ROMI, Revenue) sia nelle schermate di decisione ("Campaigns") e nelle schermate "Weekly Data"/"details" (regressioni) per ciascun anno. Crescita clienti: da 2.000.000 a 6.521.468 (+226%), superiore all'obiettivo dichiarato del 200%. ROMI medio sui 9 anni ≈1,95 (media mostrata a dashboard 2,0:1), sopra la soglia "realistica" di 1,5 ma sotto l'obiettivo di 2,5, con una traiettoria in netto miglioramento negli ultimi tre anni (2,50 – 2,48 – 2,95). Sono presenti regressioni (tab "details") solo per 5 dei 9 anni (1, 2, 5, 6, 7); nessuno screenshot di test A/B è presente nella cartella.

## Analisi anno per anno

### Anno 1
- Due campagne, "New Member Price Discount" e "Remarketing to Website Visitors", $5M ciascuna, entrambe con split uniforme 20% su tutti i canali.
- Risultati: 454.534 nuovi clienti, 83.267 uscite (4,2%), 2.371.267 clienti a fine anno, ROMI 1,42, ricavi $132,2M.
- Split uniforme comprensibile in assenza di dati storici; tre regressioni eseguite nella tab "details" (nuovi clienti da tutti i canali; branded search da TV+Facebook, impatto FB 0,67 contro TV 0,29; email da Facebook+TV, impatto FB 0,37 contro TV 0,26).
- Cosa ha funzionato: uso della regressione fin dal primo anno, in linea con il principio delle note su regressioni come base per generare ipotesi.
- Migliorabile: nessun test A/B a supporto delle stime correlazionali.

### Anno 2
- Stesse due campagne, budget e mix rimodulati: quota TV tagliata (da 20% a 5-10%) e quota Facebook aumentata (a 35-40%) in entrambe.
- Risultati: 494.218 nuovi clienti, 96.554 uscite (4,1%), 2.768.931 clienti, ROMI 1,55, ricavi $153,3M.
- Il taglio di TV a favore di Facebook è coerente con l'evidenza della regressione dell'Anno 1 (impatto per dollaro di FB superiore a TV su branded search ed email).
- Regressioni: tre nuove, incluse su "Exiting Customers" (coefficienti negativi per Email/Facebook/TV), primo segnale di attenzione alla retention.
- Migliorabile: la nota indica "New Member Price Discount" come vincitore netto per l'Anno 2, ma ha ricevuto budget minore ($4M) rispetto a Remarketing ($6M).

### Anno 3
- Quattro campagne: "Message Customers with Tips and Ideas" ($4M), "New Member Price Discount" ($3,5M), "10,000 Steps per Day Challenge" ($1,5M), "Emphasize Benefits of Healthy Lifestyle" ($1M, indicata dalla nota come "dud").
- Risultati: 552.957 nuovi clienti, 86.529 uscite (3,1%, in calo), 3.235.358 clienti, ROMI 1,92 (miglior risultato fino a quel punto), ricavi $178,4M.
- Le due campagne indicate come forti dalla nota hanno ricevuto i budget maggiori; la campagna "dud" ha comunque assorbito $1M.
- Nessuno screenshot di regressione risulta presente per questo anno: la decisione non appare supportata da analisi visibile.

### Anno 4
- Solo due campagne: "Message Customers with Tips and Ideas" ($6,5M, 60% Email) e "10,000 Steps per Day Challenge" ($3,5M); il "New Member Price Discount", usato con budget crescente negli anni precedenti, viene abbandonato.
- Risultati: 509.043 nuovi clienti (in calo rispetto all'Anno 3), 101.105 uscite (3,1%), 3.643.296 clienti, ROMI 1,39 – il valore più basso dell'intera simulazione, ricavi $197,4M.
- L'abbandono del price discount, ancora segnalato dalla nota come forte per l'acquisizione negli Anni 3-4, coincide temporalmente con il peggior ROMI osservato.
- Nessuna regressione presente negli screenshot per questo anno.

### Anno 5
- Tre campagne: "Sign up a Friend" ($6M), "Features Appealing to Fitness-oriented Customers" ($3M), "Find Nearby Friends" ($1M, indicata dalla nota come "dud").
- Risultati: 560.932 nuovi clienti, 118.106 uscite (3,2%), 4.086.122 clienti, ROMI 1,58 (recupero parziale), ricavi $221,1M.
- Le prime due campagne, indicate dalla nota come le più efficaci per gli Anni 5-6, ricevono i budget maggiori; il dud riceve solo $1M, contenendo il rischio.
- Regressioni: due, su nuovi clienti e visite sito (Facebook/Email/Branded), con impatto Branded Search massimo (0,04).

### Anno 6
- Stesse tre campagne dell'Anno 5, con il budget del dud ("Find Nearby Friends") ridotto ulteriormente da $1M a $700K.
- Risultati: 613.169 nuovi clienti, 131.780 uscite (3,2%, tasso invariato ma volume assoluto in crescita), 4.567.512 clienti, ROMI 1,78, ricavi $246,8M.
- La riduzione di budget sul dud è un aggiustamento coerente con la sua scarsa efficacia osservata.
- Regressione: una sola, su "Exiting Customers" (coefficienti lievemente negativi per Email/Branded), in linea con la crescente enfasi sulla retention in vista dell'Anno 7.

### Anno 7 (inizio scenario competitivo – SmartFit)
- Tre campagne: "Sign up a Friend" ($6M, invariata), "Popup Events in City Parks" ($2,5M, verosimilmente equivalente a "support your local park", indicata dalla nota come opzione migliore dell'anno), "New Member Price Discount" ($1,5M, ridotta rispetto agli anni precedenti, coerente con l'indicazione della nota che segnala questa campagna meno efficace in Anno 7). Non selezionata "Expand to Canadian Market" (correttamente, la nota la segnala inefficace).
- Risultati: salto a 712.835 nuovi clienti, uscite 107.171 ma percentuale in calo a 2,3% (da 3,2%), ROMI 2,50 (il miglioramento più marcato della simulazione), ricavi $280,0M.
- Forte coerenza tra la scelta della campagna raccomandata dalla nota e il miglioramento simultaneo di acquisizione e retention.
- Regressioni: due, su nuovi clienti ed exiting customers (Email/Facebook/Branded).

### Anno 8
- Tre campagne: "Goals with Friends" ($6M, indicata dalla nota come la più efficace dell'anno, coerentemente finanziata con il budget maggiore), "Encourage Everyday Use" ($2,5M), "Protect You in Emergency" ($1,5M, segnalata dalla nota come inefficace).
- Risultati: 721.312 nuovi clienti, 89.760 uscite (1,7%, ulteriore calo), 5.804.728 clienti, ROMI 2,48 (sostanzialmente stabile rispetto all'Anno 7), ricavi $311,9M.
- Il finanziamento della campagna "dud" è contenuto ($1,5M, il minore dei tre), ma resta un'incoerenza rispetto alle indicazioni della nota.
- Nessuno screenshot di regressione presente per questo anno, proprio nella fase più delicata della gestione competitiva.

### Anno 9 (ultimo anno)
- Tre campagne: "Loyalty Points for Usage" ($5,5M) e "Fitness and Diet Recommendations" ($3,5M), entrambe indicate dalla nota come forti solo se la CLV è già buona – coerente, poiché la CLV cumulativa dell'Anno 8 era $180, in crescita costante dal $90 dell'Anno 1; "Protect You in Emergency" ($1M, ripetuta nonostante l'indicazione di inefficacia, ma con budget minimo). Correttamente non selezionate "TV direct response" e "fashionwear".
- Risultati: 813.792 nuovi clienti (massimo della simulazione), 97.052 uscite (1,7%), 6.521.468 clienti finali, ROMI 2,95 (il valore più alto della simulazione), ricavi $350,5M (massimo), CLV cumulativa $189 (massimo).
- Miglior anno per coerenza fra tempistica della scelta (CLV elevata) e risultato osservato.
- Nessuna regressione presente negli screenshot per questo anno.

## Utilizzo delle regressioni
Le regressioni sono presenti solo per 5 dei 9 anni (1, 2, 5, 6, 7) e assenti per gli Anni 3, 4, 8 e 9. Quelle eseguite sono pertinenti (impatto dei canali su nuovi clienti, visite al sito, clienti uscenti) e appaiono correttamente interpretate: il taglio della quota TV tra Anno 1 e Anno 2 è coerente con l'evidenza della regressione dell'Anno 1, che mostrava un impatto per dollaro speso su branded search ed email nettamente più alto per Facebook rispetto a TV. Tuttavia, in nessuno screenshot compare un test A/B (tab prescrittiva): le decisioni risultano quindi basate su evidenza correlazionale nella prima metà del gioco, ma su semplice osservazione descrittiva nei quattro anni privi di regressione, in particolare negli Anni 8-9, la fase in cui le teaching notes raccomandano la maggiore attenzione analitica per via del rischio competitivo. L'assenza totale di test A/B rappresenta un limite metodologico rilevante, poiché le teaching notes indicano la combinazione di regressioni e A/B test come condizione per decisioni pienamente affidabili.

## Punti di forza
- Obiettivo di crescita clienti ampiamente superato (+226% contro il target del 200%).
- Traiettoria di ROMI in forte miglioramento nella seconda metà del gioco (1,78 → 2,50 → 2,48 → 2,95), coincidente con lo spostamento verso campagne orientate alla retention.
- Diversificazione multicanale mantenuta in tutti gli anni, mai concentrazione su un solo canale.
- Uso della regressione dell'Anno 1 per orientare correttamente lo spostamento di budget da TV a Facebook già dall'Anno 2.
- Buon allineamento con le campagne indicate come vincenti dalla nota in più anni ("Sign up a Friend", "Features Fitness-oriented", "Popup Events"/local park, "Goals with Friends", "Loyalty Points"+"Fitness and Diet" tempificate sulla CLV).

## Aspetti migliorabili
- Nessun test A/B osservabile in tutta la simulazione: le decisioni non sono mai state validate causalmente, solo su base correlazionale o descrittiva.
- Regressioni assenti in 4 anni su 9, inclusi gli ultimi due (Anni 8-9), proprio nella fase competitiva più rischiosa.
- Abbandono del "New Member Price Discount" nell'Anno 4, ancora indicato come forte dalla nota, in coincidenza con il peggior ROMI della simulazione (1,39).
- Scelta ripetuta di "Protect You in Emergency" (Anni 8-9), esplicitamente segnalata come inefficace dalla nota, seppure con budget contenuto.

## Conclusione
Lo studente ha ottenuto un risultato complessivamente positivo, con crescita clienti superiore all'obiettivo e un ROMI in forte accelerazione nella fase competitiva, in gran parte coerente con le campagne raccomandate dalle teaching notes per gli Anni 7-9. Il percorso resta però penalizzato dall'uso discontinuo delle regressioni e dall'assenza totale di test A/B, che avrebbero permesso di validare causalmente le scelte, in particolare nella seconda metà del gioco dove l'analisi quantitativa è più carente.
