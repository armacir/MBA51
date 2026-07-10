# Feedback sulla simulazione – ExerciseMinder ALVES DE MORAIS

## Valutazione complessiva
La cartella contiene 24 screenshot che coprono l'intero arco della simulazione (Anno 1-9), tutti tratti da dashboard descrittive (Campaign Performance, Customer Acquisition/Retention, Campaign Engagement, CLV, ROMI, Weekly Detail per anno). Nessuno screenshot mostra la tab "details" (regressioni) né la tab A/B testing: le decisioni risultano quindi basate su osservazione descrittiva anno per anno, non su analisi statistica. Il risultato finale è una crescita clienti da 2.000.000 a 6.372.086 (+218,6%, sopra l'obiettivo del 200%), con un ROMI medio di 1,9, superiore alla soglia "realistica" di 1,5 indicata dalle teaching notes ma inferiore al target aspirazionale di 2,5. Il ROMI annuo è oscillato tra 1,42 e 2,24, con un calo evidente negli Anni 4-6 e un recupero negli Anni 7-9, in coincidenza con uno spostamento verso campagne di retention.

## Analisi anno per anno

### Anno 1
- Baseline: due campagne identiche ($5M ciascuna, allocazione uniforme 20% su tutti i canali). 454.534 nuovi clienti, uscita 4,2%, ROMI 1,42 (minimo dell'intera simulazione).
- Coerente con un anno di calibrazione senza dati pregressi; nessuna regressione disponibile né necessaria in questa fase.
- Impostazione di partenza ragionevole; nessun margine di miglioramento specifico trattandosi dell'anno di taratura.

### Anno 2
- "New Member Price Discount" ($6,5M, mix diversificato TV10/FB40/Unbranded5/Branded20/Email25) più due campagne minori. 565.223 nuovi clienti, ROMI 2,06, uscita 4,3%.
- Scelta coerente con le teaching notes (campagna vincente per l'acquisizione in Anno 2); nessuna regressione citata a supporto.
- Ha funzionato la diversificazione del budget su più canali (principio 8); da migliorare la documentazione dell'analisi a supporto dell'allocazione.

### Anno 3
- Confermata "New Member Price Discount" e aggiunta "Message Customers with Tips and Ideas" ($3,5M, 60% email). 601.738 nuovi clienti, uscita 3,2%, ROMI 2,24 (massimo della simulazione).
- Scelta pienamente coerente con le teaching notes (campagna efficace sia per acquisizione sia per retention in Anni 3-4); nessuna regressione utilizzata.
- Il picco di ROMI conferma l'efficacia della combinazione; nessuna criticità rilevante in questo anno.

### Anno 4
- Stesse due campagne, ma TV e paid search unbranded azzerati (0% budget, impressioni nulle in dashboard). Nuovi clienti scendono a 550.920, ROMI crolla a 1,66 nonostante CLV per nuovo cliente in forte crescita ($336).
- Incoerenza rilevante: l'azzeramento di TV/unbranded contraddice il principio di spillover TV/Facebook → paid search branded/unbranded; il calo di clienti e ROMI è coerente con tale previsione. Nessuna regressione usata per motivare il taglio.
- Ha funzionato l'aumento della CLV; sarebbe stato opportuno mantenere una quota minima di TV/unbranded per l'effetto awareness.

### Anno 5
- "Sign up a Friend" (vincitore indicato per Anni 5-6) insieme a "It's Easy to Get Started", al dud "Find Nearby Friends" e a "Features Appealing to Fitness-oriented Customers". 573.768 nuovi clienti, uscita 3,6%, ROMI 1,54 (minimo insieme all'Anno 6).
- Parzialmente incoerente: il mantenimento del dud "Find Nearby Friends" ha probabilmente diluito l'efficacia del budget; nessuna regressione a supporto della selezione.
- Ha funzionato la reintroduzione parziale di TV; da eliminare "Find Nearby Friends" a favore di "Sign up a Friend".

### Anno 6
- Confermate "Sign up a Friend" e "It's Easy to Get Started"; "Find Nearby Friends" mantenuto con budget aumentato ($1,5M → $2M). 605.677 nuovi clienti (recupero), ma uscita ancora in peggioramento (3,7%), ROMI 1,57.
- Incoerenza: l'aumento di budget su una campagna già poco efficace indica una decisione non supportata da analisi dei risultati pregressi; nessuna regressione utilizzata.
- Ha funzionato la ripresa dei nuovi clienti; da abbandonare "Find Nearby Friends" invece di rafforzarlo.

### Anno 7 (inizio scenario competitivo)
- "Popup Events in City Parks" (assimilabile a "support your local park", opzione migliore indicata per l'Anno 7), "New Member Price Discount", "Sign up a Friend" e "Expand to Canadian Market" (segnalata come inefficace). Nuovi clienti 645.243, uscita migliora nettamente a 2,6%, ROMI 1,89.
- Coerenza parziale: la campagna orientata alla comunità/parco è allineata con lo spostamento verso la retention richiesto dallo scenario competitivo, confermato dal calo del tasso di uscita; il mantenimento della campagna canadese non è supportato dall'evidenza. Nessuna regressione utilizzata.
- Ha funzionato lo spostamento di enfasi verso la retention; da eliminare la campagna di espansione canadese.

### Anno 8
- "Goals with Friends" (indicata come la più efficace, budget più alto $6M, 65% Facebook) insieme a "Encourage Everyday Use", "Protect you in Emergency" e "Fashionwear" (le ultime due segnalate come inefficaci). Nuovi clienti 689.032, uscita 2,1% (miglior risultato fino a quell'anno), ROMI 2,15.
- Coerenza buona sulla campagna principale; il budget congiunto ($1,5M) sulle due campagne "dud" non è giustificato dai risultati attesi. Nessuna regressione a supporto.
- Ha funzionato la concentrazione di budget su "Goals with Friends"/Facebook; da eliminare le due campagne a basso rendimento.

### Anno 9
- "Loyalty Points for Usage" e "Fitness and Diet Recommendations" (efficaci secondo le teaching notes solo con CLV già buona: la CLV cumulativa è cresciuta fino a $177, massimo della simulazione), più "TV Direct Response Campaign" e ancora "Protect you in Emergency" (terza ricorrenza di una campagna già inefficace). Nuovi clienti 704.935 (massimo storico), uscita 2,0% (miglior risultato della simulazione), ROMI 2,07.
- Coerenza alta sulle due campagne principali, supportata dal trend di CLV osservabile nelle dashboard; non è verificabile se lo studente abbia esplicitamente controllato questo dato prima di decidere. Nessuna regressione utilizzata.
- Ha funzionato l'allineamento campagne/CLV; da abbandonare definitivamente "Protect you in Emergency", ripetuta per il terzo anno.

## Utilizzo delle regressioni
Nessuno dei 24 screenshot forniti mostra la tab "details" con le regressioni né la tab di A/B testing. Questa è una carenza metodologica rilevante: secondo le teaching notes, le squadre di maggior successo usano le regressioni per isolare l'effetto diretto dei canali, le trasformano in ipotesi testate con A/B test e riutilizzano i risultati per orientare le decisioni successive (principi 9-10). In assenza di questi strumenti, le decisioni osservate (conferma di campagne "dud" per più anni consecutivi, azzeramento di TV/unbranded nell'Anno 4, rafforzamento di "Find Nearby Friends" nell'Anno 6) appaiono guidate da euristica e dall'osservazione dei risultati aggregati piuttosto che da un'evidenza causale o correlazionale documentata.

## Punti di forza
- Selezione corretta della campagna "vincitrice" indicata dalle teaching notes in quasi tutti gli anni (New Member Price Discount, Message Customers, Sign up a Friend, Popup Events/local park, Goals with Friends, Loyalty Points/Fitness and Diet).
- Diversificazione del budget su più canali in ogni anno, evitando la concentrazione su un unico canale (principio 8).
- Spostamento coerente verso la retention dall'Anno 7, con miglioramento progressivo e osservabile del tasso di uscita (dal 3,7% dell'Anno 6 al 2,0% dell'Anno 9).
- Crescita clienti complessiva (+218,6%) superiore all'obiettivo del 200% indicato dalle teaching notes.

## Aspetti migliorabili
- Assenza totale di analisi predittive (regressioni) e prescrittive (A/B test): nessuna evidenza a supporto delle allocazioni percentuali tra canali.
- Persistenza di campagne segnalate come inefficaci per più anni consecutivi (Find Nearby Friends in Anni 5-6, Protect you in Emergency in Anni 8-9, Expand to Canadian Market nell'Anno 7), con conseguente spreco di budget.
- Azzeramento di TV e paid search unbranded nell'Anno 4, in contrasto con il principio di spillover TV/Facebook → paid search, con un calo osservabile di nuovi clienti e ROMI nello stesso anno.
- ROMI medio (1,9) sotto la soglia aspirazionale di 2,5 indicata dalle teaching notes, con un'oscillazione ampia (1,42-2,24) che suggerisce una strategia non sempre stabile nel tempo.

## Conclusione
Lo studente ha raggiunto l'obiettivo di crescita clienti e un ROMI medio superiore alla soglia minima realistica, mostrando una discreta capacità di individuare le campagne più efficaci indicate dalle teaching notes anno per anno. Il principale limite è l'assenza di un uso documentato di regressioni e A/B test, che avrebbe permesso di confermare o correggere più rapidamente le scelte poco performanti, in particolare l'insistenza su alcune campagne "dud" per più anni consecutivi.
