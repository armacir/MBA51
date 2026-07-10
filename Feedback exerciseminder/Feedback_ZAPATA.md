# Feedback sulla simulazione – ExerciseMinder ZAPATA

## Valutazione complessiva
Dati completi per tutti e 9 gli anni (decisioni, allocazioni di canale, risultati settimanali e finali). La customer base cresce da 2.000.000 a 5.766.730 clienti (+188%, vicino ma inferiore al target del 200%). Il ROMI medio dichiarato a fine gioco è 1,4, sotto la soglia "realistica" di 1,5 indicata dalle teaching notes e ben sotto il target di 2,5, pur con un ROMI di 2,16 nell'Anno 9 (il migliore dei 9 anni). Le regressioni (tab "details") sono state utilizzate solo negli Anni 1-3 (un tentativo lasciato incompleto), e non risultano screenshot di A/B testing in tutta la cartella: nella seconda metà del gioco, compresa la fase competitiva (Anni 7-9), le decisioni non sono supportate da alcuna analisi visibile.

## Analisi anno per anno

### Anno 1
- Campagne: "New Member Price Discount" e "Remarketing to Website Visitors", entrambe $5M con split piatto 20/20/20/20/20 tra i canali.
- Risultati: 454.534 nuovi clienti, 83.267 uscenti (4,2%), totale 2.371.267; ROMI 1,42.
- Nessuna regressione disponibile prima di questa decisione (anno di partenza, coerente con le teaching notes).
- Allocazione non differenziata: scelta ragionevole in assenza di dati storici, ma non ottimizzata per canale.

### Anno 2
- Campagne: "New Member Price Discount" (budget spostato su Facebook 35% ed Email 30%), "Promote Social Media Features", "Bike to Work" (minore).
- Risultati: 521.162 nuovi clienti, 96.477 uscenti (4,1%); ROMI sale a 1,75, il migliore fino a quel punto.
- Un tentativo di regressione (Email Impressions vs New Customers) risulta aperto ma con equazione non selezionata e output a 0: analisi iniziata e non completata.
- Il maggior peso su Facebook/Email coincide con il miglior ROMI, ma la decisione non è supportata da un'analisi conclusa.

### Anno 3
- Campagne: "New Member Price Discount" confermata, più "Emphasize Benefits of Healthy Lifestyle" (segnalata dalle teaching notes come poco efficace in questi anni).
- Risultati: 527.888 nuovi clienti (stabile), uscenti in aumento a 129.329 (4,6%, peggior retention fin qui); ROMI scende a 1,52.
- Due regressioni complete su tutti e 5 i canali (Exiting Customers; Website Visits): la TV mostra il coefficiente più alto sui Website Visits (0,06/$), coerente con l'effetto indiretto atteso dalle teaching notes; gli effetti diretti su Exiting Customers restano deboli per tutti i canali.
- Nonostante l'evidenza raccolta, la scelta di mantenere "Healthy Lifestyle" non riflette i risultati della regressione, che avrebbe suggerito di rafforzare TV/ricerca invece di ripetere una campagna debole.

### Anno 4
- Campagne: "Healthy Lifestyle" confermata una seconda volta, "Message Customers with Tips and Ideas" (buona per acquisizione e retention secondo le teaching notes), "10.000 Steps per Day Challenge".
- Risultati: nuovi clienti in calo a 431.843, uscenti 105.137 (3,3%); ROMI crolla a 0,81, il peggiore dei 9 anni.
- Nessuna regressione eseguita per orientare questa decisione.
- Ripetere una campagna già segnalata come debole nell'Anno 3, senza verifica, è incoerente con un approccio basato sui dati.

### Anno 5
- Campagne: "Sign up a Friend" (top pick secondo le teaching notes per Anni 5-6), "It's Easy to Get Started", "Features Appealing to Fitness-oriented Customers" (orientata a retention, come da teaching notes).
- Risultati: nuovi clienti risalgono a 553.116 (massimo fin lì), uscenti 124.585 (3,5%); ROMI recupera a 1,53.
- Nessuna nuova regressione dall'Anno 3.
- Buon allineamento con le teaching notes, ma il miglioramento sembra derivare da osservazione/intuizione più che da analisi.

### Anno 6
- Campagne: "It's Easy to Get Started" e "Features Appealing to Fitness-oriented Customers" confermate, più "Reach out to Non-Exercisers" (non citata nelle teaching notes).
- Risultati: nuovi clienti scendono a 510.061, uscenti salgono a 154.040 (3,9%); ROMI scende a 0,95.
- Nessuna regressione eseguita; non risulta un'analisi di ciò che aveva funzionato nell'Anno 5.
- Il calo di risultati senza adattamento della strategia conferma l'assenza di un ciclo di apprendimento basato sui dati.

