# Feedback sulla simulazione – ExerciseMinder RANGAN

## Valutazione complessiva
La cartella contiene 9 anni completi di decisioni e risultati, più le schede "Weekly Detail/Details" (regressioni) e i dashboard finali. La customer base cresce da 2.000.000 a 6.121.112 clienti (+206%, sopra l'obiettivo del 200%), con ROMI medio finale 1,7 (Final Game Results), inferiore al target 2,5 ma nell'intervallo "realistico" indicato dalle teaching notes (≥1,5). Le scelte di campagna sono spesso coerenti con le indicazioni delle teaching notes (TN), ma l'uso di analisi rigorose è parziale: la scheda regressioni è stata aperta solo per gli Anni 1-3, e nella maggior parte dei pannelli l'equazione resta non selezionata ("select"); nessuno screenshot di A/B testing è presente nell'intera cartella.

## Analisi anno per anno

### Anno 1
- Due campagne, budget totale $10M (New Member Price Discount $5M, Remarketing $5M), allocazione uniforme 20% su tutti i canali.
- Risultati: 454.534 nuovi clienti, uscite 4,2%, totale 2.371.267 clienti, ROMI 1,42.
- L'allocazione uniforme è comprensibile in assenza di dati storici.
- Scheda regressioni aperta ma equazione mai selezionata (valori "Impact per Dollar Spent" a placeholder/0): nessuna interpretazione effettiva.
- Non avendo dati pregressi, sarebbe stato comunque utile impostare almeno una regressione per orientare l'Anno 2 (TN10).

### Anno 2
- New Member Price Discount $5M (spostamento verso branded/email 25/25), Remarketing $3M, Promote Social Media Features $2M.
- Risultati: 513.851 nuovi (+13%), uscite 4,1%, totale 2.787.136, ROMI 1,69.
- Scelta di NMPD come campagna principale coerente con le TN (vincitore acquisitivo dell'Anno 2); le altre due sono le opzioni più deboli, ma ricevono budget minori.
- Anche qui gli 8 pannelli di regressione restano su "select": nessuna equazione stimata nonostante gli scatterplot mostrati.
- Manca ancora un collegamento esplicito tra analisi e decisione.

### Anno 3
- NMPD $6M (torna a distribuzione uniforme), Message Customers with Tips $2,5M, Emphasize Benefits of Healthy Lifestyle $1,5M.
- Risultati: 563.458 nuovi (+9,7%), uscite 3,8%, totale 3.245.879, ROMI 1,91 (miglior risultato fino a quel punto).
- Prima e unica applicazione di regressione multilineare nell'intera cartella: Facebook+Email→New Customers (impatto 0,02/0,02, coerente con l'effetto diretto debole di questi canali sull'acquisizione, TN3) e Facebook+TV→Email (impatto 0,45/0,40, effetto indiretto più marcato).
- L'interpretazione della direzione (basso impatto diretto) è corretta, ma il budget su "Healthy Lifestyle" (dud secondo TN) viene comunque aumentato rispetto all'anno precedente.

### Anno 4
- NMPD rimossa, Message Customers $4M, Emphasize Benefits $3,5M (aumentato), aggiunta 10.000 Steps Challenge $2,5M.
- Risultati: nuovi clienti in calo a 457.041 (-19%), ROMI crolla a 1,00 (minimo dell'intera simulazione); uscite migliorano a 3,1%.
- Rimuovere la campagna a maggior impatto acquisitivo e aumentare il budget su una campagna già segnalata dalla propria regressione dell'Anno 3 come poco efficace è incoerente con l'evidenza disponibile e coincide con il peggior ROMI del gioco.
- Nessuno screenshot di regressione per questo anno.

### Anno 5
- Sign up a Friend $4M, Reach out to Non-Exercisers $2,5M, Features Appealing to Fitness-oriented Customers $2M, It's Easy to Get Started $1,5M.
- Risultati: 535.579 nuovi (+17%), ROMI 1,33 (ripresa parziale), uscite 3,7%.
- "Sign up a Friend" è l'opzione a maggior impatto indicata dalle TN per gli Anni 5-6; "Features fitness-oriented" è correttamente orientata a retention.
- Nessuna regressione visibile a supporto della decisione.

### Anno 6
- Sign up a Friend $4,5M (unbranded search azzerato), Reach Non-Exercisers $2M, Features fitness $2M, Easy to Get Started $1,5M (60% email).
- Risultati: 585.128 nuovi (+9%), ROMI 1,53 in miglioramento, uscite stabili 3,7%.
- Crescente enfasi su email coerente col principio TN sulla retention via email.
- L'abbandono totale dell'unbranded search non è supportato da un'analisi esplicita dello spillover su branded (TN4); nessuna regressione disponibile per verificarlo.

### Anno 7 (scenario competitivo, comparsa SmartFit)
- Sign up a Friend ($5M+$2,5M), Popup Events in City Parks $2M (assimilabile a "support your local park", opzione migliore secondo TN), Expand to Canadian Market $0,5M (segnalata come inefficace dalle TN).
- Risultati: 684.462 nuovi (+17%), miglior retention del gioco (uscite 2,5%), ROMI 2,31 (picco).
- La scelta di Popup Events coincide con l'indicazione delle TN per l'Anno 7; il budget minimo su Canada limita il danno della scelta inefficace.
- Nessuna regressione o A/B test a supporto, nonostante l'importanza dichiarata dalle TN in questa fase competitiva.

### Anno 8
- Goals with Friends $4M (coerente con TN come opzione a maggior impatto), Encourage Everyday Use $3M (65% email), College Campus Outreach $1,5M, Fashionwear $1M, Protect you in Emergency $0,5M.
- Risultati: nuovi clienti in calo a 651.721 (-5%), ROMI scende a 1,81, uscite stabili 2,6%.
- Tre campagne su cinque (30% del budget) sono segnalate dalle TN come inefficaci; ciò può spiegare parte del calo di ROMI rispetto al picco dell'Anno 7.
- Nessuna evidenza analitica utilizzata.

### Anno 9
- TV Direct Response $4M (alta acquisizione/bassa retention, coerente con TN), Loyalty Points $3M e Fitness/Diet Recommendations $1,5M (efficaci solo con CLV già buona: CLV cumulativa $165 a fine Anno 8, la più alta della serie fino a quel punto), Renewal Discounts $1,5M.
- Risultati: 732.675 nuovi (+12%), ROMI 2,18 (secondo miglior anno), totale finale 6.121.112 clienti.
- Evitate le campagne "dud" (fashionwear, protect emergency) presenti l'anno precedente: miglioramento nella selezione.
- Nessuna regressione o A/B test disponibile per l'ultimo anno.

## Utilizzo delle regressioni
La scheda "Details"/regressioni è stata consultata solo per gli Anni 1-3; per gli Anni 4-9 non compare alcuno screenshot di analisi statistica. Anche negli anni consultati, la maggior parte dei pannelli resta con l'equazione non selezionata (dropdown su "select", valori a 0 o placeholder), segno che gli scatterplot sono stati osservati ma non elaborati in un modello. Solo nell'Anno 3 vengono effettivamente stimate due regressioni multilineari, i cui risultati (basso impatto diretto di Facebook/email sui nuovi clienti, impatto più alto di Facebook/TV sulle impressioni email) sono interpretati nella direzione corretta, ma la decisione dell'Anno 4 successivo (rimozione della campagna a maggior impatto, incremento di una campagna nota come debole) non riflette questa evidenza. Non è presente alcuno screenshot di A/B testing in tutta la cartella: mancano quindi test sperimentali per validare causalmente ipotesi come l'interazione Facebook×email, che le TN indicano come lo strumento più affidabile (TN9). Questa assenza rappresenta una carenza metodologica rilevante: le decisioni degli Anni 4-9 appaiono basate prevalentemente su osservazione descrittiva e intuizione piuttosto che su evidenza causale.

## Punti di forza
- Rispetto costante del vincolo di budget ($10M/anno) in tutti i 9 anni.
- Crescita della customer base del 206%, superiore all'obiettivo dichiarato del 200%.
- Scelta della campagna principale spesso coerente con le TN (NMPD Anno 2, Sign up a Friend Anni 5-7, Goals with Friends Anno 8, TV Direct Response Anno 9).
- Prima applicazione, seppure isolata (Anno 3), di un modello di regressione multilineare interpretato correttamente nella direzione.
- Spostamento progressivo del mix verso email/retention dagli Anni 6-9, coerente con l'indicazione delle TN per lo scenario competitivo.

## Aspetti migliorabili
- Nessun utilizzo dell'A/B testing in tutta la simulazione: manca l'evidenza causale raccomandata dalle TN.
- Uso della regressione limitato a 3 anni su 9, e per lo più con equazione non selezionata: analisi in gran parte non completata.
- Anno 4: rimozione della campagna a maggior impatto acquisitivo e aumento di budget su una campagna nota come debole, con conseguente crollo del ROMI a 1,00 (minimo del gioco).
- Persistente allocazione di budget (fino al 30% nell'Anno 8) su campagne segnalate dalle TN come inefficaci.
- Abbandono quasi totale del canale unbranded search dall'Anno 6 in poi, senza un'analisi esplicita dello spillover verso il branded search (TN4).

## Conclusione
Il gruppo raggiunge l'obiettivo quantitativo di crescita (206%) con un ROMI medio (1,7) nell'intervallo giudicato realistico dalle teaching notes ma sotto il target aspirazionale di 2,5. Le scelte di campagna riflettono spesso, ma non sempre, le indicazioni delle TN, con un episodio di evidente incoerenza nell'Anno 4. Il principale margine di miglioramento riguarda il metodo: l'analisi predittiva è stata usata solo parzialmente e quella prescrittiva (A/B testing) non risulta mai utilizzata, lasciando le decisioni degli anni centrali e finali senza un solido supporto causale.
