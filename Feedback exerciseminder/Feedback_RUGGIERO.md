# Feedback sulla simulazione – ExerciseMinder RUGGIERO

## Valutazione complessiva
La cartella contiene 33 screenshot (34 file totali includendo il file di sistema .DS_Store, escluso dal conteggio), tutti letti in ordine cronologico. Il set copre l'intero arco Anno 1-Anno 9, sia nelle schermate di decisione/risultato per anno sia nella dashboard finale riepilogativa (Campaign Performance, Customer Acquisition and Retention, Campaign Engagement, CLV, ROMI, Weekly Data). La base clienti cresce da 2.000.000 a 6.333.773 (+216,7%), superando l'obiettivo dichiarato del 200%. Il ROMI medio finale è 2,1 (sopra la soglia "realistica" di 1,5, ma sotto l'obiettivo di 2,5), con un andamento annuale molto variabile: 1,42 - 1,76 - 2,08 - 1,82 - 1,63 - 1,65 - 2,59 - 2,63 - 2,82. La scelta delle campagne è nel complesso ben allineata alle teaching notes (evitati quasi tutti i "dud" indicati), ma la regressione è stata utilizzata solo in tre anni (1, 5, 6) e non risultano test A/B in nessuna delle 33 schermate.

## Analisi anno per anno

### Anno 1
- "New Member Price Discount" e "Remarketing to Website Visitors", $5M ciascuna, split uniforme 20% su tutti i canali; risultati: 454.534 nuovi clienti, uscite 83.267 (4,2%), 2.371.267 clienti.
- Split uniforme comprensibile in assenza di storico; nella stessa sessione lo studente esplora 8 regressioni (semplici e multilineari) sulla tab Details, incluse due equazioni multilineari effettivamente stimate (impatto TV 0,05, Unbranded 0,03 su nuovi clienti; coefficienti quasi nulli/negativi sugli abbandoni).
- Punto notevole: la regressione TV vs Nuovi Clienti mostra un impatto per dollaro di 0,44, molto più alto di Email (0,03); questa evidenza non verrà tradotta in un aumento della quota TV negli anni successivi.

### Anno 2
- "New Member Price Discount" $7,5M (split 5/32/6/6/51 TV/FB/Unbr/Br/Email) e "Bike to Work" $2,5M (stesso split); risultati: 525.880 nuovi clienti, uscite 101.878 (4,3%), 2.795.269 clienti.
- Coerente con le note (Anno 2: "new member price discount" indicato come vincitore netto per l'acquisizione); nessuna regressione visibile per quest'anno.
- Lo spostamento del budget verso Email (51%) a scapito di TV (5%) non trova riscontro nell'evidenza regressiva raccolta l'anno precedente.

### Anno 3
- "New Member Price Discount" $7M e "Message Customers with Tips and Ideas" $3M (split 11/17/11/11/50); risultati: 583.409 nuovi clienti, uscite 99.353 (3,6%, in miglioramento), 3.279.325 clienti. ROMI 2,08, il migliore fino a quel punto.
- Scelta ben allineata alle note (entrambe indicate come forti per l'anno; evitato il "dud" "emphasize benefits of healthy lifestyle").
- Nessuna regressione eseguita per confermare l'allocazione tra canali in questo anno.

### Anno 4
- Solo "Message Customers with Tips and Ideas", $10M, split 8/30/7/15/40; risultati: 568.665 nuovi clienti, uscite 102.479 (3,1%), 3.745.511 clienti. ROMI 1,82 (in calo rispetto all'Anno 3).
- Abbandono di "New Member Price Discount" pur restando negli anni di acquisizione (2-6): scelta plausibile vista la duplice efficacia della campagna scelta secondo le note, ma la concentrazione dell'intero budget su un'unica campagna aumenta il rischio se la stima è imprecisa.
- Nessuna regressione a supporto della decisione.

### Anno 5
- "Sign up a Friend" $7M e "Features Appealing to Fitness-oriented Customers" $3M (split 7/29/7/7/50); risultati: 572.389 nuovi clienti, uscite 120.703 (3,2%, aumento in valore assoluto), 4.197.197 clienti. ROMI 1,63 (in calo).
- Scelte coerenti con le note (vincitore dell'anno + opzione di retention); evitato correttamente il "dud" "find nearby friends".
- Ripresa dell'attività di regressione: analisi su Email, TV, Facebook, Branded/Unbranded vs Nuovi Clienti, con impatti quasi nulli o negativi (Email -0,01), segnale di effetti diretti deboli non seguito da un ridisegno del budget.

### Anno 6
- Tre campagne in parallelo: "Sign up a Friend" $6,5M, "Features Appealing to Fitness-oriented Customers" $2,5M, "It's Easy to Get Started" $1M; risultati: 605.292 nuovi clienti, uscite 139.853 (3,3%, massimo assoluto), 4.662.637 clienti. ROMI 1,65.
- La proliferazione a tre campagne simultanee, in un anno con ROMI ancora basso, suggerisce una dispersione di budget non giustificata da evidenza quantitativa.
- Regressioni continuate (Email, Facebook, TV, Branded, Unbranded vs Nuovi Clienti, Unbranded vs Nuovi Clienti) con impatti pressoché nulli su quasi tutti i canali: risultato coerente con le note (effetto diretto debole dei singoli canali), ma non seguito da un test A/B per validare le interazioni, come raccomandato.

### Anno 7 (inizio scenario competitivo – SmartFit)
- "Sign up a Friend" $4,5M e "Popup Events in City Parks" $3M (split 8/28/8/8/48); risultati: 626.015 nuovi clienti, uscite 136.385 (2,9%, in miglioramento), 5.152.266 clienti. ROMI 2,59, il migliore fino a quel punto.
- "Popup Events in City Parks" corrisponde all'opzione indicata dalle note come la migliore dell'anno ("support your local park"); evitate correttamente "expand to Canadian market" e il ritorno puro sul price discount, entrambe segnalate come inefficaci in questo anno.
- Nessuna regressione eseguita in questo anno, nonostante l'inizio dello scenario competitivo renda la retention più critica: un'occasione persa per verificare quantitativamente l'effetto dei canali nel nuovo contesto.

### Anno 8
- "Goals with Friends" $6,5M e "Encourage Everyday Use" $2M (split 8/28/8/8/48 e 5/31/5/5/54); risultati: 684.104 nuovi clienti, uscite 115.640 (2,2%, ulteriore miglioramento), 5.720.730 clienti. ROMI 2,63.
- "Goals with Friends" è la campagna indicata dalle note come a maggior impatto per l'anno; evitate correttamente le tre opzioni segnalate come inefficaci (college campus outreach, fashionwear, protect you in emergency).
- Nessuna regressione osservata; la decisione appare basata sull'osservazione descrittiva dei risultati precedenti piuttosto che su un'analisi statistica aggiornata al contesto competitivo.

### Anno 9
- "Loyalty Points for Usage" $6,8M e "Renewal Discounts" $1,7M (split 7/28/7/7/51); risultati: 725.117 nuovi clienti (massimo della simulazione), uscite 112.075 (2,0%, il migliore tasso di retention), 6.333.773 clienti finali. ROMI 2,82, il massimo della simulazione.
- Scelta coerente con le note: "loyalty points for usage" è indicata come efficace solo se la CLV è già buona, condizione soddisfatta (CLV cumulativa $183 all'Anno 8, $193 all'Anno 9); evitate le campagne segnalate come inefficaci (fashionwear, protect you in emergency, TV direct response a bassa retention).
- Miglior anno della simulazione per coerenza decisione/risultato, ma anche qui senza supporto di regressione o A/B test.

## Utilizzo delle regressioni
La tab "details" è stata utilizzata solo in tre delle nove annate (Anno 1, Anno 5, Anno 6), con un totale di circa 17 grafici scatter/regressione esplorati, di cui solo due equazioni multilineari effettivamente stimate (entrambe nell'Anno 1). I risultati mostrano effetti diretti generalmente deboli dei singoli canali su nuovi clienti e abbandoni, coerentemente con il principio delle note secondo cui le regressioni servono soprattutto a generare ipotesi da validare con test A/B; tuttavia nessuno screenshot della cartella mostra un test A/B, né un confronto tra due configurazioni di budget sulla stessa campagna. Questa assenza costituisce una carenza metodologica rilevante: le decisioni sui canali risultano quindi basate su euristica e osservazione dei risultati aggregati, non su evidenza causale. Inoltre, l'unico segnale quantitativo forte raccolto (impatto TV per dollaro pari a 0,44 nell'Anno 1, contro 0,03 di Email) non è stato seguito da un aumento della quota TV negli anni successivi, che anzi si è stabilizzata su valori bassi (5-11%): un'incoerenza diretta tra analisi e decisione.

## Punti di forza
- Obiettivo di crescita clienti superato (+216,7% contro il 200% target).
- Selezione delle campagne quasi sempre allineata alle indicazioni delle teaching notes, con i "vincitori" annuali individuati correttamente (New Member Price Discount, Sign up a Friend, Popup Events in City Parks, Goals with Friends, Loyalty Points for Usage) ed evitamento sistematico dei "dud" segnalati.
- Miglioramento marcato della retention dall'Anno 7 in poi (tasso di uscita dal 3,3% al 2,0%), in coincidenza con l'inizio dello scenario competitivo, come raccomandato dalle note.
- Tre anni con analisi di regressione effettiva (Anno 1, 5, 6), incluse due stime multilineari con valori numerici concreti.

## Aspetti migliorabili
- Nessun test A/B osservabile in tutta la simulazione: le ipotesi generate dalle regressioni non sono mai state validate causalmente, contrariamente al principio delle note (punto 9).
- Uso della regressione limitato e non ripetuto negli anni cruciali (2, 3, 4, 7, 8, 9), incluso il periodo competitivo (Anno 7-9), dove sarebbe stata più utile per orientare lo spostamento verso la retention.
- Incoerenza tra l'evidenza regressiva sul forte impatto diretto di TV (0,44/$ nell'Anno 1) e l'allocazione di budget, che ha mantenuto TV sistematicamente sotto l'11% in tutti gli anni successivi.
- ROMI medio (2,1) sotto l'obiettivo di 2,5, con un tratto centrale (Anni 4-6, ROMI 1,82-1,63-1,65) penalizzato dalla proliferazione di campagne parallele (fino a tre nell'Anno 6) senza verifica quantitativa della loro efficienza incrementale.

## Conclusione
La partita mostra un buon istinto strategico nella scelta delle campagne, spesso coerente con le indicazioni delle teaching notes, e un miglioramento tangibile della retention nella fase competitiva, con il miglior risultato di ROMI e acquisizione proprio nell'ultimo anno. Il percorso resta però penalizzato dall'assenza di test A/B e da un utilizzo saltuario delle regressioni, che quando presenti non sono state pienamente sfruttate per orientare l'allocazione tra canali (caso TV). Il risultato finale è positivo in termini di crescita clienti, ma sotto l'obiettivo di ROMI, con margini di miglioramento nell'uso sistematico e continuativo degli strumenti analitici a disposizione.