### Anno 7 (inizio scenario competitivo – SmartFit)
- Campagne: "Expand to Canadian Market" (segnalata come inefficace) e "New Member Price Discount" (meno efficace in questo anno che nell'Anno 2, secondo le teaching notes); nessuna campagna orientata a retention nonostante l'ingresso del competitor.
- Risultati: nuovi clienti 538.159, uscenti 162.938 (massimo assoluto dei 9 anni, 3,8%); ROMI 1,01.
- Nessuna regressione o altra analisi a supporto.
- È l'anno di maggiore divergenza dalle teaching notes: non viene adottato lo spostamento verso la retention raccomandato proprio a partire da questo anno, e i risultati (massima perdita clienti, ROMI debole) lo confermano.

### Anno 8
- Campagne: "Encourage Everyday Use", "Goals with Friends" (top pick retention secondo le teaching notes), "Protect You in Emergency" (segnalata come inefficace).
- Risultati: nuovi clienti 642.398 (massimo fin lì), uscenti scendono a 130.835 (2,8%, netto miglioramento); ROMI sale a 1,83.
- Nessuna regressione a supporto, ma la scelta di "Goals with Friends" è coerente con le teaching notes e coincide con il miglioramento di retention e ROMI.
- Corretto reindirizzo verso la retention, anche se non basato su analisi documentata.

### Anno 9
- Campagne: "Loyalty Points for Usage" (efficace solo se la CLV è già buona, condizione soddisfatta dato il trend di CLV in crescita dall'Anno 7), "Renewal Discounts" (retention), "TV Direct Response Campaign" (alta acquisizione/bassa retention, usata come complemento).
- Risultati: nuovi clienti 705.007 (massimo assoluto), uscenti 130.830 (2,5%, minimo assoluto); ROMI 2,16, il migliore dei 9 anni ma ancora sotto il target di 2,5.
- Nessuna regressione o A/B test a supporto della logica CLV/loyalty.
- Miglior anno del gioco per allineamento a più principi delle teaching notes contemporaneamente (retention-first con supporto acquisizione), ma senza evidenza analitica a giustificarlo.

## Utilizzo delle regressioni
Le regressioni sono state impostate solo tra Anno 1 e Anno 3: due riguardano gli effetti dei canali su Television/Website Visits, una su Exiting Customers, un tentativo (Email Impressions → New Customers) risulta lasciato incompleto (equazione non selezionata, output a 0), e due regressioni più complete precedono l'Anno 3 (Exiting Customers e Website Visits su tutti i 5 canali), da cui emerge un effetto della TV sui website visits coerente con le teaching notes. Da questo punto in poi, per gli Anni 4-9, non sono più visibili regressioni: proprio negli anni della fase competitiva (7-9), dove le teaching notes raccomandano il massimo rigore analitico, le decisioni non risultano supportate da alcuna evidenza statistica. Non sono presenti in nessuno screenshot analisi di tipo A/B testing: le decisioni successive all'Anno 3 appaiono quindi basate su osservazione descrittiva e intuizione, non su validazione causale, in contrasto con il principio delle teaching notes secondo cui le squadre di maggior successo combinano regressioni e test A/B in modo continuativo.

## Punti di forza
- Allineamento con le campagne indicate dalle teaching notes come vincenti negli Anni 5, 8 e 9 (Sign up a Friend, Features Appealing to Fitness-oriented Customers, Goals with Friends, Loyalty Points/Renewal Discounts), anni in cui ROMI e churn migliorano.
- Due regressioni ben strutturate intorno all'Anno 3, su tutti e 5 i canali, con un'interpretazione corretta dell'effetto indiretto della TV sui website visits.
- Traiettoria finale in miglioramento: ROMI da 0,95 (Anno 6) a 2,16 (Anno 9) e churn da 3,9% a 2,5%.
- Crescita clienti vicina al target (+188% contro il 200% richiesto).

## Aspetti migliorabili
- Assenza totale di A/B testing in tutti i 9 anni: nessuna validazione causale delle ipotesi, in contrasto con un principio chiave delle teaching notes.
- Interruzione dell'uso delle regressioni dopo l'Anno 3, proprio quando la fase competitiva (Anni 7-9) avrebbe richiesto la maggiore disciplina analitica.
- Anno 7 in chiara controtendenza rispetto alle teaching notes (campagne di sola acquisizione nonostante l'ingresso del competitor), con la peggior perdita assoluta di clienti dell'intero gioco.
- Ripetizione di campagne segnalate come deboli dalle teaching notes (Healthy Lifestyle in Anni 3-4, Protect You in Emergency in Anno 8) senza revisione dopo risultati insoddisfacenti.
- ROMI medio (1,4) sotto sia la soglia realistica (1,5) sia il target dichiarato (2,5).

## Conclusione
Il percorso mostra un miglioramento progressivo nella seconda metà del gioco, con il miglior risultato combinato (ROMI e retention) proprio nell'Anno 9, ma l'impianto analitico resta debole: le regressioni sono state abbandonate dopo l'Anno 3 e l'A/B testing non è mai stato utilizzato, lasciando le decisioni degli anni più critici (in particolare l'Anno 7, la fase competitiva) senza supporto evidenziale. La crescita clienti si avvicina al target, ma il ROMI medio resta sotto la soglia ritenuta realistica dalle teaching notes.
