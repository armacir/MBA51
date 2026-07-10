# Feedback sulla simulazione – ExerciseMinder ALADE

## Valutazione complessiva
La cartella contiene 25 screenshot (24 immagini più il file di sistema .DS_Store, escluso dal conteggio), tutti letti. Il dataset copre l'intero arco di gioco, Anno 1-Anno 9, sia nelle schermate di decisione per anno sia nella dashboard finale riepilogativa (Campaign Performance, Customer Acquisition and Retention, Campaign Engagement, CLV, ROMI, Weekly Data per anno). La crescita clienti osservata è da 2.000.000 a 5.421.753 (+171%), sotto l'obiettivo dichiarato del 200%; il ROMI medio finale è 1,9 (sopra la soglia "realistica" di 1,5 indicata dalle teaching notes, ma sotto l'obiettivo di 2,5). La strategia di canale è caratterizzata da una concentrazione crescente su Email, con una progressiva marginalizzazione di TV e paid search (branded/unbranded), azzerati negli ultimi anni. Non risultano analisi di regressione realmente eseguite né test A/B: le decisioni appaiono guidate dall'osservazione dei risultati anno per anno piuttosto che da evidenza statistica.

## Analisi anno per anno

### Anno 1
- Due campagne ("New Member Price Discount", "Remarketing to Website Visitors"), $5M ciascuna, entrambe con split uniforme 20% su tutti i canali.
- Risultati: 454.534 nuovi clienti, 83.267 uscite (4,2%), 2.371.267 clienti a fine anno.
- Split uniforme comprensibile in assenza di dati storici, ma non riflette alcuna scelta strategica specifica.

### Anno 2
- Aggiunte "Promote Social Media Features" e "Bike to Work" accanto alle due campagne precedenti; il budget principale ("New Member Price Discount") sposta il 50% su Email.
- Nuovi clienti 485.811, uscite 95.283 (4,0%), clienti 2.761.795.
- Le teaching notes indicano "New Member Price Discount" come vincitore netto per l'acquisizione e le altre opzioni come deboli: lo studente le ha comunque finanziate tutte in parallelo, diluendo il budget invece di concentrarlo sulla campagna migliore.

### Anno 3
- "New Member Price Discount" azzera TV e Facebook (0%/0%), spostando tutto su Unbranded/Branded/Email; inclusa anche "Emphasize Benefits of Healthy Lifestyle", indicata dalle note come un "dud".
- Nuovi clienti 449.387 (in calo), uscite 120.791 (4,4%, peggiorate), clienti 3.090.391. ROMI annuale 2,40 (il più alto fino a quel punto, per effetto della riduzione della spesa totale).
- L'azzeramento di TV/Facebook nella campagna di acquisizione principale contrasta con il principio delle note secondo cui questi canali generano un forte effetto indiretto sul paid search branded.

### Anno 4
- "New Member Price Discount" viene abbandonata; budget concentrato su "Message Customers with Tips and Ideas" (70% Email) e due campagne minori.
- Nuovi clienti 426.608 (ulteriore calo), uscite 96.575 (3,1%, migliorate), clienti 3.420.425. ROMI 2,07.
- Coerente con le note nel valorizzare "tips and ideas" (buona sia per acquisizione sia retention), ma l'abbandono totale della leva di acquisizione più forte (price discount) non è giustificato da alcuna analisi visibile.

### Anno 5
- Cinque campagne simultanee, incluse "Sign up a Friend" (budget maggiore, $3,5M) e "Find Nearby Friends" ($250K), quest'ultima segnalata dalle note come un "dud".
- Nuovi clienti 489.352 (in ripresa), uscite 137.595 (4,0%, in peggioramento assoluto), clienti 3.772.182. ROMI 1,62 (in calo marcato).
- Scelta corretta di privilegiare "Sign up a Friend", ma la proliferazione di campagne parallele (incluso il dud) ha probabilmente eroso l'efficienza complessiva.

### Anno 6
- "Find Nearby Friends" viene eliminata; budget ridistribuito su quattro campagne, con Email sempre dominante (fino al 90% su "Features Appealing to Fitness-oriented Customers").
- Nuovi clienti 472.476 (lieve calo), uscite 159.009 (4,2%, il valore assoluto più alto della simulazione), clienti 4.085.649. ROMI 2,08 (recupero).
- Rimozione corretta del dud, ma la retention in valore assoluto continua a peggiorare nonostante l'enfasi su Email, canale indicato dalle note come efficace soprattutto per la retention.

### Anno 7 (inizio scenario competitivo – SmartFit)
- Introdotta "Popup Events in City Parks" (verosimilmente "support your local park", indicata come opzione migliore dell'anno) con budget consistente ($2,4M); reintrodotta "New Member Price Discount" (meno efficace in questo anno secondo le note) ed "Expand to Canadian Market" (nota come inefficace).
- Nuovi clienti 541.771 (il valore più alto fino a quel punto), uscite 132.174 (3,2%, migliorate), clienti 4.495.246. ROMI 1,85 (in calo nonostante il buon risultato di acquisizione, per l'aumento della spesa totale a ~$7,9M).
- Il finanziamento di una campagna nota come inefficace ("Expand to Canadian Market") in un anno in cui la retention diventa prioritaria rappresenta un'allocazione non ottimale.

### Anno 8
- "Goals with Friends" ($5M, 90% Email) correttamente enfatizzata (indicata dalle note come la più efficace per la retention in questo anno); ma finanziate in parallelo tre campagne segnalate come inefficaci ("Fashionwear", "Protect you in Emergency", "College Campus Outreach") per circa $2M complessivi.
- Nuovi clienti 547.562, uscite 95.249 (2,1%, il miglior tasso di retention della simulazione), clienti 4.947.559. ROMI 1,35, il valore più basso dell'intera partita.
- Il crollo del ROMI, nonostante la buona retention, è coerente con la spesa non necessaria sulle tre campagne inefficaci: nessuna evidenza di analisi che avrebbe permesso di evitarle.

### Anno 9
- Solo tre campagne, tutte in linea con le note ("Fitness and Diet Recommendations", "Loyalty Points for Usage", "Renewal Discounts"), efficaci in questo anno perché la CLV cumulativa aveva raggiunto $180 (da $90 dell'Anno 1); evitate le campagne note come inefficaci.
- Nuovi clienti 605.183 (massimo della simulazione), uscite 130.989 (2,6%), clienti finali 5.421.753. ROMI 2,54, il valore più alto della simulazione.
- Miglior anno per coerenza decisione/risultato: concentrazione di budget su poche campagne allineate alle indicazioni delle note, con risultato osservabile in termini di ROMI e crescita netta.

## Utilizzo delle regressioni
Nella cartella è presente un solo screenshot riconducibile alla tab "details" (scatter Television Impressions vs Television), ma il menu "Regression Equation" risulta impostato su "select" (nessuna equazione scelta) e l'output "Impact per Dollar Spent" mostra valore 0: non vi è evidenza che una regressione sia stata effettivamente costruita, interpretata o utilizzata per orientare le decisioni. Non sono presenti screenshot di test A/B. Questo costituisce una carenza metodologica rilevante rispetto alle indicazioni delle teaching notes (punti 9-10): le squadre di maggior successo usano le regressioni per isolare l'effetto dei canali e le combinano con test A/B per validare causalmente le ipotesi. Le scelte di canale osservate (spostamento progressivo e marcato verso Email, azzeramento di TV/paid search) sembrano quindi basate su intuizione e osservazione dei risultati aggregati anno per anno, non su stime quantitative dell'effetto dei singoli canali.

## Punti di forza
- Riduzione delle campagne "dud" nel tempo: eliminazione di "Find Nearby Friends" (Anno 6) ed evitamento nell'Anno 9 delle campagne note come inefficaci.
- Anno 9 concentrato su tre campagne coerenti con la CLV raggiunta, con il miglior ROMI (2,54) e la maggiore acquisizione netta della simulazione.
- Miglioramento del tasso di uscita percentuale negli anni 7-9 (dal 3,2% al 2,6%), in un periodo in cui le note segnalano l'aumento del rischio competitivo.

## Aspetti migliorabili
- Nessuna regressione conclusa né test A/B osservabile: le decisioni non sono supportate da evidenza causale o correlazionale, come raccomandato dalle note.
- Concentrazione crescente su Email a scapito di TV e paid search branded/unbranded (azzerati dall'Anno 9), in contrasto con il principio secondo cui TV/Facebook alimentano l'efficacia del paid search branded.
- Ricorrente finanziamento parallelo di campagne segnalate come inefficaci (Anni 2, 5, 7, 8), che ha probabilmente contribuito ai cali di ROMI osservati (in particolare 1,35 nell'Anno 8).
- Obiettivo di crescita del 200% non raggiunto (171% effettivo) e ROMI medio (1,9) sotto la soglia obiettivo di 2,5.

## Conclusione
Lo studente ha mostrato una capacità di correzione progressiva nel tempo, culminata in un ultimo anno coerente ed efficiente, ma il percorso complessivo è stato penalizzato dall'assenza di analisi quantitative (regressioni, A/B test) e da una concentrazione di canale che si discosta dai principi delle teaching notes su acquisizione e awareness. Il risultato finale, pur positivo in termini assoluti di crescita e ricavi, resta sotto gli obiettivi dichiarati di crescita clienti e ROMI.
