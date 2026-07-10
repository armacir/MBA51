# Feedback sulla simulazione – ExerciseMinder NIRO

## Valutazione complessiva
La cartella contiene screenshot completi per tutti e 9 gli anni di gioco (decisioni di campagna, risultati per canale, dashboard finale). Il percorso mostra una crescita clienti da 2.000.000 a 5.006.945 (+150%, sotto l'obiettivo del 200% indicato dalle teaching notes) e un ROMI medio finale di 0,8:1, inferiore sia alla soglia realistica di 1,5 sia all'obiettivo di 2,5. L'andamento del ROMI è discontinuo (picchi negli Anni 1, 3 e 5, crollo fino a valori negativi nell'Anno 8), a indicare una strategia non sempre coerente nel tempo. L'uso degli strumenti analitici è stato consistente solo nell'Anno 1, per poi ridursi progressivamente; non è presente alcuno screenshot di A/B testing in tutta la cartella.

## Analisi anno per anno

### Anno 1
- Decisioni: due campagne da $5M ciascuna ("New Member Price Discount", "Remarketing to Website Visitors"), entrambe con distribuzione uniforme 20% su tutti i canali.
- Risultati: 454.534 nuovi clienti, 83.267 uscite, ROMI 1,42 (il più alto dell'intero percorso).
- Coerenza: buona; lo studente ha esplorato attivamente il tab regressioni (6 equazioni multilineari calcolate su 10 disponibili), individuando ad esempio un effetto rilevante di Facebook su Branded Search (impatto 0,44).
- Nota: la distribuzione uniforme sui canali suggerisce che i pesi non siano stati personalizzati; le teaching notes indicano che il "new member price discount" è comunque una scelta efficace per l'acquisizione.

### Anno 2
- Decisioni: budget frazionato su 4 campagne ("New Member Price Discount" $3M, "Remarketing" $3,5M, "Bike to Work" $2M, "Promote Social Media Features" $1,5M).
- Risultati: nuovi clienti in calo a 411.754, ROMI sceso a 0,95.
- Coerenza: la dispersione del budget su campagne che le teaching notes indicano come deboli ("bike to work", "promote social features") spiega il calo di efficienza rispetto all'Anno 1.
- Regressioni: solo 1 equazione multilineare completata su 12 slot disponibili; la maggior parte degli slot mostra grafici a dispersione senza equazione selezionata.

### Anno 3
- Decisioni: "New Member Price Discount" $5M (split uniforme) e "10.000 Steps per Day Challenge" $5M (75% TV, 25% Facebook).
- Risultati: ripresa a 490.530 nuovi clienti, ROMI 1,37.
- Coerenza: il recupero di ROMI accompagna la scelta di concentrare il budget su due sole campagne invece di quattro.
- Regressioni: nessuna equazione completata (tutti gli 8 slot lasciati su "select"); la decisione non risulta supportata da analisi quantitativa nella cartella.

### Anno 4
- Decisioni: "10.000 Steps Challenge" $5M (75/25 TV/Facebook) e "Message Customers with Tips and Ideas" $5M (split uniforme), quest'ultima indicata dalle teaching notes come efficace su acquisizione e retention.
- Risultati: nuovi clienti 438.622, uscite in calo a 95.969 (miglior retention dell'anno precedente), ma ROMI sceso a 0,94.
- Coerenza: il calo di ROMI nonostante il miglioramento della retention non è indagato dallo studente.
- Regressioni: 2 equazioni completate (Email+Branded→Facebook; Facebook+Visite→Email) su 10 slot; primi segnali di uso più mirato dello strumento ma senza collegamento esplicito alle scelte successive.

### Anno 5
- Decisioni: "Sign up a Friend" $5M (uniforme) e "It's Easy to Get Started" $5M (75/25 TV/Facebook); la prima è indicata dalle teaching notes come l'opzione più forte per gli Anni 5-6.
- Risultati: nuovi clienti 504.313 (massimo del percorso), ROMI in ripresa a 1,17.
- Coerenza: buona scelta rispetto alle teaching notes, ma nessuna regressione risulta calcolata quest'anno (13 slot tutti su "select"), quindi la decisione appare basata su euristica/lettura delle note più che su analisi dei dati di gioco.

### Anno 6
- Decisioni: "Features Appealing to Fitness-oriented Customers" $5M e "It's Easy to Get Started" $5M (uniforme).
- Risultati: nuovi clienti in calo a 456.306, uscite in aumento a 136.822, ROMI in forte calo a 0,67.
- Coerenza: il peggioramento di retention non genera una correzione di rotta visibile nell'anno successivo.
- Regressioni: 2 equazioni completate (su New Customers e su Exiting Customers) su 13 slot; le stime non sembrano tradursi in un'azione osservabile.

### Anno 7 (inizio scenario competitivo – SmartFit)
- Decisioni: budget diviso su 3 campagne, incluse "Expand to Canadian Market" $2M e "New Member Price Discount" $3M, entrambe segnalate dalle teaching notes come inefficaci/meno efficaci in questa fase; le impression Email crollano a 113.599 (minimo storico), in controtendenza rispetto all'indicazione di spostare risorse sulla retention via email.
- Risultati: nuovi clienti 443.614, ROMI 0,53, in ulteriore calo.
- Coerenza: la scelta di canale non riflette il cambio di priorità richiesto dallo scenario competitivo.
- Regressioni: 1 sola equazione completata su 15 slot.

### Anno 8
- Decisioni: "College Campus Outreach" $5M e "Fashionwear" $5M, entrambe esplicitamente segnalate dalle teaching notes come campagne inefficaci per questo anno; non viene scelta "goals with friends", indicata come opzione forte.
- Risultati: peggior anno del percorso — nuovi clienti minimi (369.879), uscite massime (169.883), ROMI negativo (-0,31).
- Coerenza: risultato coerente con la scelta di due campagne segnalate come deboli dalle teaching notes; è il caso più chiaro di decisione non allineata alle evidenze disponibili.
- Regressioni: 1 sola equazione completata su 14 slot, non collegata visibilmente alla scelta effettuata.

### Anno 9
- Decisioni: "Renewal Discounts" $5M (retention, scelta ragionevole in fase avanzata) e "Protect you in Emergency" $5M, quest'ultima segnalata dalle teaching notes come inefficace.
- Risultati: recupero parziale — nuovi clienti 491.220, uscite in calo a 107.701, ROMI risalito a 0,83.
- Coerenza: la componente "renewal discounts" spiega parte del recupero; l'altra metà del budget resta su una campagna a basso rendimento atteso.
- Regressioni: nessuno screenshot del tab "Details" per l'Anno 9 è presente nella cartella; non è possibile verificare se sia stata condotta un'analisi.

## Utilizzo delle regressioni
Lo studente ha usato il tab delle regressioni multilineari in modo discontinuo: attivo nell'Anno 1 (6 equazioni calcolate), poi via via più sporadico (1-2 equazioni per anno tra Anno 2 e Anno 8), fino ad assenza totale di evidenza per l'Anno 3, l'Anno 5 e l'Anno 9. La maggior parte degli slot del tab (fino a 15 per anno) risulta lasciata sul valore predefinito "select", cioè con il grafico a dispersione osservato ma senza equazione stimata: un'esplorazione visiva più che un'analisi quantitativa strutturata. Le poche equazioni calcolate (es. impatto di Facebook su Branded Search in Anno 1, impatto di Branded/Website Visits su Television in Anno 2) non risultano richiamate o citate nelle scelte di campagna degli anni successivi. Non è presente alcuno screenshot riferibile al tab di A/B testing: secondo le teaching notes questo è un limite metodologico rilevante, perché le decisioni restano basate su evidenza correlazionale parziale o su euristica, senza la validazione causale che le teaching notes indicano come tratto distintivo delle squadre più efficaci.

## Punti di forza
- Impegno analitico iniziale solido nell'Anno 1, con più equazioni di regressione stimate e correttamente interpretate nei coefficienti.
- Scelta di "Sign up a Friend" nell'Anno 5, allineata all'indicazione delle teaching notes per gli Anni 5-6.
- Concentrazione del budget su due campagne (anziché disperderlo) negli anni con ROMI migliore (Anni 1, 3, 5).

## Aspetti migliorabili
- Uso delle regressioni discontinuo e spesso incompleto (grafici visti ma equazione non calcolata); nessuna evidenza di A/B testing in tutto il percorso.
- Scelte di campagna nell'Anno 7 e nell'Anno 8 in contrasto con le indicazioni delle teaching notes (campagne segnalate come inefficaci), con conseguente ROMI negativo nell'Anno 8.
- Investimento in email crollato proprio negli anni dello scenario competitivo (Anni 7-8), quando le teaching notes indicano di spostare risorse verso la retention.
- Assenza di un collegamento visibile tra risultati delle analisi (regressioni) e decisioni dell'anno successivo.

## Conclusione
Il percorso mostra una fase iniziale metodologicamente più solida, seguita da un progressivo abbandono dell'uso sistematico di regressioni e dall'assenza di test A/B, con scelte di campagna negli anni centrali e nello scenario competitivo non sempre coerenti con le teaching notes. La crescita clienti (+150%) e il ROMI medio (0,8) restano sotto gli obiettivi indicati, con l'Anno 8 come episodio più critico.
