# Avanzamento del notebook

**Stato di consegna.** Notebook completo, con output del run CPU, checkpoint e risultati. La richiesta originale è in `SPECIFICA_NOTEBOOK.md`. Il profilo completo è impostato per riprendere i checkpoint disponibili. Per ripetere il training da zero usare `RIPRENDI=False` ed eseguire tutte le celle.

## Sezioni completate

| Sezioni del notebook | Contenuto implementato |
|---|---|
| 1–3 | Obiettivo, fonti del corso, ambiente, normalizzazione, gruppi, deduplicazione, campionamento, split, manifest, vocabolari, UNK, batch, teacher forcing e sottoinsiemi prefissati |
| 4–6 | Transformer con Q/K/V esplicite, GRU con packing, verifiche di forma, causalità, maschere, loss su PAD e diagnosi di memorizzazione facoltativa |
| 7–9 | Training, validation, early stopping, checkpoint atomici, ripresa, greedy decoding, test multiriferimento, esempi annotati e analisi per sottoinsieme |
| 10–12 | Due teste di cross-attention, perturbazione, confronto dei prefissi, errore grammaticale, alternativa valida, lettura dei risultati, traccia per il PDF e domande per l’orale |

Sezioni ancora da implementare: nessuna.

## Decisioni tecniche

- I tre PDF locali hanno orientato i contenuti. La consegna definisce il protocollo. Le slide 13–26, 31 e 37–43 e le sezioni 8.14, 9.8–9.9 e 9.15–9.17 del libro motivano architetture e diagnostica.
- Il corpus locale proviene da ManyThings/Tatoeba. Il manifest mantiene la riga originale e il credito. Per lo split si raggruppano le sorgenti anche per firma alfanumerica. Le varianti restano esempi distinti per il modello.
- Il run completo usa 12.000 coppie, D=64, due layer per pila, quattro teste, FFN=192, stato GRU=128, batch 64 e Adam a 0,0015. Questa configurazione riduce il costo su CPU. La selezione usa la NLL minima di validation.
- Si valuta una traduzione per sorgente, con tutti i riferimenti disponibili. Le due modalità scrivono in cartelle distinte. La configurazione registra le versioni importate e il dispositivo effettivo.

## Verifiche realmente eseguite

- Validazione nbformat 4 e analisi sintattica delle celle di codice. Il file finale contiene 59 celle, di cui 30 eseguibili. Le 30 celle sono state eseguite in ordine in ciascuno di due kernel Jupyter distinti. La nota Markdown sul run è stata aggiunta dopo la verifica delle sue cifre.
- Nel profilo completo: 403.478 righe lette, 13 duplicati esatti rimossi, 2.041 coppie fuori filtro, 401.424 coppie idonee. Train/validation/test contengono 9.600/1.200/1.200 coppie e 8.900/1.124/1.118 sorgenti. Nessuna sorgente o firma condivisa fra split.
- Eseguiti su CPU i test su shift, logits, assenza di NaN, padding della sorgente, loss con PAD, causalità e pesi sulle chiavi vietate. Controllate le forme delle mappe in tutti i layer e l’allineamento tra passi generati e righe visualizzate.
- Smoke test da zero su 160 coppie, con due epoche e dieci aggiornamenti per modello. La diagnosi separata di memorizzazione su quattro coppie ha raggiunto il 100,0% di accuratezza locale per il Transformer e il 96,7% per la GRU. Nessun match esatto nel test dello smoke: la cella delle heatmap lo dichiara.
- Training completo da zero su CPU: dieci epoche e 1.500 aggiornamenti per modello. Entrambi i migliori checkpoint sono dell’epoca 10. Training più validation: 53,4 s per il Transformer e 26,6 s per la GRU. La riesecuzione del notebook completo in un kernel nuovo ha ripristinato i checkpoint e rigenerato metriche, predizioni e figure.
- Verificati i checkpoint migliori rispetto allo storico. Sullo smoke test, interruzione simulata dopo il salvataggio della prima epoca e ripresa della seconda: per entrambi i modelli tutti i tensori del checkpoint selezionato coincidono esattamente con quelli del run continuo.
- Ricalcolati exact match e chrF dai JSONL salvati per i due modelli e le due modalità. I risultati coincidono con i CSV. Sul completo il Transformer ha 152/1.118 match e 48,24 chrF, la GRU 2/1.118 e 19,19 chrF.
- Verificati gli otto esempi e ispezionate le quattro figure del run completo. La perturbazione tè → caffè usa parole note e produce tea → coffee. Le mappe integrali, le predizioni e le tracce di divergenza sono salvate.
- Risultati completi in `risultati_traduzione/completo/4c81ffa49470/`. I risultati dello smoke si trovano sotto `risultati_traduzione/smoke/`.

## Limiti e prossimo passo

Nessun problema bloccante. Verifica sperimentale su CPU con un solo seed. CUDA e MPS non sono stati provati. I tempi dipendono dall’hardware e il confronto non isola l’effetto causale della cross-attention. Lo studente può aprire il notebook e usare gli output già salvati per preparare l’orale; le verifiche personali e la relazione restano a suo carico.
