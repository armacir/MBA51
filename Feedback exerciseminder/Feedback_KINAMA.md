# Feedback sulla simulazione – ExerciseMinder KINAMA

## Valutazione complessiva
Lo studente ha completato tutti e 9 gli anni della simulazione, con dati leggibili per l'intero percorso (decisioni, allocazioni di budget, risultati). La customer base è cresciuta da 2.000.000 a 5.387.777 clienti (+169%), sotto l'obiettivo dichiarato del 200%. Il ROMI medio finale dichiarato è 1,1:1, inferiore sia alla soglia "realistica" di 1,5 sia all'obiettivo di 2,5 indicati dalle teaching notes. Il ROMI annuale è stato molto instabile, con un minimo di 0,51 nell'Anno 6 e un massimo di 1,64 nell'Anno 7. Il budget marketing è rimasto fisso a circa $10M ogni anno. Sono presenti alcune regressioni multilineari (tab "details", Anni 1, 5, 6, 7, 8) ma **non è presente alcuno screenshot riconducibile al tab di A/B testing** in tutta la cartella.

## Analisi anno per anno

### Anno 1
- Campagne: "New Member Price Discount" e "Remarketing to Website Visitors", $5M ciascuna, allocazione piatta 20% su tutti i canali.
- Risultati: 454.534 nuovi clienti, 83.267 uscenti (4,2%), ROMI 1,42.
- Il tab "details" è stato aperto (scatter per ciascun canale) ma nessuna equazione di regressione è stata selezionata (tutti i menu risultano su "select" e i grafici "Impact per Dollar Spent" restano vuoti): nessuna analisi predittiva effettivamente eseguita.
- "New Member Price Discount" è indicata dalle teaching notes come vincitore per l'acquisizione nell'Anno 2: usarla già dall'Anno 1 non è in contraddizione, ma l'allocazione uniforme tra canali non sfrutta alcuna evidenza, coerente con l'assenza di regressioni completate.

