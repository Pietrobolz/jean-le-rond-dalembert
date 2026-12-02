# I Lumi in rete — Jean le Rond d’Alembert

Percorso didattico interattivo sul pensiero, le opere e l’influenza di d’Alembert, realizzato per il progetto scolastico **I Lumi in rete**.

## Avvio

Apri `index.html` in un browser. Il sito è statico e non richiede installazioni.

## Dialogo simulato

Il chatbot offre due modalità:

- **Risposte verificate**: risposte predefinite per il ripasso, accompagnate da fonti.
- **IA locale facoltativa**: attivabile con il pulsante nella chat. Usa WebLLM e il modello `Qwen2.5-0.5B-Instruct-q4f16_1-MLC` direttamente nel browser, senza account, API key o costi di inferenza. Il primo avvio scarica il modello (centinaia di MB) e richiede un browser con WebGPU; il traffico dati, l’elettricità e le risorse del dispositivo restano a carico dell’utente. Se il modello non è supportato o non si carica, la modalità con risposte verificate continua a funzionare.

La **modalità DSA** offre dieci schemi testuali a colori, lettura vocale e una chat semplificata. Le risposte della chat vengono lette automaticamente e si possono interrompere; i singoli schemi si leggono con il loro pulsante. La chat usa risposte brevi verificate oppure, se la attivi, lo stesso modello IA locale con istruzioni DSA aggiuntive; non è un nuovo addestramento. La lettura dipende dal supporto del browser e del dispositivo.

Entrambe le modalità applicano un filtro prima di rispondere: le domande senza riferimenti riconosciuti a d’Alembert e ai suoi temi vengono rifiutate; le domande di approfondimento sono ammesse solo nel contesto di una risposta pertinente precedente. Quando parla di fatti, opere o idee che lo riguardano direttamente, il chatbot usa la prima persona. Gli spunti sotto le risposte sono formulati come domande dell’utente rivolte all’autore, cambiano in base al tema e non ripropongono domande già inviate. Il modello locale riceve inoltre istruzioni di restare nell’ambito dell’autore. Questo non è un nuovo addestramento e il filtro lessicale non può riconoscere ogni possibile formulazione o domanda mista: verifica sempre che la risposta sia pertinente e corretta. Le risposte generate non sono citazioni autentiche: confrontale con le fonti indicate. Il modello e la libreria vengono scaricati da servizi esterni; non sono richieste chiavi segrete nel sito. L’illustrazione dell’avatar è originale, non un ritratto storico.

## Sito pubblicato

https://pietrobolz.github.io/jean-le-rond-dalembert/

## Privacy e cookie

L’informativa privacy e cookie è disponibile in [`privacy.html`](./privacy.html); i dati del Titolare e del contatto sono stati completati e verificati con l’istituto.
