## Esito

Ho esaminato **`ViaDiMezzo/Libro.tex`, righe 3230–3770**, senza modificare file. Sono presenti **22 DOI distinti**.

Le criticità principali sono:
- **armi:** rapporto sui suicidi invertito e confusione fra frequenze degli eventi, probabilità e odds;
- **immigrazione:** risultati di studi diversi fusi in un’unica affermazione; il **96%** non è documentato dalle citazioni associate;
- **regolarizzazione:** evidenze causali importanti, ma non dimostrano automaticamente l’allineamento alla criminalità dei nativi;
- **fisco:** sezione già sostanzialmente accurata; servono soprattutto precisazioni, non un ridimensionamento generale.

### Verifica online e limiti

Ho usato Python `requests`: metadati e abstract Crossref, pagina NBER, pagine Springer e Nature e risolutore DOI. Alcuni accessi PubMed sono stati bloccati da controlli del browser. **Non ho quindi verificato integralmente tutti i testi completi.** Distinguo sotto la corrispondenza documentata dalle questioni rimaste da controllare.

Non considero uno studio debole semplicemente perché osservazionale: contano identificazione causale, misurazione, robustezza e trasferibilità.

## 1. Inventario completo DOI

| Riga | DOI e fonte | Solidità e corrispondenza |
|---|---|---|
| 3231 | `10.1016/S0140-6736(18)31788-4` — Willett et al., EAT-Lancet | Commissione scientifica pertinente alla dieta di riferimento. Non equivale a una prescrizione individuale universale. Il **600%** richiede controllo della figura e del denominatore. |
| 3249 | `10.1002/ps.3965` — Massei et al. | Revisione pertinente alle tendenze europee dei cinghiali. Pubblicata nel **2015**, non può documentare dati del **2020**. |
| 3309 | `10.1007/s11292-018-9334-6` — Bozick et al. | Metanalisi pertinente all’istruzione **in carcere e alla recidiva**, non alla generica correlazione istruzione–delinquenza. Abstract verificato. |
| 3319 | `10.1002/14651858.CD003410.pub4` — Ferri et al. | Revisione Cochrane pertinente. Il periodo che la cita è prudente; non copre automaticamente tutte le spiegazioni farmacologiche precedenti. |
| 3324 | `10.1097/00005373-199808000-00010` — Kellermann et al. | Studio descrittivo pertinente agli eventi con armi nelle abitazioni. **Rapporto sui suicidi invertito nel testo.** Non è la metanalisi di 15 studi. |
| 3330 | `10.1402/14198` — Battistelli | DOI valido, risolto tramite **mEDRA**, benché assente da Crossref. Contributo teorico-storico, non stima generale dell’effetto del riarmo. |
| 3334 | `10.1017/S0048840200001167` — Zoppo | Fonte teorico-geopolitica pertinente alla deterrenza; non prova empiricamente che il riarmo produca pace. |
| 3350 | `10.1038/s41562-025-02259-6` — Fan et al. | Studio multinazionale con confronto prima/dopo e aziende di controllo. Supporta miglioramenti del benessere; non una conclusione generale sulla produttività. Abstract verificato. |
| 3372 | `10.1093/oep/gpw001` — Boubtane et al. | Studio econometrico su paesi OCSE, 1986–2006. Pertinente alla crescita, insufficiente per proclamare omogeneità dell’intera letteratura. |
| 3374 | `10.1257/jep.25.3.83` — Clemens | Sintesi sui grandi benefici potenziali della riduzione delle barriere migratorie. **Non documenta nell’abstract il 96% degli economisti.** |
| 3374 | `10.1126/sciadv.aaq0883` — d’Albis et al. | Analisi macroeconomica pertinente a migrazione, richiedenti asilo e finanze pubbliche. Non è un sondaggio sugli economisti e non produce la cifra italiana di 139 miliardi. |
| 3375 | `10.3386/w21123` — Hong e McLaren | Working paper NBER su economie locali statunitensi, dati 1980–2000. Confermata la stima di **1,2 posti locali per immigrato**; non è una variazione del tasso di disoccupazione. |
| 3403 | `10.1257/aer.20150355` — Pinotti | Disegno di regressione discontinua particolarmente informativo: riduzione di **0,6 punti percentuali da 1,1%** nel campione studiato. |
| 3403 | `10.1257/app.20140039` — Mastrobuoni e Pinotti | Disegno quasi-sperimentale sull’allargamento UE e immigrati scarcerati con l’indulto. Stima di **−50% della recidiva**, non di tutti i reati degli immigrati. |
| 3403 | `10.1093/oxfordhb/9780199859016.013.029` — Crocitti | Capitolo di sintesi pertinente al contesto italiano. Non va contato come ulteriore esperimento indipendente sul dimezzamento. |
| 3403 | `10.1257/jep.38.1.181` — Marie e Pinotti | Rassegna internazionale molto pertinente: distingue sovrarappresentazione degli immigrati ed effetto dell’immigrazione sui reati locali. Abstract verificato. |
| 3403 | `10.1017/S0007123420000587` — Helbling e Meierrieks | Rassegna su **terrorismo e migrazione**, non sulla criminalità ordinaria o sull’allineamento ai nativi. |
| 3504 | `10.2139/ssrn.4301243` — Duan e Moon | Working paper su riforma del Quebec: pertinente a imprese e redditi dei lavoratori. Versione e stato editoriale da esplicitare. |
| 3506 | `10.1093/jeea/jvad006` — Gabriel et al. | Studio regionale eurozona pertinente. Il testo distingue correttamente spesa pubblica e aiuti ai lavoratori; precisare che il moltiplicatore è **regionale relativo**. |
| 3508 | `10.1257/aer.20220973` — Ganong et al. | Studio su microdati amministrativi durante la pandemia. Il testo corrisponde bene: effetti elevati sulla spesa, contenuti sul reperimento di lavoro. |
| 3510 | `10.1111/joes.12241` — Gechert e Rannenberg | Metaregressione di **98 studi e oltre 1.800 stime**. Supporta moltiplicatori della spesa maggiori nelle fasi negative; testo sostanzialmente corretto. |

