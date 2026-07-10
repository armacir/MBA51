# Feedback sulla simulazione – ExerciseMinder ROCA

## Valutazione complessiva
La cartella contiene 63 file, di cui 62 screenshot immagine e un file di sistema (.DS_Store, escluso dal conteggio); tutti i 62 screenshot sono stati letti. Il materiale copre l'intero arco Anno 1-Anno 9, sia nelle schermate di decisione per anno ("Year: X – Previous Campaigns / Results") sia nella dashboard finale riepilogativa (Campaign Performance, Customer Acquisition and Retention, Campaign Engagement, CLV, ROMI) sia nella tab "Details" (regressioni/scatterplot) per ciascun anno. La crescita clienti osservata va da 2.000.000 a 5.880.241 (+194%), appena sotto l'obiettivo dichiarato del 200%; il ROMI medio finale è 1,5 (in linea con la soglia "realistica" indicata dalle note, ma sotto l'obiettivo di 2,5). Il percorso è stato molto irregolare (crolli marcati negli Anni 2 e 6) seguito da un miglioramento costante e marcato negli Anni 7-9, in coincidenza con le scelte di campagna più allineate alle teaching notes. L'uso della tab "Details" è stato prevalentemente esplorativo (scatterplot senza equazione selezionata): solo 4 regressioni multilineari risultano effettivamente calcolate su tutto il gioco, e non è presente alcuno screenshot di test A/B.

## Analisi anno per anno

### Anno 1
- Due campagne: "New Member Price Discount" e "Remarketing to Website Visitors", $5M ciascuna, entrambe con split uniforme 20% su tutti i canali.
- Risultati: 454.534 nuovi clienti, 83.267 uscite (4,2%), 2.371.267 clienti a fine anno; ROMI 1,42.
- Calcolate due regressioni multilineari (New Customers ed Exiting Customers sui 5 canali di impression): coefficienti deboli e positivi per l'acquisizione (0,01-0,03), quasi nulli per le uscite; browsing di altri 13 scatterplot senza stima.
- Split uniforme comprensibile in assenza di dati storici; primo uso della tab Details, seppur non tradotto in decisioni successive documentabili.

### Anno 2
- "Remarketing to Website Visitors" ($5M), "Promote Social Media Features" ($3M, 55% Facebook), "Bike to Work" ($2M); la campagna vincente indicata dalle note per l'Anno 2, "New Member Price Discount", non è stata riproposta.
- Nuovi clienti crollano a 331.813 (-27% vs Anno 1), uscite 86.766 (3,7%), ROMI crolla a 0,39, il valore più basso dell'intera simulazione.
- Nessuna regressione calcolata in questo anno (solo scatterplot).
- Il crollo del ROMI è coerente con l'abbandono della campagna indicata dalle note come vincitrice netta a favore di opzioni più deboli.

### Anno 3
- Reintrodotta "New Member Price Discount" ma con budget ridotto ($1M); budget principale ($5M) su "Message Customers with Tips and Ideas"; incluse anche "10,000 Steps Challenge" ($3M) e "Emphasize Benefits of Healthy Lifestyle" ($1M, un "dud" secondo le note).
- Nuovi clienti risalgono a 491.226 (+48% vs Anno 2), uscite migliorano a 81.760 (3,1%), ROMI risale a 1,53.
- Nessuna regressione calcolata; la ripresa appare basata sull'osservazione del risultato negativo dell'Anno 2 più che su analisi statistica.
- Scelta di "Message Customers" coerente con le note (buona sia per acquisizione sia per retention); il dud ha ricevuto solo $1M, impatto contenuto.

### Anno 4
- "Message Customers with Tips and Ideas" ($6M) e "10,000 Steps Challenge" ($3M) confermate; Televisione azzerata completamente (0 impression) da questo anno in poi fino all'Anno 6.
- Nuovi clienti 525.959 (+7%), uscite 94.556 (3,1%, stabile in %), ROMI 1,61, miglior valore fino a quel punto.
- Nessuna regressione calcolata (solo scatterplot su Email/Facebook/Branded/Exiting).
- L'azzeramento di TV contrasta con il principio delle note secondo cui TV genera un forte effetto indiretto sull'efficacia del paid search branded.

### Anno 5
- "Sign up a Friend" ($5M, corretta secondo le note) affiancata da "Find Nearby Friends" ($3M, un "dud") e "Features Appealing to Fitness-oriented Customers" ($2M); TV ancora a 0.
- Nuovi clienti 511.334 (lieve calo), uscite peggiorano a 115.247 (3,3%), ROMI scende a 1,28.
- Unica regressione dell'intervallo Anni 5-7: Unbranded Search stimata su Email/Facebook/Branded, con Branded Search come predittore più forte (impatto 0,13 per dollaro); non risulta tradotta in una riallocazione verso TV/Facebook.
- Il finanziamento consistente ($3M) di un dud noto ha probabilmente eroso l'efficienza nonostante la scelta corretta della campagna principale.

### Anno 6
- "Sign up a Friend" ($4M) e "Features Appealing to Fitness-oriented Customers" ($3,5M, 60% Email); "Find Nearby Friends" ($2,5M) riproposta per il terzo anno consecutivo nonostante i risultati deboli; TV ancora a 0.
- Nuovi clienti scendono a 485.189, uscite peggiorano ulteriormente a 126.400 (3,3%, il valore assoluto peggiore fino a quel punto), ROMI crolla a 0,92, secondo peggior anno.
- Nessuna regressione calcolata.
- La persistenza del dud per tre anni di fila indica assenza di correzione basata su evidenza osservabile.

### Anno 7 (inizio scenario competitivo – SmartFit)
- "Sign up a Friend" ($6M) confermata; "Popup Events in City Parks" ($1,5M, verosimilmente l'opzione "support your local park" indicata dalle note come la migliore dell'anno) e "New Member Price Discount" ($500K, coerentemente ridotta) inserite; "Expand to Canadian Market" ($2M) finanziata nonostante sia indicata come inefficace. TV reintrodotta minimamente (73.734 impression, circa l'1% del totale).
- Nuovi clienti rimbalzano a 596.805 (+23%), uscite migliorano sensibilmente a 101.185 (2,4%), ROMI risale a 1,77.
- Nessuna regressione calcolata in questo anno, pur con numerosi scatterplot su TV/Branded/Unbranded.
- Allocazione subottimale: la campagna migliore dell'anno ha ricevuto solo $1,5M contro i $6M destinati a "Sign up a Friend", mentre $2M sono andati su una campagna nota come inefficace.

### Anno 8
- "Goals with Friends" ($6M, scelta corretta secondo le note) enfatizzata correttamente; "Encourage Everyday Use" ($2M, orientata a Email/retention); due dud ("Protect you in Emergency" $1,5M, "Fashionwear" $500K) finanziati con importi contenuti. TV cresce a 766.013 impression (~11% del totale).
- Nuovi clienti 635.422 (+6%), uscite migliorano a 87.229 (1,9%, il miglior tasso di retention della simulazione), ROMI 1,98, secondo miglior anno.
- Calcolata una regressione multilineare completa sui 5 canali per i nuovi clienti: TV risulta il canale con il maggior impatto marginale (0,10 per dollaro, contro 0,02-0,04 degli altri canali).
- Coerenza parziale: l'aumento di budget TV nello stesso anno è coerente con l'evidenza, ma il collegamento esplicito fra analisi e decisione non è documentabile con certezza dagli screenshot.

### Anno 9
- "Fitness and Diet Recommendations" ($6M) e "Loyalty Points for Usage" ($2,5M), entrambe corrette secondo le note solo se la CLV è già buona (condizione soddisfatta: CLV cumulativa Anno 8 pari a $196, la più alta fino a quel punto); "TV Direct Response Campaign" ($1M, alta acquisizione/bassa retention, budget contenuto coerentemente); "Protect you in Emergency" (dud) confermata per il secondo anno con budget minimo ($500K).
- Nuovi clienti 730.455 (massimo della simulazione), uscite 106.087 (2,0%, lieve peggioramento vs Anno 8 ma tra i migliori valori), clienti finali 5.880.241, ROMI 2,45, il migliore dell'intera simulazione.
- Nessuna nuova regressione calcolata in questo anno.
- Miglior anno per coerenza fra scelte di campagna e condizioni indicate dalle note (CLV, fase del ciclo competitivo).

## Utilizzo delle regressioni
Su 9 anni e decine di scatterplot esaminati nella tab Details, solo 4 regressioni multilineari risultano effettivamente calcolate (due nell'Anno 1, una nell'Anno 5, una nell'Anno 8); nella maggior parte degli anni (2, 3, 4, 6, 7, 9) il menu "Regression Equation" resta impostato su "select" e il pannello "Impact per Dollar Spent" mostra valore 0, segno che l'equazione non è stata generata. Non è presente alcuno screenshot riconducibile alla tab di A/B testing. Le regressioni effettivamente calcolate contengono spunti utili (es. spillover di Branded Search Impressions su Unbranded Search nell'Anno 5; impatto marginale elevato di TV sui nuovi clienti nell'Anno 8) ma non risultano sistematicamente riutilizzate per orientare le decisioni degli anni successivi, come raccomandato dalle note (punti 9-10): le squadre di maggior successo usano le regressioni per isolare l'effetto dei canali, le validano con test A/B e riutilizzano i risultati anno per anno. Qui l'evidenza suggerisce che le decisioni siano state guidate soprattutto dall'osservazione dei risultati aggregati (ROMI, clienti netti) piuttosto che da stime quantitative dell'effetto dei singoli canali.

## Punti di forza
- Capacità di correzione dopo i cali di ROMI: recupero netto dopo il crollo dell'Anno 2 (0,39→1,53 in un anno) e dopo quello dell'Anno 6 (0,92→1,77).
- Scelte di campagna coerenti con le teaching notes negli anni cruciali: "New Member Price Discount" (Anno 1), "Message Customers with Tips and Ideas" (Anni 3-4), "Sign up a Friend" (Anni 5-7), "Goals with Friends" (Anno 8), "Fitness and Diet Recommendations"/"Loyalty Points" nell'Anno 9 con condizione CLV verificata.
- Miglioramento marcato e continuo del tasso di uscita e del ROMI negli Anni 7-9 (ROMI 1,77→1,98→2,45), in coincidenza con lo scenario competitivo, quando le note raccomandano un focus più marcato sulla retention.

## Aspetti migliorabili
- Uso molto limitato della tab Details: solo 4 regressioni calcolate su 9 anni, nessun test A/B osservabile; le decisioni non sono sistematicamente supportate da evidenza causale o correlazionale.
- Azzeramento completo di TV per tre anni consecutivi (Anni 4-6), in contrasto con il principio secondo cui TV alimenta l'efficacia del paid search branded; la reintroduzione (Anni 7-9) è tardiva rispetto al periodo di massima efficacia dell'acquisizione (Anni 2-6).
- Finanziamento ricorrente di campagne indicate dalle note come inefficaci ("Find Nearby Friends" per tre anni, "Expand to Canadian Market", "Protect you in Emergency" per due anni), con impatto probabile sui cali di ROMI osservati.
- Obiettivo di crescita del 200% non raggiunto (194% effettivo) e ROMI medio (1,5) sotto la soglia obiettivo di 2,5, pur in linea con il livello "realistico" indicato dalle note.

## Conclusione
Lo studente ha mostrato una traiettoria in miglioramento, con un percorso iniziale instabile (Anni 2 e 6) seguito da una fase finale (Anni 7-9) più solida e meglio allineata alle indicazioni delle teaching notes, in particolare nella scelta delle campagne di retention nello scenario competitivo. Il limite principale resta l'uso marginale degli strumenti di analisi quantitativa: la tab Details è stata perlopiù esplorata visivamente senza generare stime sistematiche, e non risultano test A/B, per cui le decisioni sembrano basate soprattutto su intuizione e osservazione dei risultati aggregati piuttosto che su evidenza statistica rigorosa.
