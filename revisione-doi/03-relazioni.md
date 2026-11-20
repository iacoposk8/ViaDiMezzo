Ho esaminato **`ViaDiMezzo/Libro.tex`, righe 2585–2825**, senza modificare file.

**Esito:** diversi DOI sono pertinenti, ma il testo confonde talvolta **associazioni, modelli teorici e dimostrazioni causali**. Le correzioni prioritarie riguardano monogamia, coppie aperte, testosterone e interpretazione del ritiro durante i conflitti.

## Verifiche effettivamente svolte

Ho usato **Python `requests`**, tramite bash, per interrogare Crossref, Europe PMC e le pagine editoriali.

Nell’inventario:
- **A**: abstract recuperato e consultato;
- **FT**: recuperati abstract e testo integrale XML; consultazione mirata, non revisione sistematica dell’intero articolo;
- **M**: solo metadati o presentazione editoriale, insufficienti a verificare i risultati.

Non considero una risposta HTTP 200, da sola, una verifica del contenuto.

## 1. Inventario completo dei DOI

| DOI | Verifica | Solidità e corrispondenza |
|---|---|---|
| [10.1037/0022-3514.41.1.56](https://doi.org/10.1037/0022-3514.41.1.56) — White et al. | M; editore 403 | Titolo pertinente all’attribuzione dell’arousal. **Risultati non verificati online**: non posso confermare con questa consultazione le specifiche generalizzazioni del testo. |
| [10.1016/j.evolhumbehav.2023.05.001](https://doi.org/10.1016/j.evolhumbehav.2023.05.001) — Zhao et al. | M; pagina restituisce solo “Redirecting” | Il titolo riguarda tratti facciali e valutazioni nello speed dating. **Non basta a sostenere “chi si somiglia si piglia”** in generale. Risultati sulla somiglianza non verificati. |
| [10.1300/J082v32n02_02](https://doi.org/10.1300/J082v32n02_02) — Allen e Burrell | A | Corrispondenza sostanziale: meta-analisi senza differenze rilevate nelle misure considerate. È del **1997**: non va presentata come conclusione definitiva o aggiornata dell’intera letteratura. |
| [10.1126/science.1238677](https://doi.org/10.1126/science.1238677) — Lukas e Clutton-Brock | A | Analisi comparativa evolutiva, non esperimento sull’origine della monogamia umana. L’abstract specifica **mammiferi non umani** e considera le cure paterne una conseguenza, non la causa, della monogamia sociale. |
| [10.1038/ncomms11219](https://doi.org/10.1038/ncomms11219) — Bauch e McElreath | FT | **Modello di simulazione**: infezioni, dimensione dei gruppi e punizione possono favorire la monogamia imposta socialmente. Non dimostra l’origine storica della monogamia. |
| [10.1073/pnas.1200717109](https://doi.org/10.1073/pnas.1200717109) — Gavrilets | A | **Modelli matematici**, non osservazione di maschi ancestrali. L’interpretazione del manoscritto trasforma uno scenario teorico in cronaca evolutiva. |
| [10.1093/oxfordhb/9780199557257.013.0060](https://doi.org/10.1093/oxfordhb/9780199557257.013.0060) — Saphire-Bernstein e Taylor | M; editore 403 | È un **capitolo dell’Oxford Handbook**, non uno studio del *Journal of Social and Personal Relationships*. Attribuzione bibliografica errata; confronto specifico tra coppie aperte e chiuse non verificato. |
| [10.1080/00224499.2025.2462988](https://doi.org/10.1080/00224499.2025.2462988) — Anderson et al. | A | Fonte direttamente pertinente: **35 studi, 24.489 partecipanti**. Differenze medie complessive non significative nella soddisfazione relazionale e sessuale. Non dimostra equivalenza universale né l’effetto causale della comunicazione. |
| [10.1007/978-3-319-89663-2](https://doi.org/10.1007/978-3-319-89663-2) — Demir e Sümer | M; presentazione e indice | È un **volume collettaneo**, non uno specifico studio sulle coppie aperte. Presentazione e indice non forniscono sostegno identificabile alla frase citata. |
| [10.1016/j.biopsycho.2019.107730](https://doi.org/10.1016/j.biopsycho.2019.107730) — Klimas et al. | A | **224 uomini di mezza età**, questionari e testosterone salivare. Associazione con infedeltà dichiarata; nell’analisi per sottogruppi emerge soltanto negli uomini senza disfunzioni sessuali. Non causalità. |
| [10.3389/fpsyg.2021.723449](https://doi.org/10.3389/fpsyg.2021.723449) — Rodríguez-Nieto et al. | FT | **70 giovani uomini**: testosterone, autocontrollo e punteggi di compulsività sessuale. **Non è uno studio sull’infedeltà**. Testosterone associato anche a minore frequenza sessuale con partner: non sostiene semplicemente “più testosterone, più partner”. |
| [10.1177/1474704916682903](https://doi.org/10.1177/1474704916682903) — Kennair et al. | FT | **263 studenti norvegesi**. Pertinente alle differenze medie nel rimpianto sessuale; non dimostra che siano causate dai costi riproduttivi. |
| [10.1007/s12119-022-09946-w](https://doi.org/10.1007/s12119-022-09946-w) — McKeen et al. | FT | Questionario online, **701 partecipanti**. Pertinente a motivazioni ed esiti emotivi del sesso occasionale. “Consolazione” è una semplificazione; stigma e causalità non vanno dati per dimostrati. |
| [10.1007/s10508-023-02573-y](https://doi.org/10.1007/s10508-023-02573-y) — Selterman et al. | FT | Pertinente al limitato rimorso e alla mancata associazione chiara con deterioramento relazionale **nel campione Ashley Madison**. Non dimostra assenza di danni per i partner, né che il desiderio “prevalga sull’amore”. |
| [10.1177/0956797612474938](https://doi.org/10.1177/0956797612474938) — Finkel et al. | A | Disegno relativamente forte: **120 coppie, assegnazione casuale**, studio biennale. Preservazione della qualità matrimoniale nel secondo anno, non dimostrazione diretta di un ritorno più rapido alla serenità. |
| [10.3389/fpsyg.2023.1217513](https://doi.org/10.3389/fpsyg.2023.1217513) — Berenguer-Soler et al. | FT | Studio trasversale su **692 donne**. Intelligenza emotiva percepita, conflitto e soddisfazione. Non confronto diretto uomini/donne sul demand/withdraw; citazione poco adatta alla frase. |
| [10.1111/jmft.12729](https://doi.org/10.1111/jmft.12729) — Seedall | A | **63 coppie cisgender eterosessuali**. Pertinente al demand/withdraw: risultati dipendenti da tema discusso e attaccamento. Il ritiro non è definito come ricerca autonoma di soluzioni. |
| [10.3389/fpsyg.2021.794942](https://doi.org/10.3389/fpsyg.2021.794942) — Bretaña et al. | FT | **175 coppie eterosessuali**, questionari e modello di mediazione diadica. Pertinente ad attaccamento evitante e ritiro/domanda-aggressività; non dimostra causalità o differenze innate tra sessi. |
| [10.1037/0022-3514.59.1.73](https://doi.org/10.1037/0022-3514.59.1.73) — Christensen e Heavey | M; editore 403 | Titolo pertinente a genere, struttura sociale e demand/withdraw. **Abstract/fulltext non verificati** in questa consultazione. |
| [10.1080/08870446.2018.1554185](https://doi.org/10.1080/08870446.2018.1554185) — Lee e Enright | A | Meta-analisi: **128 studi, 58.531 partecipanti**, associazione modesta con **salute fisica**, circa *r*=0,14. Non fonte diretta per il beneficio emotivo causale descritto. |

## 2. Raccomandazioni con originale esatto e sostituzione

Le citazioni originali seguenti riproducono il testo, escludendo soltanto le note bibliografiche quando non necessarie.

### A. Attribuzione dell’arousal — evitare una “tecnica” garantita

**Originale**
> Al primo appuntamento, un'attività emozionante, potrebbe, essere attribuita, alla vostra presenza, intensificando la percezione di interesse.

**Sostituzione**
> In alcune circostanze, l’attivazione suscitata da un’attività emozionante potrebbe essere interpretata come attrazione verso la persona presente. Questo non significa che un appuntamento emozionante produca necessariamente interesse romantico.

**Perché:** l’attività non viene “attribuita” alla persona: eventualmente lo è l’attivazione. La formulazione attuale trasferisce inoltre un’ipotesi sperimentale al consiglio pratico senza limiti.

**Originale**
> Questo fenomeno si chiama attribuzione erronea dell'arousal, una teoria secondo cui spesso sbagliamo a individuare la provenienza della sensazione di attivazione percepita dal nostro corpo: il battito cardiaco accelerato e le mani sudate dei momenti di stress sono gli stessi dell'eccitazione positiva

**Sostituzione**
> Si parla di attribuzione erronea dell’arousal quando una persona interpreta in modo inesatto l’origine della propria attivazione fisiologica. Stati emotivi diversi possono condividere alcune manifestazioni corporee, senza essere fisiologicamente identici.

**Perché:** “spesso” richiede una stima di frequenza; “sono gli stessi” appiattisce la fisiologia delle emozioni. **La fonte White rimane da verificare nel contenuto**, non soltanto nel titolo.

### B. Somiglianza — fonte non verificata per la conclusione generale

**Originale**
> Chi si somiglia si piglia o gli opposti si attraggono? Secondo alcuni studi sembra che chi si somiglia si piglia

**Sostituzione**
> Somiglianza e attrazione non hanno un rapporto semplice: occorre distinguere la somiglianza fisica da quella relativa a valori, interessi e personalità.

**Perché:** il DOI Zhao non può essere usato, sulla verifica disponibile, come prova generale del proverbio. **Sospendere la nota o verificare il risultato specifico sulla somiglianza prima di mantenerla.**

### C. Famiglie omogenitoriali — risultato circoscritto, non prova definitiva

**Originale**
> I risultati non rilevano differenze significative negli stili educativi o nell'adattamento emotivo dei minori, smentendo i pregiudizi legali nei confronti dei genitori omosessuali.

**Sostituzione**
> La meta-analisi del 1997 non rilevò differenze nelle misure considerate di stile educativo, adattamento emotivo e orientamento sessuale dei figli, non fornendo sostegno empirico alle discriminazioni discusse dagli autori.

**Perché:** corrisponde all’abstract, esplicita la data e non confonde mancata rilevazione di differenze con dimostrazione di identità assoluta. Consigliabile affiancare una sintesi recente, da verificare separatamente.

### D. Monogamia — distinguere tre oggetti diversi

Nel brano vengono avvicinati:
1. monogamia sociale nei mammiferi;
2. legami di coppia umani;
3. norme sociali che impongono l’esclusività.

**Non sono fenomeni intercambiabili.**

**Originale**
> Così, il nostro cervello di grandi dimensioni, fa nascere figli prematuri, bisognosi di molte cure e, la madre necessita dell'aiuto del padre e viceversa. Questo è un motivo per cui la monogamia è stata vantaggiosa nella nostra specie.

**Sostituzione**
> La lunga dipendenza dei bambini umani rende importanti le cure condivise, che possono coinvolgere padri e altri membri della rete familiare e sociale. Questo può contribuire a spiegare i vantaggi dei legami cooperativi, ma non dimostra da solo l’origine della monogamia.

**Perché:** la catena cervello–prematurità–necessità del padre–monogamia è presentata come dimostrata senza fonte adeguata. “Prematuri” confonde inoltre immaturità relativa e prematurità clinica.

**Originale**
> invece ipotizzano che la monogamia sia nata in quelle specie dove le femmine sono piuttosto disperse e i maschi non possono raggiungerne più di una in una sola volta.

**Sostituzione**
> hanno ricostruito l’evoluzione della monogamia sociale nei mammiferi non umani, associandola soprattutto a condizioni in cui i maschi non possono difendere l’accesso a più femmine disperse sul territorio. Nella loro analisi, le cure paterne risultano una conseguenza, anziché la causa, della monogamia sociale.

**Perché:** il punto è la possibilità di **monopolizzare/difendere l’accesso**, non raggiungere fisicamente più femmine contemporaneamente. Evitare l’applicazione automatica agli esseri umani.

**Originale**
> spiega che la monogamia si sia sviluppata per ridurre il rischio di contrarre malattie sessualmente
> trasmissibili

**Sostituzione**
> propone un modello di simulazione nel quale, in gruppi sufficientemente numerosi, le infezioni sessualmente trasmissibili e la punizione della poliginia possono favorire norme di monogamia imposta socialmente.

**Perché:** Bauch e McElreath dimostrano una possibilità **entro un modello**, non una causa storica accertata; il ruolo delle sanzioni è essenziale e manca nell’originale.

**Originale**
> Un altro studio osserva come la monogamia sia
> nata dai maschi di basso rango, con basse probabilità di accoppiamento perché non abbastanza forti per competere con i
> maschi di alto rango che monopolizzavano le femmine. I maschi di basso rango approvvigionavano le femmine, dandogli da
> mangiare e, queste ultime in cambio gli donavano la fedeltà

**Sostituzione**
> Gavrilets propone un modello matematico nel quale differenze di rango tra maschi, approvvigionamento delle femmine, scelta femminile e fedeltà possono favorire la formazione di legami di coppia. È uno scenario teorico, non un’osservazione diretta dell’origine dei rapporti umani.

**Perché:** “osserva”, “sia nata” e il racconto al passato trasformano il modello in evidenza storica. “Donavano la fedeltà” antropomorfizza le variabili del modello.

### E. Coppie aperte — due citazioni inappropriate, una pertinente

**Originale**
> Uno studio pubblicato nel "Journal of Social and Personal Relationships" ha esaminato la soddisfazione relazionale e il benessere psicologico in coppie aperte e chiuse. I risultati hanno osservato che la qualità della relazione è un fattore cruciale per la felicità, indipendentemente dal tipo di relazione. Le coppie aperte che comunicano bene e stabiliscono confini chiari sono altrettanto felici delle coppie chiuse

**Sostituzione**
> Una meta-analisi di 35 studi, comprendente 24.489 partecipanti, non ha rilevato differenze medie complessive statisticamente significative nella soddisfazione relazionale e sessuale tra persone in relazioni monogame e non monogame consensuali. Questi risultati non dimostrano che ogni configurazione sia ugualmente adatta a ogni persona.

**Perché:** mantenere **Anderson et al.**; rimuovere da questo confronto il capitolo di Saphire-Bernstein e Taylor. Il risultato riguarda soddisfazione, non indistintamente felicità e benessere psicologico. Non dimostra che comunicazione e confini siano la condizione causale dell’assenza di differenze.

**Originale**
> Un altro studio ha rilevato che le persone in relazioni aperte possono sperimentare livelli simili di soddisfazione relazionale rispetto a quelle chiuse, purché ci sia consenso e comunicazione aperta tra i partner

**Sostituzione**
> Per interpretare questi confronti è essenziale distinguere la non monogamia consensuale dall’infedeltà, nella quale vengono violati gli accordi della relazione.

**Perché:** il DOI Demir–Sümer identifica un intero libro, non lo studio dichiarato. **Rimuovere quella nota dalla frase**; non attribuire al volume un risultato non localizzato e verificato.

**Originale**
> Per alcuni invece le relazioni aperte non sono preferibili, perchè in assenza di un impegno formale, se uno dei partner dovesse attraversare un periodo difficile, l'altra persona, legittimamente, potrebbe orientarsi verso altri membri della relazione.

**Sostituzione**
> Le relazioni aperte possono prevedere impegni duraturi e obblighi di cura reciproca. Le difficoltà dipendono anche dagli accordi e dai comportamenti dei partner, non dalla sola presenza o assenza di esclusività sessuale.

**Perché:** non esclusività non significa assenza di impegno. La frase attuale introduce un’associazione svalutante non dimostrata dalle fonti citate.

### F. Testosterone — separare infedeltà e compulsività

**Originale**
> Alcuni studi hanno osservato che ad oggi l'uomo più “farfallone” ha anche più testosterone, anche se fattori sociali e individuali giocano un ruolo importante

**Sostituzione**
> In uno studio osservazionale su 224 uomini di mezza età in una relazione, livelli più elevati di testosterone salivare erano associati a una maggiore frequenza di infedeltà dichiarata; nell’analisi per sottogruppi, l’associazione emergeva negli uomini senza disfunzioni sessuali. Il risultato non dimostra che il testosterone provochi l’infedeltà.

**Perché:** “farfallone” confonde desiderio, numero di partner, infedeltà e compulsività. Mantenere qui **Klimas**, non Rodríguez-Nieto.

Per conservare anche il secondo studio, aggiungere separatamente:

> In un diverso studio su 70 giovani uomini, testosterone più elevato e minore autocontrollo erano associati a punteggi maggiori di compulsività sessuale. La ricerca non misurava l’infedeltà e non permette di identificarla con la compulsività.

**Originale**
> Quindi per i maschi il successo riproduttivo è direttamente proporzionale al numero di femmine con cui si accoppiano.
> Più sono le femmine con cui si accoppiano e più figli avranno.

**Sostituzione**
> Il numero di partner può contribuire al successo riproduttivo maschile, ma la relazione non è necessariamente proporzionale e dipende anche da fertilità, contraccezione, contesto sociale e sopravvivenza della prole.

**Perché:** nessuno dei due studi sul testosterone misura successo riproduttivo o numero di figli. La proporzionalità è un’affermazione molto più forte delle evidenze presentate.

### G. Rimpianto e sesso occasionale — non dimostrare l’evoluzione con questionari

**Originale**
> Per via dei costi riproduttivi, gli uomini sperimentano più spesso il rimpianto per non aver fatto sesso occasionale, mentre le donne, al contrario, per averlo fatto

**Sostituzione**
> In uno studio su 263 studenti norvegesi sono emerse differenze medie tra uomini e donne nel rimpianto per avere avuto o rifiutato sesso occasionale. Il disegno dello studio non consente di stabilire che tali differenze siano causate dai costi riproduttivi.

**Perché:** distingue risultato osservato e spiegazione evolutiva; evita di universalizzare un campione universitario.

**Originale**
> Allo stesso tempo gli uomini si consolano di più col sesso occasionale mentre le donne, anche stigmi sociali, potrebbero provre più sensi di colpa, anche se gli autori dello studio specificano che per entrambi è comunque una consolazione piuttosto bassa

**Sostituzione**
> In un questionario online su 701 partecipanti, le donne riportavano generalmente esiti emotivi più negativi degli uomini dopo il sesso occasionale. Anche le motivazioni risultavano importanti: cercare di regolare emozioni negative era associato a esiti emotivi negativi.

**Perché:** “consolazione” non restituisce adeguatamente le variabili studiate. L’associazione con motivazioni ed esiti non stabilisce causalità.

### H. Ashley Madison — evitare conferme improprie e conclusioni sui partner

**Originale**
> A confermare l'ipotesi un'indagine su un campione di 2.000 uomini iscritti al sito Ashley Madison, specializzato in incontri extraconiugali, ha osservato che la maggior parte degli intervistati, nonostante commettano infedeltà, si dichiarano contenti della loro vita coniugale e provano raramente rimorso.

**Sostituzione**
> In un’indagine distinta su utenti di Ashley Madison, prevalentemente uomini, i partecipanti riportavano poco rimorso per le proprie relazioni extraconiugali. Nel campione, una bassa qualità della relazione principale non risultava una motivazione predominante dell’infedeltà.

**Perché:** non è una conferma dello studio sul sesso occasionale: popolazioni e fenomeni differiscono. “2.000 uomini” non va mantenuto senza specificare campione e fase dell’indagine; gli utenti non erano esclusivamente uomini.

**Originale**
> L'amore può non bastare a garantire la fedeltà e, in alcuni casi, il desiderio sessuale può prevalere sull'amore stesso

**Sostituzione**
> Nel campione studiato, l’infedeltà poteva coesistere con amore e soddisfazione dichiarati per la relazione principale. Questo non permette di stabilire che il desiderio prevalga sull’amore, né di escludere conseguenze negative per il partner.

**Perché:** la “prevalenza” del desiderio è un’interpretazione narrativa, non una variabile dimostrata. Le autovalutazioni di chi tradisce non misurano direttamente il benessere del partner.

### I. Conflitti — il ritiro non equivale a risolvere problemi

**Originale**
> Questi studi hanno trovato il cosiddetto pattern "demand/withdraw": una persona (spesso la donna) tende a cercare connessione e a voler discutere il problema (demand), mentre l’altra (spesso l’uomo) si ritira cercando soluzioni in autonomia (withdraw)

**Sostituzione**
> Alcuni studi descrivono il pattern “demand/withdraw”: un partner sollecita il confronto o il cambiamento, mentre l’altro evita o interrompe la discussione. La distribuzione dei ruoli dipende anche dal problema affrontato e dall’attaccamento; il ritiro non implica necessariamente una ricerca autonoma di soluzioni.

**Perché:** l’originale assimila indebitamente il costrutto scientifico alla narrazione di Gray.  
**Note:** mantenere Seedall e Bretaña per le rispettive evidenze; spostare Berenguer-Soler a un eventuale passaggio sull’intelligenza emotiva. Christensen–Heavey resta pertinente per tema, ma non ne ho verificato online i risultati.

### J. Finkel — preservazione, non generico miglioramento

**Originale**
> Lo studio ha osservato che un esercizio di sette minuti, svolto tre volte all'anno, può essere un valido strumento per migliorare la gestione dei conflitti e favorire un più rapido ritorno alla serenità all'interno della coppia, contribuendo a diminuire l'impatto negativo degli scontri.

**Sostituzione**
> In uno studio biennale su 120 coppie, tre esercizi di rivalutazione dei conflitti, per un totale di 21 minuti nel secondo anno, hanno impedito il declino medio della qualità matrimoniale osservato nel gruppo di controllo. L’effetto risultava mediato da una riduzione del disagio legato ai conflitti.

**Perché:** restituisce intervento, confronto e risultato effettivamente riportati. Non implica una prescrizione annuale indefinita o una misura diretta della rapidità del ritorno alla serenità.

### K. Perdono — DOI sulla salute fisica

**Originale**
> Il perdono può aiutarci a liberarci dal rancore e dalla voglia di vendetta, facilitando il nostro benessere emotivo, in accordo con gli studi di Lee ed Enright

**Sostituzione**
> Una meta-analisi di Lee ed Enright ha rilevato una modesta associazione positiva tra perdono degli altri e salute fisica. Poiché i risultati sono correlazionali, non dimostrano che perdonare produca direttamente un miglioramento della salute.

**Perché:** il DOI riguarda **salute fisica**, non specificamente liberazione dal rancore o benessere emotivo. Per mantenere queste ultime affermazioni serve una fonte diversa e direttamente pertinente.

## 3. Altri studi menzionati senza DOI

Sono presenti ulteriori affermazioni empiriche **non coperte dalla verifica dei 20 DOI**:

- **Hawkes, 1991:** manca il riferimento completo; l’“ipotesi dell’ostentazione” non basta da sola a documentare una preferenza contemporanea delle donne per uomini che mostrano beni.
- **Clark e Hatfield, 1989:** manca la fonte completa. La frase secondo cui tutto il restante 25% avrebbe soltanto rimandato l’invito è particolarmente bisognosa di verifica.
- **Wallen e Lloyd, 2011:** manca il riferimento completo; la correlazione anatomica non dimostra la spiegazione evolutiva dell’orgasmo proposta subito prima.
- **Studio di Saint Andrews:** autori, anno e fonte assenti. Sopravvalutare le preferenze altrui non significa che “sono in pochi ad apprezzare” magrezza o muscolosità.
- **IFOP e grafico IPSOS:** servono rapporti originali, date, campioni e formulazione delle domande. Non ho verificato percentuali e grafico.
- **Durata del rapporto, 2008:** distinguere durata osservata, durata desiderabile e giudizio di professionisti. Non è documentata la soglia secondo cui sotto sette minuti un partner probabilmente rimane insoddisfatto.
- **Sesso programmato, Università di York:** riferimento assente.
- **Tira e molla, 545 persone:** riferimento assente; “No” e “portano al deterioramento” trasformano un’eventuale associazione in divieto e causalità.

**Priorità editoriale:** correggere prima le due attribuzioni sulle coppie aperte, qualificare Bauch e Gavrilets come modelli, separare i due studi sul testosterone e togliere al *withdraw* il significato non dimostrato di “ricerca autonoma di soluzioni”.