**Nessun altro DOI dopo la riga 3510.** Le successive fonti sul risparmio e sul progresso globale sono URL, non DOI.

## 2. Armi: correzioni prioritarie

### A. Rapporto sui suicidi invertito — riga 3324

**Originale esatto** — due segmenti della stessa frase, separati dalla nota:

> Uno studio della Emory University

> , condotto su 626 casi avvenuti in casa, ha osservato che gli spari accidentali sono quattro volte più frequenti di quelli per autodifesa e, undici volte i colpi per suicidio.

**Sostituzione proposta:**

> Uno studio su 626 episodi con armi da fuoco avvenuti in abitazioni di tre città statunitensi ha rilevato, per ogni episodio di autodifesa o altro uso giudicato legalmente giustificabile, circa quattro sparatorie accidentali, sette aggressioni criminali e undici tentativi di suicidio o suicidi. Questi rapporti descrivono gli eventi rilevati nel campione, non il rischio individuale di ogni possessore di un’arma.

**Perché:** gli **undici eventi suicidari** sono rapportati agli usi difensivi o giustificabili, non agli incidenti. La versione attuale fa invece sembrare gli incidenti undici volte più frequenti dei suicidi. Il dettaglio numerico andrebbe ricontrollato sul testo integrale prima della pubblicazione: in questa sessione ho confermato l’identità bibliografica, ma PubMed ha bloccato l’abstract individuale.

Correggere anche la nota, che contiene duplicazione di autore e apertura del titolo:

> Kellermann, Arthur L., et al. «Kellermann, Arthur L., et al. «Injuries and Deaths Due to Firearms in the Home»

in:

> Kellermann, Arthur L., et al. «Injuries and Deaths Due to Firearms in the Home»

### B. Metanalisi senza riferimento proprio — riga 3324

**Originale esatto:**

> Un'analisi di 15 studi ha rilevato che tenere un'arma da fuoco in casa, quasi raddoppia la probabilità di essere assassinati.

**Sostituzione proposta:**

> Una metanalisi di 15 studi ha rilevato un’associazione tra l’accessibilità di un’arma da fuoco e maggiori odds di essere vittima di omicidio, con una stima aggregata di circa 1,9 volte. Il risultato non va tradotto automaticamente in un raddoppio della probabilità individuale né attribuito indistintamente a ogni contesto.

**Perché:** il riferimento pertinente è **Anglemyer et al., `10.7326/M13-1301`**, da aggiungere separatamente. Accessibilità non coincide necessariamente con possesso domestico; un odds ratio non è direttamente un rapporto fra probabilità. Non è necessario liquidare l’evidenza perché osservazionale.

### C. Harvard: denominatore poco chiaro

**Originale esatto:**

> Secondo il Injury Control Research Center di Harvard, le armi sono usate per autodifesa in meno dell'1\% delle aggressioni con una vittima.

**Sostituzione proposta:**

