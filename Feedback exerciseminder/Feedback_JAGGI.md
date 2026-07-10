# Feedback sulla simulazione – ExerciseMinder JAGGI

## Valutazione complessiva
La cartella contiene 32 screenshot che coprono tutti e 9 gli anni di gioco (decisioni, risultati, dashboard aggregate e alcune analisi di regressione). Non sono presenti screenshot del tab A/B testing in nessun anno: questa è una carenza metodologica rilevante, discussa più sotto. Il risultato finale è coerente con le teaching notes: ricavi totali $1.724.985.981, ROI medio 1,8:1, clienti finali 5.860.152 (crescita del 193% rispetto ai 2.000.000 iniziali, poco sotto il target del 200% ma in linea con la soglia "realistica" indicata dalla nota). Il ROMI annuale (1,42 - 0,48 - 1,29 - 1,23 - 1,93 - 1,81 - 1,95 - 2,11 - 2,68) mostra un andamento crescente nella seconda metà del gioco, con un crollo isolato nell'Anno 2 legato a una drastica riduzione di budget.

## Analisi anno per anno

### Anno 1
- Campagne: "New Member Price Discount" e "Remarketing to Website Visitors", $5M ciascuna, allocazione identica 20/20/20/20/20 su TV/Facebook/Unbranded/Branded/Email.
- Risultati: 454.534 nuovi clienti, uscita 4,2%, ROMI 1,42.
- Coerenza: l'allocazione paritaria non riflette alcuna ipotesi di canale; nonostante ciò il risultato è positivo, probabilmente per l'effetto della campagna price discount.
- Regressioni: eseguite 7 analisi (univariate e multilineari) su impatto di Facebook, Branded/Unbranded Search e Website Visits sui nuovi clienti; evidenza interessante: Facebook Impressions associato a +0,29 Website Visits per dollaro, e Website Visits è il principale driver nei modelli multilineari (coefficienti 0,91-0,96).
- Nota: le decisioni di Anno 1 precedono l'analisi (le regressioni sono state fatte a valle, sui dati dell'anno stesso), quindi non hanno potuto orientare le scelte di canale in questo primo anno.

### Anno 2
- Campagne: "Bike to Work" ($300K), "Remarketing to Website Visitors" ($300K), "Promote Social Media Features" ($200K) — budget totale crollato a $800K contro i $10M dell'Anno 1.
- Risultati: 180.196 nuovi clienti, uscita 4,9% (la più alta del gioco), ROMI 0,48 (il più basso registrato).
- Coerenza: le teaching notes indicano che in questa fase "new member price discount" è l'opzione vincente, mentre remarketing, bike to work e promote social features sono le opzioni più deboli; lo studente ha scelto proprio le opzioni deboli, riducendo drasticamente anche il budget.
- Nessuna regressione presente per questo anno: la decisione non risulta supportata da analisi.
- Cosa sarebbe stato opportuno: mantenere un budget comparabile e privilegiare la campagna price discount, come indicato dalla nota.

### Anno 3
- Campagne: "Message Customers with Tips and Ideas" x2 ($5M ciascuna), allocazione 0/0/25/25/50 (TV/FB azzerati, focus su email e search).
- Risultati: 449.058 nuovi clienti, uscita 3,1%, ROMI 1,29 — forte recupero rispetto all'Anno 2.
- Coerenza: la scelta corrisponde esattamente alla campagna indicata dalla teaching note come efficace sia per acquisizione sia per retention in questa fase; il ripristino del budget a $10M accompagna il miglioramento dei risultati.
- Nessuna regressione documentata per questo anno.
- Punto critico: l'azzeramento di Facebook contraddice l'evidenza di Anno 1 (Facebook → Website Visits, impatto 0,29), che invece suggeriva di mantenere investimento sul canale.

