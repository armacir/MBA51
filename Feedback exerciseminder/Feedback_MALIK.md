# Feedback sulla simulazione – ExerciseMinder MALIK

## Valutazione complessiva
Lo studente ha completato tutti e 9 gli anni della simulazione, con dati leggibili per l'intero percorso (decisioni, allocazioni di budget, risultati). La customer base è cresciuta da 2.000.000 a 6.200.504 clienti (+210%, obiettivo del 200% superato) e il ROMI medio finale dichiarato è 1,8 (sopra la soglia "realistica" di 1,5 indicata dalle teaching notes, ma sotto l'obiettivo dichiarato di 2,5). Il percorso non è stato lineare: il ROMI annuale è crollato a 0,59 nell'Anno 5 per poi risalire progressivamente fino a 2,60 nell'Anno 9, un pattern che indica un adattamento tardivo ma reale verso le priorità di retention suggerite dalle teaching notes. Sono presenti diverse analisi di regressione (tab "details"), ma non è presente alcuno screenshot riconducibile al tab di A/B testing.

## Analisi anno per anno

### Anno 1
- Campagne: "New Member Price Discount" e "Remarketing to Website Visitors", $5M ciascuna, allocazione piatta 20% su tutti i canali.
- Risultati: 454.534 nuovi clienti, 83.267 uscenti, ROMI 1,42.
- Nessuna regressione disponibile in questa fase: le decisioni sono di natura euristica/esplorativa, coerente con un primo anno di impostazione.
- Allocazione uniforme tra canali non sfrutta ancora alcuna evidenza; margine di miglioramento nel concentrare budget sui canali a maggiore potenziale.

### Anno 2
- Campagne: si aggiungono "Bike to Work", "Promote Social Media Features" oltre a discount e remarketing; budget spostato verso Branded Search (fino al 45%).
- Risultati: 512.666 nuovi clienti, ROMI in crescita a 1,69.
- Tra Anno 1 e 2 lo studente ha eseguito regressioni multilineari su Facebook/Branded/Email, trovando impatti positivi modesti per tutti e tre; la maggiore allocazione su Branded Search è coerente con questa evidenza.
- Aver mantenuto il "New Member Price Discount" (vincitore per l'acquisizione secondo le teaching notes) è una scelta corretta; la dispersione su 4 campagne diverse ne diluisce però l'efficacia.

### Anno 3
- Campagne: discount rafforzato ($7M, 50% su Facebook) e "Emphasize Benefits of Healthy Lifestyle" ($3M).
- Risultati: nuovi clienti 565.047, ma tasso di uscita salito al 4,6% (dal 4,1%); ROMI comunque a 1,81 (massimo del primo blocco di anni).
- "Emphasize Benefits of Healthy Lifestyle" è indicato dalle teaching notes come una campagna poco efficace (dud): la scelta non è coerente con l'evidenza disponibile.
- Il peggioramento della retention non risulta accompagnato da alcuna analisi dedicata in questo anno.

### Anno 4
- Cambio di strategia: "Message Customers with Tips and Ideas" e "10.000 Steps per Day Challenge", abbandonando il discount.
- Risultati: nuovi clienti in calo (498.317) ma retention migliorata (3,1% di uscita); il ROMI crolla comunque a 1,32.
- Regressione multilineare su 5 canali mostra il coefficiente più alto per Unbranded Search (0,05 per dollaro); un'ulteriore regressione autoreferenziale (Unbranded su se stesso) non produce informazioni utili e segnala un uso non sempre mirato dello strumento.
- "Message customers with tips and ideas" è indicata dalle teaching notes come buona sia per acquisizione sia per retention: scelta corretta, ma il calo di ROMI suggerisce un budget non ancora ben calibrato sui canali a maggior ritorno individuati dalla regressione.

### Anno 5
- Campagne: "It's Easy to Get Started" (40% su Unbranded Search) e "Features Appealing to Fitness-oriented Customers".
- Risultati: peggior anno della simulazione, ROMI 0,59, tasso di uscita in salita al 3,8%, nuovi clienti in calo a 439.819.
- Le regressioni eseguite in questo stesso anno indicano che Email e Branded Search riducono le uscite e che l'Email ha il maggiore impatto sulle visite al sito (0,04$); tuttavia l'Email riceve solo il 5-10% del budget nelle campagne scelte: incoerenza evidente tra evidenza e decisione.
- L'elevata quota su Unbranded Search (costo per click più alto, secondo le teaching notes) non trova giustificazione nei risultati delle regressioni disponibili in questo anno.

### Anno 6
- Campagne: "Sign up a Friend" (50% Email) e "Features Appealing to Fitness-oriented Customers" (45% Email).
- Risultati: ripresa netta, nuovi clienti a 558.819, tasso di uscita sceso al 3,1%, ROMI risalito a 1,47.
- "Sign up a Friend" è la campagna indicata come migliore per gli Anni 5-6 dalle teaching notes: scelta corretta.
- Lo spostamento deciso verso l'Email è coerente con l'evidenza raccolta nell'Anno 5 (Email associata a minori uscite/maggiori visite); si tratta del primo caso di applicazione visibile dell'apprendimento da un anno all'altro.

### Anno 7
- Inizio scenario competitivo (SmartFit). Campagne: "Popup Events in City Parks" (assimilabile al "support your local park" indicato dalle teaching notes come opzione migliore) e "Sign up a Friend".
- Risultati: miglior anno fino a quel punto, ROMI 2,34, tasso di uscita sceso al 2,3%, nuovi clienti a 677.948.
- Regressione multilineare conferma un forte impatto di Unbranded Search e Television sull'acquisizione di nuovi clienti; la scelta della campagna orientata alla retention è coerente con l'indicazione delle teaching notes di spostare il focus in questa fase.
- Buona sincronia tra fase competitiva, scelta della campagna e allocazione dei canali.

### Anno 8
- Campagne: "Goals with Friends" e "Encourage Everyday Use", entrambe con 55% su Email, 30% su Branded Search, 0% su TV/Unbranded.
- Risultati: ROMI 2,40, tasso di uscita ulteriormente ridotto al 2,1%, nuovi clienti 710.345.
- "Goals with Friends" è la campagna a maggiore impatto ritenzionale indicata dalle teaching notes per l'Anno 8: scelta corretta.
- L'allocazione quasi esclusiva su Email/Branded Search è coerente con la raccomandazione di concentrare le campagne di retention (Anni 7-9) sull'email; nessuna nuova regressione risulta eseguita in questo anno per confermare la scelta.

### Anno 9
- Campagne: "Loyalty Points for Usage" e "Fitness and Diet Recommendations", entrambe orientate a Facebook/Email.
- Risultati finali: 764.651 nuovi clienti, tasso di uscita 2,0% (minimo storico), ROMI 2,60 (massimo storico), fatturato annuo $332.964.749.
- Le teaching notes indicano che queste due campagne sono efficaci solo se la CLV è già buona; la CLV cumulativa era salita costantemente fino a $184 e quella dei nuovi clienti a $267-306 nelle ultime annualità, condizione compatibile con la scelta.
- Anno conclusivo coerente con la traiettoria di miglioramento costruita dall'Anno 6 in poi.

## Utilizzo delle regressioni
Sono presenti regressioni multilineari negli anni 1-2, 4, 5 e 7 (tab "details"), quasi sempre con specificazioni ragionevoli (impressioni per canale su nuovi clienti o clienti uscenti). L'interpretazione dei coefficienti è nel complesso corretta (es. individuazione di Email/Branded come leve di retention nell'Anno 5). Il punto debole è la coerenza applicativa: l'evidenza raccolta nell'Anno 5 sul ruolo dell'Email nella retention non si traduce in una riallocazione di budget nello stesso anno, ma solo a partire dall'Anno 6. È presente anche una regressione poco utile (Anno 4, variabile spiegata da se stessa), segno di un uso non sempre mirato dello strumento. **Non è presente alcuno screenshot riconducibile al tab di A/B testing**: mancando test sperimentali, tutte le decisioni successive alle regressioni restano basate su evidenza correlazionale, senza la validazione causale che le teaching notes indicano come complemento necessario, specialmente per ipotesi di interazione tra canali (es. Facebook x Email).