> Nelle indagini statunitensi sulla vittimizzazione, l’uso difensivo di armi da fuoco risulta poco frequente; la percentuale precisa dipende dai reati inclusi e dalla definizione adottata.

**Perché:** occorre citare lo studio originale e indicare il denominatore. Non ho verificato online in questa sessione la specifica percentuale.

### D. Porto d’armi: formulazione causale troppo indistinta

**Originale esatto:**

> John Donohue, economista della Stanford University, ha osservato nel 2017 che la riduzione dei requisiti per il porto d'armi in uno Stato porta a un aumento dei crimini violenti.

**Sostituzione proposta:**

> Uno studio di Donohue e colleghi sulle leggi statunitensi che ampliano il diritto di portare armi ha stimato un aumento dei crimini violenti dopo la loro introduzione.

**Perché:** identifica intervento e paese senza generalizzare a ogni possibile riduzione dei requisiti. Aggiungere il riferimento preciso e la versione effettivamente utilizzata.

## 3. Immigrazione: separare risultati e popolazioni

### A. Eccesso di consenso dichiarato — riga 3372

**Originale esatto:**

> Analisi sugli studi di settore riguardanti l'impatto economico dell'immigrazione rivelano un quadro piuttosto omogeneo.

**Sostituzione proposta:**

> Numerosi studi rilevano benefici economici dell’immigrazione, ma la loro entità e distribuzione dipendono dal contesto, dall’orizzonte temporale e dall’indicatore considerato.

**Perché:** PIL totale, PIL pro capite, salari, occupazione e saldo fiscale non sono intercambiabili. Boubtane è uno studio pertinente, non una rassegna sufficiente a stabilire omogeneità generale.

### B. Il 96% non è documentato dalle note — riga 3374

**Originale esatto:**

> Circa il 96\% degli economisti del lavoro, concordano che i benefici dell'immigrazione superino i costi

**Sostituzione proposta:**

> Una parte importante della letteratura economica individua benefici dell’immigrazione, senza escludere costi di adattamento o effetti differenti fra gruppi sociali.

**Perché:** Clemens e d’Albis non sono sondaggi sul consenso professionale. Il 96% può essere conservato soltanto recuperando indagine originale, anno, campione e domanda esatta.

### C. PIL italiano, occupazione statunitense e migrazione permanente mescolati

**Originale esatto:**