### Anno 2
- Campagne: si aggiungono "Bike to Work" e "Promote Social Media Features" a discount ($4M) e remarketing ($3,5M); allocazione di canale identica per tutte le campagne (18% TV, 10% Facebook, 21% Unbranded, 21% Branded, 30% Email).
- Risultati: nuovi clienti in leggero calo a 440.046, uscenti 95.343 (4,0%), ROMI 1,15 (in calo rispetto all'Anno 1).
- Nessuno screenshot di regressione per questo anno: la scelta di diluire il budget del discount (da $5M a $4M) su quattro campagne, incluse due indicate dalle teaching notes come deboli (remarketing, bike to work), non risulta supportata da alcuna analisi.
- Il calo di nuovi clienti a parità di budget totale suggerisce che la dispersione su più campagne non ha migliorato l'efficacia rispetto all'Anno 1.

### Anno 3
- Campagne: discount ridotto a $2M, "Message Customers with Tips and Ideas" ($3M), "Emphasize Benefits of Healthy Lifestyle" ($2M), "10.000 Steps per Day Challenge" ($3M); stessa allocazione di canale invariata dall'Anno 2.
- Risultati: nuovi clienti 456.874, uscenti 88.908 (3,3%), ROMI 1,21 (lieve recupero).
- "Message customers with tips and ideas" è indicata come buona sia per acquisizione sia per retention: scelta corretta. "Emphasize Benefits of Healthy Lifestyle" è invece segnalata come poco efficace (dud): l'allocazione di $2M su questa campagna non è coerente con le teaching notes.
- Anche in questo anno non risultano screenshot di regressione: le scelte sembrano guidate dall'osservazione descrittiva dei risultati precedenti più che da un'analisi statistica.

### Anno 4
- Campagne: "Message Customers with Tips and Ideas" rafforzata a $5M, "10.000 Steps per Day Challenge" $4M, "Emphasize Benefits of Healthy Lifestyle" ridotta a $1M; allocazione di canale ancora identica (18/10/21/21/30).
- Risultati: nuovi clienti 461.306 (miglior anno del blocco 2-4), uscenti 96.373 (3,1%), ma ROMI in calo a 1,10.
- La riduzione del budget sulla campagna "dud" è un segnale positivo, coerente con un apprendimento osservazionale, anche se non risulta supportato da alcuna regressione documentata.
- L'allocazione di canale è rimasta identica per tre anni consecutivi (Anni 2-4): non emerge alcun adattamento del mix ai principi delle teaching notes su TV/Facebook come traino del paid search branded.

### Anno 5
- Cambio di strategia: cinque campagne ("It's Easy to Get Started", "Find Nearby Friends", "Sign up a Friend", "Features Appealing to Fitness-oriented Customers", "Reach out to Non-Exercisers") con allocazioni di canale differenziate per la prima volta.
- Risultati: nuovi clienti in calo a 446.923, uscenti in forte aumento a 128.876 (3,7%), ROMI in calo a 0,74.
- "Sign up a Friend", indicata dalle teaching notes come la migliore per gli Anni 5-6, riceve solo $1,5M, mentre "Find Nearby Friends" (dud secondo le teaching notes) riceve $1M: l'allocazione di budget non premia la campagna con il miglior potenziale atteso.
- In questo periodo il tab "details" mostra per la prima volta due regressioni multilineari effettivamente selezionate (nuovi clienti ed clienti uscenti in funzione di tutti e cinque i canali), ma i coefficienti risultano piccoli e non nettamente distintivi tra canali; non emerge un collegamento chiaro tra questi risultati e l'allocazione già decisa per l'anno.

### Anno 6
- Campagne: stesse cinque campagne dell'Anno 5, con budget e allocazioni di canale riviste, tra cui una forte concentrazione su TV/Facebook/Unbranded (30/30/30%) e branded search ridotto al 5% per tre campagne su cinque.
- Risultati: peggior anno della simulazione, ROMI 0,51, uscenti al livello massimo (135.041, 3,6%), nuovi clienti in ulteriore calo a 432.126.
- Le teaching notes indicano che l'investimento in TV/Facebook produce un forte effetto indiretto tramite il paid search branded: comprimere il branded search al 5% mentre si concentra budget su TV/Facebook/Unbranded appare incoerente con questo principio e può spiegare il crollo del ROMI.
- Anche in questo anno sono presenti due regressioni multilineari (nuovi clienti ed uscenti), ma senza evidenza che i risultati abbiano orientato la scelta di canale già effettuata.

### Anno 7
- Inizio scenario competitivo (SmartFit). Campagne: "Sign up a Friend" ($3M, 35% su Branded Search), "Expand to Canadian Market" ($2,5M), "New Member Price Discount" ($1,5M), "Popup Events in City Parks" ($3M, allocazione piatta 20%).
- Risultati: netto miglioramento, ROMI a 1,64 (massimo storico), uscenti in calo al 2,8%, nuovi clienti a 581.450 (massimo fino a quel punto).
- "Popup Events in City Parks" è assimilabile a "support your local park", indicata dalle teaching notes come la migliore opzione dell'Anno 7 per la retention: scelta corretta e ben finanziata ($3M). Al contrario, "Expand to Canadian Market" è segnalata come inefficace: l'allocazione di $2,5M su questa campagna appare in contrasto con l'evidenza delle teaching notes.
- Le regressioni multilineari eseguite in questo periodo mostrano per la prima volta un coefficiente Branded Search comparativamente più alto: l'aumento della quota Branded (fino al 35%) in alcune campagne è coerente con questa direzione, anche se non è possibile stabilire con certezza il nesso causale dai soli screenshot disponibili.

### Anno 8
- Campagne: "College Campus Outreach" ($1M), "Encourage Everyday Use" ($2M), "Fashionwear" ($2M), "Protect You in Emergency" ($2M), "Goals with Friends" ($3M).
- Risultati: nuovi clienti in calo a 521.218, uscenti 122.916 (2,7%), ROMI in calo a 1,01 rispetto al picco dell'Anno 7.
- "Goals with Friends" è indicata dalle teaching notes come la campagna di maggior impatto dell'Anno 8: correttamente finanziata con il budget più alto ($3M). Tuttavia $4M (40% del budget) sono stati allocati su due campagne segnalate come inefficaci ("Fashionwear" e "Protect You in Emergency"), oltre a "College Campus Outreach", anch'essa indicata come poco efficace.
- Il calo di ROMI rispetto all'Anno 7 è coerente con questa dispersione di budget su campagne a basso rendimento atteso.

### Anno 9
- Campagne: budget diviso in parti uguali ($1,667M ciascuna) su sei campagne — "Fashionwear", "Protect You in Emergency", "Fitness and Diet Recommendations", "Loyalty Points for Usage", "Renewal Discounts", "TV Direct Response Campaign".
- Risultati finali: 583.299 nuovi clienti (massimo storico), uscenti al minimo storico (125.952, 2,6%), ROMI 1,35, fatturato annuo $286.887.796 (massimo storico).
- Le teaching notes indicano che "Fitness and Diet Recommendations" e "Loyalty Points for Usage" sono efficaci solo se la CLV è già buona: la CLV cumulativa era salita a $155-156 nell'ultimo biennio, condizione compatibile con questa scelta. "Fashionwear" e "Protect You in Emergency" restano però segnalate come inefficaci, e vengono riproposte per il secondo anno consecutivo con budget invariato, senza segnali di apprendimento dai risultati deludenti dell'Anno 8.
- La spartizione in sei parti uguali, priva di gerarchia tra campagne forti e deboli, non riflette le indicazioni delle teaching notes su una concentrazione mirata del budget; il buon risultato finale sembra trainato più dalla crescita cumulata della customer base e della CLV che da un'allocazione ottimizzata.

## Utilizzo delle regressioni
Nel tab "details" dell'Anno 1 lo studente ha esplorato gli scatter plot per ciascun canale (impressioni vs nuovi clienti/clienti uscenti) ma non ha mai selezionato un'equazione di regressione: i menu restano su "select" e i grafici di impatto per dollaro speso risultano vuoti in tutti gli 11 pannelli osservati. Nessuno screenshot di regressione è presente per gli Anni 2, 3, 4 e 9. A partire dall'Anno 5 e fino all'Anno 8 compaiono regressioni multilineari effettivamente calcolate (equazioni con coefficienti su Email, Facebook, Television, Branded e Unbranded Search, sia per nuovi clienti sia per clienti uscenti), ma i coefficienti risultano spesso piccoli, con segni instabili tra un anno e l'altro, e non è possibile riscontrare negli screenshot un collegamento esplicito e documentato tra questi risultati e le allocazioni di canale adottate nell'anno successivo. **Non è presente alcuno screenshot riconducibile al tab di A/B testing**: questa è una carenza metodologica rilevante secondo le teaching notes, che indicano l'A/B testing come il complemento causale necessario alle regressioni (correlazionali) per validare ipotesi come l'interazione Facebook x Email. In assenza di test sperimentali, le decisioni restano basate prevalentemente su osservazione descrittiva dei risultati storici e su euristica.

## Punti di forza
- Selezione della campagna "vincitrice" indicata dalle teaching notes in almeno tre anni chiave (Anno 7 "Popup Events in City Parks", Anno 8 "Goals with Friends", con budget adeguatamente prioritizzato).
- Riduzione progressiva del tasso di clienti uscenti dal 4,2% (Anno 1) al 2,6% (Anno 9), in particolare dall'Anno 7 in poi, coerente con l'indicazione delle teaching notes di spostare il focus verso la retention nello scenario competitivo.
- Introduzione di regressioni multilineari effettive dall'Anno 5 in poi, dopo un primo anno in cui lo strumento era stato aperto ma non utilizzato.
- Recupero netto del ROMI nell'Anno 7 (da 0,51 a 1,64) in concomitanza con l'inizio dello scenario competitivo.

## Aspetti migliorabili
- Assenza totale di A/B testing per l'intera durata della simulazione: nessuna validazione causale delle ipotesi di canale.
- Allocazione di canale identica per tutte le campagne di uno stesso anno in più annualità (Anni 2-4), senza differenziazione neppure quando le campagne perseguivano obiettivi diversi (acquisizione vs retention).
- Investimenti ripetuti su campagne segnalate come inefficaci dalle teaching notes (Anno 3 "Emphasize Benefits of Healthy Lifestyle"; Anni 8 e 9 "Fashionwear" e "Protect You in Emergency", riproposte senza modifiche nonostante i risultati deludenti).
- Compressione del Branded Search al 5% nell'Anno 6 mentre si concentrava budget su TV/Facebook, in contrasto con il principio delle teaching notes sull'effetto indiretto di TV/Facebook sul paid search branded; coincide con il ROMI più basso della simulazione (0,51).
- Le regressioni effettuate non risultano tradotte in modo verificabile in decisioni di allocazione successive.

## Conclusione
Lo studente ha ampliato la customer base del 169%, sotto l'obiettivo del 200%, con un ROMI medio (1,1) inferiore sia alla soglia "realistica" di 1,5 sia all'obiettivo di 2,5 indicati dalle teaching notes. Il percorso mostra un'alternanza tra anni di recupero (Anno 7) e anni di forte calo di redditività (Anno 6), riconducibile in parte a scelte di allocazione tra campagne non sempre allineate alle indicazioni delle teaching notes e in parte all'assenza di un uso sistematico delle regressioni per orientare le decisioni. La principale area di miglioramento riguarda l'introduzione dell'A/B testing, del tutto assente in questa run, e un utilizzo più coerente e documentato delle regressioni multilineari già disponibili dall'Anno 5 in poi.