## Punti di forza
- Selezione delle campagne coerente con le indicazioni delle teaching notes in 6 dei 9 anni (2, 4, 6, 7, 8, 9).
- Uso ricorrente delle regressioni per orientare almeno alcune decisioni di canale (Anni 2, 6, 7).
- Transizione verso una strategia di retention basata su Email/Branded Search dall'Anno 6 in poi, coerente con l'introduzione dello scenario competitivo nell'Anno 7.
- Traiettoria di ROMI in miglioramento costante dall'Anno 5 (0,59) all'Anno 9 (2,60).

## Aspetti migliorabili
- Assenza totale di A/B testing: le decisioni non sono mai state validate causalmente, solo su base correlazionale/descrittiva.
- Ritardo sistematico tra evidenza raccolta e decisione applicata (caso più evidente: Anno 5).
- Scelta di campagne indicate come poco efficaci dalle teaching notes (Anno 3: "Emphasize Benefits of Healthy Lifestyle").
- Sovra-allocazione su Unbranded Search in anni in cui l'evidenza disponibile non la giustificava chiaramente (Anno 5).

## Conclusione
Lo studente ha raggiunto l'obiettivo di crescita della customer base (+210%) e un ROMI medio (1,8) superiore alla soglia minima "realistica" indicata dalle teaching notes, pur restando sotto l'obiettivo dichiarato di 2,5. Il percorso mostra un miglioramento marcato dopo l'anno peggiore (Anno 5), con un progressivo allineamento tra scelte di campagna, allocazione di canale ed evidenza delle regressioni. La principale area di crescita per un utilizzo più maturo del framework analitico riguarda l'introduzione sistematica dell'A/B testing, assente in questa run, e una più rapida traduzione delle evidenze regressive in decisioni operative nello stesso anno in cui vengono raccolte.