> I risultati hanno evidenziato che i migranti permanenti hanno avuto un impatto positivo sul PIL (circa 139 miliardi di euro all'anno, quasi il 9\% del totale), riducendo leggermente il tasso di disoccupazione (1,2 nuovi posti di lavoro), senza riduzioni significative di salario per la forza lavoro locale

**Sostituzione proposta:**

> Le fonti citate misurano fenomeni diversi. Il rapporto della Fondazione Leone Moressa stima il valore aggiunto prodotto dai lavoratori immigrati in Italia: questo contributo non coincide con un aumento del PIL causalmente attribuibile all’immigrazione. Hong e McLaren, studiando economie locali statunitensi tra il 1980 e il 2000, stimano invece circa 1,2 posti di lavoro locali per ogni immigrato, destinati prevalentemente a lavoratori nativi.

**Perché:**
- **139 miliardi**: valore aggiunto stimato, non necessariamente effetto causale;
- **1,2**: posti per immigrato, non punti di disoccupazione;
- studio USA e rapporto italiano non possono essere presentati come un unico risultato;
- l’abstract NBER documenta effetti favorevoli sui salari dei servizi locali, non una conclusione universale su tutti i salari.

I 139 miliardi e il 9% richiedono riscontro della pagina e dell’anno del rapporto, non verificati qui.

### D. Regolarizzazione: risultato importante, generalizzazione eccessiva — riga 3403

**Originale esatto:**

> hanno osservato come l'ottenimento di un permesso di soggiorno dimezzi il tasso di criminalità, allineandosi a livelli simili degli italiani nativi

**Sostituzione proposta:**

> hanno stimato che l’accesso allo status legale riduce il coinvolgimento nella criminalità nei gruppi studiati. Pinotti rileva una diminuzione di 0,6 punti percentuali rispetto a un livello iniziale dell’1,1\%; Mastrobuoni e Pinotti stimano una riduzione del 50\% della recidiva fra gli immigrati scarcerati considerati. Questi risultati non dimostrano, da soli, un allineamento generale ai livelli degli italiani nativi.

**Perché:** qui le evidenze sono **quasi-sperimentali e causalmente informative**. Il problema non è che siano “solo correlazioni”, ma che il testo confonde criminalità e recidiva e amplia la popolazione di riferimento.

**Gestione delle note:**
- mantenere i due studi primari vicino ai rispettivi risultati;
- usare Marie e Pinotti per l’inquadramento internazionale;
- mantenere Crocitti come contesto;
- spostare Helbling e Meierrieks a un eventuale passaggio sul terrorismo.

### E. Consenso assoluto sulle cause

**Originale esatto:**

> I ricercatori concordano nell'attribuire tale asimmetria non a motivazioni genetiche o culturali, ma principalmente a condizioni socio-economiche.

**Sostituzione proposta:**

> Le differenze osservate richiedono di considerare condizioni socio-economiche, composizione demografica, status giuridico e modalità di rilevazione dei reati; non consentono di attribuire una propensione criminale intrinseca alle diverse nazionalità.

**Perché:** evita un consenso assoluto non dimostrato e resta coerente con le spiegazioni effettivamente discusse dalle fonti.

### F. Problema statistico vicino ai DOI, ma indipendente da essi

**Originale esatto:**

> sono responsabili di circa il 34,7\% dei reati

**Sostituzione proposta:**

> rappresentano circa il 34,7\% delle persone denunciate o arrestate nella rilevazione citata

**Perché:** usare questa sostituzione **solo dopo aver confermato l’indicatore della fonte**. Denunce, arresti, condanne e reati commessi non sono equivalenti.

Anche il rapporto “3,5 volte” va rifatto: con quote 34,7% e 9%, il rapporto grezzo fra tassi stranieri/nativi sarebbe circa **5,4**, non 3,5. Ma sarebbe comunque metodologicamente problematico se il numeratore includesse non residenti e irregolari e il denominatore soltanto residenti.

## 4. Studi fiscali: perlopiù da mantenere

### A. Quebec — riga 3504

**Originale esatto:**

> Uno studio sulle piccole imprese del Quebec trova effetti favorevoli sulle imprese e sui redditi dei lavoratori dopo una riforma fiscale, ma questi risultati non possono essere estesi a qualsiasi taglio delle imposte

**Sostituzione proposta:**

> Un working paper sulle piccole imprese del Quebec rileva, dopo una riforma fiscale del 2014, un’espansione delle imprese beneficiarie, maggiori profitti e aumenti dei redditi dei lavoratori, con benefici particolarmente elevati per i lavoratori che possiedono quote dell’impresa. Questi risultati non possono essere estesi automaticamente a qualsiasi taglio delle imposte

**Perché:** l’abstract conferma i risultati. La precisazione sui lavoratori-proprietari evita di interpretare tutti gli aumenti come salari di dipendenti senza partecipazioni. Lo stato di working paper è una caratteristica editoriale, **non una confutazione metodologica**.

### B. Spesa eurozona — riga 3506

**Originale esatto:**

> Uno studio sulle regioni dell'Eurozona stima che un aumento della spesa pubblica produca un incremento dell'attività economica e dell'occupazione

**Sostituzione proposta:**

> Uno studio sulle regioni dell’Eurozona stima effetti positivi della spesa pubblica sull’attività economica e sull’occupazione, misurati confrontando le risposte delle diverse regioni

**Perché:** rende più esplicita la natura **regionale relativa** della stima. Il resto del paragrafo è già corretto: non identifica la spesa pubblica con i soli trasferimenti ai lavoratori.

### C. Sussidi di disoccupazione — riga 3508

**Valutazione:** mantenere. L’abstract AER conferma effetti elevati sulla spesa e piccoli sul reperimento di lavoro durante la pandemia. La delimitazione a durata, importi e condizioni del mercato è appropriata.

### D. Metanalisi dei moltiplicatori — riga 3510

**Originale esatto:**

> Una metanalisi trova effetti della spesa pubblica maggiori nelle fasi economiche negative.

**Sostituzione facoltativa:**

> Una metaregressione su 98 studi trova moltiplicatori della spesa pubblica maggiori nelle fasi economiche negative.

**Perché:** maggiore precisione, non correzione sostanziale. È corretta anche l’avvertenza successiva contro classifiche automatiche fra strumenti.

## 5. Altri DOI: consigli puntuali

### Cinghiali — riga 3249

**Originale esatto** — il ritorno a capo è presente nel file:

> Secondo dati ISPRA i cinghiali sono raddoppiati in 10 anni, passando da 500 mila del 2010 a 1 milione nel 2020 nonostante il numero dei cacciatori sia stabile dal  
> 1980

**Sostituzione proposta:**

> Una revisione delle tendenze europee documenta l’aumento delle popolazioni di cinghiale e discute le implicazioni dei cambiamenti nel numero dei cacciatori.

**Perché:** una pubblicazione del 2015 non documenta il 2020. Per mantenere i dati italiani occorre una fonte ISPRA specifica. Va verificata separatamente anche la presunta stabilità dei cacciatori dal 1980.

### Istruzione in carcere — riga 3309

**Originale esatto:**

> e talvolta anche di istruzione, che si è dimostrata correlata alla delinquenza

**Sostituzione proposta:**

> e talvolta anche di istruzione. Una metanalisi statunitense rileva che, negli studi con i disegni di ricerca più rigorosi, la partecipazione a programmi educativi in carcere è associata a una minore recidiva, senza un corrispondente miglioramento dimostrato dell’occupazione dopo la scarcerazione

**Perché:** l’abstract riporta **28% di recidiva in meno** nei disegni migliori e nessuna differenza dimostrata nell’occupazione. Il risultato riguarda un intervento educativo specifico, non l’istruzione in generale.

### Eroina farmaceutica — riga 3319

Il periodo che cita Cochrane è già equilibrato. La fonte non basta però a sostenere questa spiegazione precedente:

**Originale esatto:**

> L'eroina pura ha un effetto stabile e prolungato, nascendo come farmaco della Bayer (quella dell'aspirina), riducendo le somministrazioni a 2 al giorno.