### Anno 4
- Campagne: "Message Customers with Tips and Ideas" ($5M) e "10.000 Steps per Day Challenge" ($5M); Facebook reintrodotto solo al 15% in una campagna, TV assente.
- Risultati: 462.978 nuovi clienti, uscita 3,1%, ROMI 1,23 (lieve calo rispetto all'Anno 3 pur con budget e volumi simili).
- Regressioni: 6 analisi, comprensive sia di driver di acquisizione (Email, Facebook, Branded/Unbranded Search → New Customers) sia — aspetto positivo — di un modello sul lato retention (Facebook + Website Visits → Exiting Customers, impatto quasi nullo, 0,00).
- Coerenza: l'analisi copre correttamente sia acquisizione sia retention, in linea con l'approccio raccomandato dalle teaching notes, anche se il calo di ROMI non sembra tradotto in un aggiustamento esplicito di allocazione.
- "10.000 Steps per Day Challenge" non è tra le campagne esplicitamente valutate nella nota per questi anni: non è possibile giudicarne l'efficacia specifica sulla sola base dei dati disponibili.

### Anno 5
- Campagne: "Sign up a Friend" ($4M e $3M) e "It's Easy to Get Started" ($3M); TV reintrodotta marginalmente (5-20%).
- Risultati: 588.536 nuovi clienti, uscita 3,6%, ROMI 1,93 — salto netto rispetto all'Anno 4.
- Coerenza: "sign up a friend" è indicata dalla nota come l'opzione più performante in questa fase; la scelta è coerente e i risultati lo confermano.
- Nessuna regressione presente per questo anno: la decisione sembra basata sull'osservazione dei risultati storici più che su un'analisi statistica dedicata.
- Il CLV dei nuovi clienti scende ($196 contro $342-346 di Anni 3-4), segnale che l'acquisizione via referral porta clienti di qualità inferiore — non commentato né seguito da un'analisi specifica.

### Anno 6
- Campagne: "Sign up a Friend" ($5M) e "It's Easy to Get Started" ($5M) — strategia sostanzialmente confermata rispetto all'Anno 5.
- Risultati: 605.098 nuovi clienti, uscita 3,8% (in peggioramento), ROMI 1,81 (lieve calo rispetto a 1,93).
- Regressioni: 2 analisi presenti (Unbranded e Branded Search Impressions → New Customers) ma entrambe senza equazione selezionata e con impatto praticamente nullo (-0,01 e 0,00): l'analisi risulta incompleta e non ha prodotto un'evidenza utilizzabile.
- Coerenza: la continuità strategica è positiva (principio delle teaching notes sul "goodwill" cumulativo), ma il peggioramento dell'uscita clienti non risulta indagato con l'analisi disponibile.

### Anno 7 (inizio scenario competitivo)
- Campagne: "Sign up a Friend" ($4,5M), "Popup Events in City Parks" ($4M), "Expand to Canadian Market" ($1,5M).
- Risultati: 611.357 nuovi clienti, uscita 2,2% (miglioramento marcato rispetto al 3,8% dell'Anno 6), ROMI 1,95.
- Coerenza: "Popup Events in City Parks" corrisponde alla campagna orientata alla retention indicata dalla nota come migliore opzione dell'anno (equivalente a "support your local park"); la scelta è coerente e il calo dell'uscita clienti lo conferma.
- Punto critico: $1,5M (15% del budget) destinati a "Expand to Canadian Market", esplicitamente segnalata dalla nota come inefficace in questo anno — risorse allocate a un'opzione debole.
- Nessuna regressione o A/B test documentati per questo anno, nonostante l'inizio dello scenario competitivo renda l'analisi della retention particolarmente rilevante.

### Anno 8
- Campagne: "Goals with Friends" ($4,5M), "Encourage Everyday Use" ($4M), "Protect You in Emergency" ($1,5M).
- Risultati: 657.777 nuovi clienti, uscita 2,1%, ROMI 2,11.
- Coerenza: "Goals with Friends" è la campagna indicata dalla nota come la più efficace sulla retention in questo anno — scelta corretta; tuttavia il 15% del budget è ancora destinato a "Protect You in Emergency", segnalata come inefficace.
- Nessuna regressione o A/B test presenti: la decisione non risulta supportata da analisi dell'anno.

### Anno 9
- Campagne: "Loyalty Points for Usage" ($5M) e "Fitness and Diet Recommendations" ($5M).
- Risultati: 754.010 nuovi clienti, uscita 1,8% (la più bassa del gioco), ROMI 2,68 (il migliore dell'intero percorso).
- Coerenza: entrambe le campagne sono indicate dalla nota come efficaci in quest'anno a condizione che il CLV sia già buono; il CLV cumulativo raggiunge $201 (da $90 dell'Anno 1), condizione soddisfatta, e i risultati lo confermano.
- Nessuna regressione o A/B test presenti per l'ultimo anno.

## Utilizzo delle regressioni
Le regressioni sono presenti solo per 3 dei 9 anni (Anno 1, Anno 4, parzialmente Anno 6), e mancano del tutto per Anni 2, 3, 5, 7, 8 e 9. Le analisi di Anno 1 e Anno 4 sono relativamente complete (univariate e multilineari, incluso un modello sulla retention in Anno 4), ma quelle di Anno 6 risultano incomplete (equazione non selezionata, impatto vicino a zero). Non sono presenti screenshot del tab A/B testing in nessun anno: mancano quindi test causali a supporto delle decisioni, in particolare negli anni dello scenario competitivo (7-9) dove la nota raccomanda la massima attenzione alla retention. Le decisioni sembrano guidate soprattutto dall'osservazione dei risultati storici (ROMI, uscita clienti) più che da un'analisi statistica sistematica riportata anno su anno, contrariamente al comportamento delle squadre di maggior successo descritto nelle teaching notes.

## Punti di forza
- Scelta delle campagne coerente con le teaching notes in 6 dei 9 anni (Anno 1, 3, 5, 6, 8, 9), incluse le campagne "vincenti" indicate per ciascuna fase (sign up a friend, message customers with tips, goals with friends, loyalty points/fitness recommendations).
- Miglioramento marcato della retention dall'Anno 7 in poi (uscita clienti da 3,8% a 1,8%), coerente con lo spostamento di focus raccomandato nello scenario competitivo.
- Analisi di regressione relativamente approfondita in Anno 1 e Anno 4, incluso un modello dedicato alla retention (Anno 4).

## Aspetti migliorabili
- Assenza totale di A/B testing in tutti i 9 anni: le decisioni restano a livello correlazionale, senza validazione causale.
- Analisi di regressione assenti in 6 dei 9 anni e incomplete nell'Anno 6; nessuna registrazione sistematica dei risultati da riutilizzare negli anni successivi.
- Riduzione drastica del budget nell'Anno 2 (da $10M a $800K) associata alla scelta di campagne esplicitamente indicate come deboli, con il ROMI più basso del gioco.
- Allocazione ricorrente di una quota di budget (10-15%) su campagne segnalate dalla nota come inefficaci (Expand to Canadian Market in Anno 7, Protect You in Emergency in Anno 8).
- Uso discontinuo di TV e Facebook nonostante l'evidenza di Anno 1 sul loro ruolo indiretto (Facebook → Website Visits, impatto 0,29): in più anni (3, 4, 6, 9) i due canali risultano azzerati o quasi.

## Conclusione
Il percorso mostra una traiettoria in miglioramento, con scelte di campagna nella seconda parte del gioco generalmente coerenti con le teaching notes e un ROMI finale (2,68) e una retention (1,8% di uscita) tra i migliori dell'intero periodo. Il principale limite è metodologico: la scarsità di regressioni oltre gli Anni 1 e 4 e la totale assenza di A/B testing indicano che le decisioni, pur spesso corrette nel merito, non sono state sistematicamente supportate da analisi dei dati rigorosa come raccomandato dalle teaching notes.