**Sostituzione proposta:**

> Nei programmi specialistici, la diacetilmorfina farmaceutica viene somministrata con dosaggi controllati e supervisione sanitaria; frequenza e modalità dipendono dal protocollo clinico.

**Perché:** purezza, durata farmacologica, frequenza delle dosi e origine commerciale non formano il nesso causale descritto.

### Riarmo — righe 3330–3340

Le due fonti sono utili per presentare **prospettive teoriche**, non per risolvere quantitativamente il confronto.

**Originale esatto:**

> Il disarmo funziona solo se universale: se anche un solo Stato continua a riarmarsi, per gli altri diventa rischioso non farlo.

**Sostituzione proposta:**

> Il disarmo può incontrare problemi di fiducia e sicurezza reciproca; accordi parziali possono tuttavia ridurre determinati rischi quando prevedono impegni credibili e verificabili.

**Originale esatto:**

> In sintesi, benché in specifici contesti il riarmo possa fungere da meccanismo di deterrenza, in generale favorisce maggiormente la guerra rispetto alla pace.

**Sostituzione proposta:**

> Le fonti citate illustrano meccanismi attraverso cui il riarmo può alimentare tensioni oppure sostenere la deterrenza, ma non consentono di stabilire quale effetto prevalga in generale.

**Perché:** non è una richiesta di neutralità artificiale: manca nelle citazioni una base comparativa sufficiente alla conclusione generale.

### Settimana di quattro giorni — riga 3350

**Originale esatto:**

> Gli effetti sulla produttività dipendono dal settore e dalla riorganizzazione del lavoro

**Sostituzione proposta:**

> Lo studio citato riguarda soprattutto il benessere e non consente di stabilire un effetto generale sulla produttività

**Perché:** l’abstract Nature documenta 2.896 lavoratori, 141 organizzazioni e 12 aziende di controllo, con miglioramenti del benessere. Il riferimento è pertinente, ma non sostiene direttamente la proposizione settoriale sulla produttività.

### EAT-Lancet — riga 3231

**Originale esatto:**

> quanto invece andrebbe consumato secondo la dieta di riferimento

**Sostituzione proposta:**

> quanto prevede la dieta di riferimento proposta dalla Commissione EAT-Lancet

**Perché:** distingue una proposta scientifica di riferimento da una prescrizione individuale.

Per:

> La carne rossa nel nord America supera il 600\% del consumo consigliato.

va controllata la figura originale: **“600% del riferimento” significa sei volte il riferimento; “600% in più” significa sette volte**. Non correggere il numero senza questo riscontro.

## Priorità operative

1. Correggere **rapporto suicidi/autodifesa** e aggiungere la fonte della metanalisi sulle armi.
2. Separare **139 miliardi italiani**, **1,2 posti statunitensi** e risultati macroeconomici europei.
3. Eliminare o documentare il **96%**.
4. Conservare le evidenze sulla regolarizzazione, delimitandone popolazione ed esito.
5. Mantenere l’impianto della sezione fiscale: è già ben calibrato.