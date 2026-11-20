# Esito dell’analisi

Ho esaminato **`ViaDiMezzo/Libro.tex`, righe 1–1650, mediante `read`**, senza modificare file.

Ho individuato **65 DOI distinti**. Le criticità principali sono:

1. **Due fonti completamente estranee** usate per le percentuali di depressione nei musicisti.
2. **Un DOI errato** nello studio sull’alcol: quello corretto termina in **28544**, non **28514**.
3. Interpretazioni non sostenute dalle fonti: **veto cosciente**, **soglia di uno o due amici**, **effetti dei video divertenti**, **collegamento dei ricordi**.
4. Risultati correlazionali presentati talvolta come meccanismi causali.
5. Una rappresentazione inesatta del confronto fra **WISE Teens e MYRIAD**.
6. Generalizzazioni di campioni specifici a uomini, donne, bambini o popolazione generale.

## Cosa ho verificato online

La discovery tramite codemode ha individuato strumenti REA per analisi di siti, non un normale motore di ricerca bibliografico. Ho quindi interrogato online **Crossref ed Europe PMC**, mediante richieste HTTP.

- Ho recuperato **43 abstract** attraverso la ricerca iniziale Europe PMC, più alcuni abstract Crossref e due ricerche mirate.
- Per altre fonti ho verificato soltanto i metadati.
- Alcune richieste Crossref hanno restituito **429**; non le considero verifiche riuscite.
- **Non ho letto integralmente i 65 articoli**, né controllato sistematicamente repliche, correzioni o ritrattazioni.

Di seguito:
- **A** = abstract consultato online;
- **M** = metadati consultati, non contenuto completo;
- **NV** = contenuto non verificato online.

La valutazione di “solidità” riguarda quindi soprattutto **disegno dichiarato, portata e corrispondenza con il testo**, non una revisione sistematica indipendente.

---

# 1. Inventario completo dei DOI

## A. Realtà, libero arbitrio, dati sociali — righe 202–385

| Fonte e DOI | Verifica | Solidità e corrispondenza |
|---|---|---|
| **Soon et al.**, [10.1038/nn.2112](https://doi.org/10.1038/nn.2112), r. 202 | A | Studio sperimentale di decodifica fMRI. Il riferimento ai segnali precedenti la consapevolezza è pertinente. Non dimostra che tutte le decisioni siano già determinate o che il libero arbitrio non esista. |
| **Koenig-Robert e Pearson**, [10.1038/s41598-019-39813-y](https://doi.org/10.1038/s41598-019-39813-y), r. 216 | A | Riguarda la scelta di **quale immagine immaginare**, con decodifica fino a 11 secondi prima. Non misura un veto nei 200 millisecondi: la deduzione successiva è infondata. |
| **Francis e Wu**, [10.1088/1748-9326/abc047](https://doi.org/10.1088/1748-9326/abc047), r. 300 | A | Pertinente alla distinzione fra variabilità del ghiaccio artico e declino di lungo periodo. **Non ho verificato la corrispondenza esatta dell’immagine**, dei colori e del “40%”. |
| **Grimes**, [10.1371/journal.pone.0147905](https://doi.org/10.1371/journal.pone.0147905), r. 326 | A | Modello matematico con parametri stimati da pochi scandali storici. Interessante come argomento condizionale, debole come “regola” universale di segretezza. |
| **Sandberg et al.**, [10.48550/arXiv.1806.02404](https://doi.org/10.48550/arXiv.1806.02404), r. 336 | NV | Citazione a un preprint arXiv. Il risultato dipende dalle distribuzioni attribuite ai parametri incerti: non è una misura osservativa della probabilità che siamo soli. Il 404 Crossref non dimostra che il DOI sia inesistente: arXiv usa un altro registro. |
| **Campo et al.**, [10.3390/ijerph17207631](https://doi.org/10.3390/ijerph17207631), r. 356 | A | Analisi descrittiva di infortuni mortali italiani 2002–2016, **esclusi gli incidenti stradali lavorativi mortali**. Non è automaticamente il denominatore di tutti i morti sul lavoro. L’abstract riporta inoltre un dato sul sesso da confrontare con le tabelle prima di pubblicare la percentuale. |
| **Bellizzi et al.**, [10.1002/ijgo.13270](https://doi.org/10.1002/ijgo.13270), r. 360 | M | Titolo pertinente alla violenza sulle donne durante COVID-19, ma non ho verificato il contenuto. “Una donna su tre” richiede distinzione fra violenza fisica/sessuale, autore, periodo e territorio; non equivale automaticamente a violenza domestica. |
| **Whitaker et al.**, [10.2105/AJPH.2005.079020](https://doi.org/10.2105/AJPH.2005.079020), r. 361 | A | Grande indagine osservazionale su giovani statunitensi 18–28 anni. Il 49,7% riguarda **le relazioni con violenza**; oltre il 70% riguarda **le relazioni con violenza non reciproca**, non la quota di tutti gli episodi. |
| **Ferrara et al.**, [10.22514/SV141.052018.8](https://doi.org/10.22514/SV141.052018.8), r. 366 | M | Titolo pertinente ai figli uccisi dai genitori in Italia. Non ho verificato la percentuale relativa ai minori di un anno. Un campione di filicidi non descrive tutti i maltrattamenti. |
| **Miller et al.**, [10.1111/cdev.13039](https://doi.org/10.1111/cdev.13039), r. 377 | A | Meta-analisi di 78 studi statunitensi, 20.860 bambini. Buon sostegno al cambiamento storico degli stereotipi. **2018 è l’anno di pubblicazione**, non necessariamente l’anno del campione associato al 72%. |
| **Terrier**, [10.1016/j.econedurev.2020.101981](https://doi.org/10.1016/j.econedurev.2020.101981), r. 380 | NV | Non ho verificato i risultati online. La frase generalizza eccessivamente: materia, paese, età e modalità di valutazione devono essere specificati. Un bias relativo nei voti non implica superiorità generale maschile nelle prove anonime. |
| **Markus et al.**, [10.1027/2151-2604/a000500](https://doi.org/10.1027/2151-2604/a000500), r. 380 | A | Studio longitudinale su 351 alunni. Sostiene differenze nelle relazioni e nel benessere scolastico; **non sostiene la spiegazione “femmine relazioni, maschi attività fisica”**. |
| **Harris et al.**, [10.1080/03075079.2023.2280205](https://doi.org/10.1080/03075079.2023.2280205), r. 383 | M | Studio sulle università britanniche. Non può fondare da solo una soglia generale del divario salariale sotto il 5%. |
| **Boll e Lagemann**, [10.1007/s10272-019-0802-7](https://doi.org/10.1007/s10272-019-0802-7), r. 383 | M | Pertinente al divario salariale europeo e alla sua scomposizione. Non ho verificato le stime nazionali; evitare una soglia unica. La parte “spiegata” non equivale a parte priva di disuguaglianze strutturali. |
| **Adams e Berg**, [10.2139/ssrn.3048711](https://doi.org/10.2139/ssrn.3048711), r. 385 | M | Working paper SSRN sui crowdworker, non sul lavoro remoto in generale. Il DOI non certifica peer review. Le frasi su distrazione, lavori più semplici e politiche di congedo richiedono verifiche/fonti separate. |

## B. Felicità, mindfulness, alcol — righe 415–533

| Fonte e DOI | Verifica | Solidità e corrispondenza |
|---|---|---|
| **Mauss et al.**, [10.1037/a0022010](https://doi.org/10.1037/a0022010), r. 415 | A | Due studi, uno sperimentale, con partecipanti donne. Sostiene effetti paradossali in determinate condizioni, non la prescrizione generale di smettere di cercare la felicità. |
| **Ford et al.**, [10.1521/jscp.2014.33.10.890](https://doi.org/10.1521/jscp.2014.33.10.890), r. 415 | A | Due campioni statunitensi, associazioni con sintomi e storia di depressione. **Non dimostra aumento causale del rischio futuro**. |
| **Wilson et al.**, [10.1126/science.1250830](https://doi.org/10.1126/science.1250830), r. 487 | A | Serie di 11 esperimenti. Pertinente alla difficoltà di restare soli con i pensieri, non a “totale inattività mentale”. La percentuale e le 190 scosse richiedono controllo del testo completo. |
| **Keng et al.**, [10.1016/j.cpr.2011.04.006](https://doi.org/10.1016/j.cpr.2011.04.006), r. 526 | A | Rassegna di studi eterogenei, non dimostrazione che i pensieri si autoregolino sempre senza elaborazione. Fonte pertinente alla regolazione emotiva, ma troppo estesa nella parafrasi. |
| **Jun et al.**, [10.4178/epih.e2023092](https://doi.org/10.4178/epih.e2023092), r. 533 | A | Revisione sistematica/meta-analisi: 139 coorti considerate, 106 nella sintesi quantitativa. Consumo leggero associato ad alcuni tumori; **rischio complessivo di cancro non significativamente aumentato** nella relativa stima, RR 1,02, IC95% 0,99–1,04. Non significa assenza di rischio, ma va evitato “ogni bicchiere produce danni”. |
| **Yoo et al.**, DOI scritto [10.1001/jamanetworkopen.2022.28514](https://doi.org/10.1001/jamanetworkopen.2022.28514), r. 533 | DOI errato | Ho trovato il lavoro per titolo: DOI corretto **[10.1001/jamanetworkopen.2022.28544](https://doi.org/10.1001/jamanetworkopen.2022.28544)**. Abstract consultato: coorte di circa 4,5 milioni di persone, pertinente ad alcol e cancro, non al danno inevitabile di una singola assunzione. |

## C. Bambini, benessere, ambiente e attività fisica — righe 654–688

| Fonte e DOI | Verifica | Solidità e corrispondenza |
|---|---|---|
| **Kanakogi et al.**, [10.1038/s41562-022-01354-2](https://doi.org/10.1038/s41562-022-01354-2), r. 654 | A | Cinque esperimenti, 120 bambini complessivi. Paradigma **controllato dallo sguardo**, non indifferentemente dal tocco. Interessante evidenza precoce, non prova definitiva di morale innata. |
| **Conner et al.**, [10.1371/journal.pone.0171206](https://doi.org/10.1371/journal.pone.0171206), r. 670 | A | RCT preregistrato, 171 giovani, 14 giorni. Miglioramenti di vitalità e flourishing nel gruppo che riceveva frutta e verdura; **non di depressione, ansia o umore**. Formulazione attuale prudente, ma specificabile. |
| **Layous et al.**, [10.1371/journal.pone.0051380](https://doi.org/10.1371/journal.pone.0051380), r. 670 | A | Esperimento in 19 classi, bambini 9–11 anni. Miglior benessere in entrambe le condizioni; vantaggio specifico degli atti gentili soprattutto nell’accettazione dei pari. |
| **Schneider et al.**, [10.7554/eLife.81241](https://doi.org/10.7554/eLife.81241), r. 670 | A | Osservazioni ripetute nella vita quotidiana, 247 partecipanti nella fase intensiva. Associazioni con benessere e ossitocina salivare; non prova il meccanismo causale cerebrale degli abbracci. |
| **Romney et al.**, [10.3390/ijerph20075340](https://doi.org/10.3390/ijerph20075340), r. 670 | A | 104 universitari, associazioni fra abbracci e risposta del cortisolo al risveglio. **Non misura ossitocina**. |
| **Scatliffe et al.**, [10.1016/j.ijnss.2019.09.009](https://doi.org/10.1016/j.ijnss.2019.09.009), r. 670 | A | Revisione sistematica di 17 studi sulle interazioni genitore–neonato. Pertinente, ma non direttamente generalizzabile agli abbracci fra adulti. |
| **Schertz et al.**, [10.1016/j.jenvp.2022.101852](https://doi.org/10.1016/j.jenvp.2022.101852), r. 671 | M | Titolo pertinente ad ambiente, affetti e cognizione. **Non è una fonte per prescrivere sette ore di sonno o una dose settimanale di esercizio**. |
| **Kadoglou et al.**, [10.1111/jcap.12445](https://doi.org/10.1111/jcap.12445), r. 676 | A | Indagine su 443 genitori di bambini prescolari. Associazione fra permissività e ansia; gli autori chiedono ulteriori studi causali. |
| **Haghshenas et al.**, [10.1038/s41598-024-77268-y](https://doi.org/10.1038/s41598-024-77268-y), r. 676 | A | Studio trasversale su 197 adolescenti iraniani. Risultato contestuale, non prova universale del danno della permissività o dell’efficacia dell’autoritarismo. |
| **Timpano et al.**, [10.1891/0889-8391.29.2.95](https://doi.org/10.1891/0889-8391.29.2.95), r. 676 | A | 227 giovani adulti non clinici; stili genitoriali e sensibilità all’ansia. **Non osservazione prospettica di bambini che sviluppano ansia**. |
| **Hammond e Lewis**, [10.1007/978-3-319-45264-7_8](https://doi.org/10.1007/978-3-319-45264-7_8), r. 681 | M | Capitolo con risultati preliminari di un sondaggio volontario. Preferenze dichiarate, non efficacia sperimentale né rappresentatività di 135 paesi. |
| **Wang, Ziqiong, et al.**, [10.3389/fpubh.2024.1396184](https://doi.org/10.3389/fpubh.2024.1396184), r. 684 | A | Coorte di anziani cinesi inizialmente socialmente inattivi. Associazione con mortalità, non prova che socializzare ogni giorno allunghi la vita a chiunque. |
| **Vitale et al.**, [10.1016/j.jenvp.2022.101876](https://doi.org/10.1016/j.jenvp.2022.101876), r. 685 | M | Il titolo specifica **18 paesi**, in contrasto con “14 diversi Stati europei”. Numerosità e dettagli da ricontrollare. |
| **Chekroud et al.**, [10.1016/S2215-0366(18)30227-X](https://doi.org/10.1016/S2215-0366(18)30227-X), r. 688 | A | Grande studio trasversale: 1.237.194 persone. I 1,49 giorni sono il confronto fra attivi e inattivi bilanciati per covariate, **non specificamente inattivi più ricchi**. Non dimostra dose ottimale causale o andamento gaussiano. |
| **Årnes et al.**, [10.1371/journal.pone.0285041](https://doi.org/10.1371/journal.pone.0285041), r. 688 | A | Coorte di 10.732 persone su attività fisica e **tolleranza al dolore**. Non sostiene la spiegazione del peggioramento del benessere da sovrallenamento. |

## D. Social, preoccupazioni, pause e depressione — righe 701–864

| Fonte e DOI | Verifica | Solidità e corrispondenza |
|---|---|---|
| **Karunaratne et al.**, [10.1109/CHUSER.2011.6163779](https://doi.org/10.1109/CHUSER.2011.6163779), r. 701 | M | Contributo congressuale sulle interazioni uomo–computer. Non ho verificato l’origine del grafico storico: se riprodotto da fonte precedente, occorre citarla. |
| **Nguyen et al.**, [10.1108/MHSI-11-2023-0117](https://doi.org/10.1108/MHSI-11-2023-0117), r. 705 | A | Indagine trasversale, 304 studenti vietnamiti. Sostiene associazioni fra uso passivo, autostima e soddisfazione; non prova benefici dell’uso attivo o sviluppo di narcisismo. |
| **Meijer e Robbers**, [10.1098/rspb.2014.0210](https://doi.org/10.1098/rspb.2014.0210), r. 718 | A | Studio sul campo pertinente all’uso spontaneo delle ruote da parte di topi selvatici. “Comportamento intenzionale” e gratificazione di tutte le specie menzionate eccedono quanto verificato. |
| **Cha et al.**, [10.1371/journal.pone.0294553](https://doi.org/10.1371/journal.pone.0294553), r. 723 | A | Indagine osservazionale coreana, con propensity matching. Riguarda **smartphone**, non soltanto social. Quattro ore non è una soglia causale universale. |
| **Przybylski e Weinstein**, [10.1177/0956797616678438](https://doi.org/10.1177/0956797616678438), r. 723 | A | Analisi preregistrata su 120.115 adolescenti inglesi. Relazioni non lineari con uso degli schermi, diverse per attività e giorni; non prescrizione generale di 1–2 ore di social. |
| **LaFreniere e Newman**, [10.1016/j.beth.2019.07.003](https://doi.org/10.1016/j.beth.2019.07.003), r. 819 | A | 29 persone con ansia generalizzata, diario terapeutico e verifica degli esiti per 30 giorni. Il 91,4% è corretto nel contesto, **non “non si realizzeranno mai”**. |
| **Riedl et al.**, [10.1007/s41542-022-00141-9](https://doi.org/10.1007/s41542-022-00141-9), r. 832 | A | 34 lavoratori, pause guidate di movimento o rilassamento. Non video divertenti. Risultati circoscritti su umore e attenzione. |
| **Batista-Ferreira et al.**, [10.47626/1679-4435-2023-1213](https://doi.org/10.47626/1679-4435-2023-1213), r. 832 | A | Studio descrittivo-esplorativo su 70 lavoratori, intervento di pause attive. Non prova sperimentale della produttività oggettiva. |
| **Spagnol**, [10.47626/1679-4435-2023-857](https://doi.org/10.47626/1679-4435-2023-857), r. 832 | A | Contributo di riflessione sull’importanza delle pause, non sperimentazione che quantifichi effetti dei video. |
| **Blasche et al.**, [10.3390/healthcare9101330](https://doi.org/10.3390/healthcare9101330), r. 832 | A | Studio trasversale sui **determinanti del comportamento di pausa**, non prova dell’efficacia delle distrazioni. |
| **Milner e Cote**, [10.1111/j.1365-2869.2008.00718.x](https://doi.org/10.1111/j.1365-2869.2008.00718.x), r. 834 | A | Rassegna sui sonnellini in adulti sani. Sostiene possibili benefici, non una superiorità generale sul caffè verificata qui. |
| **Yonemitsu et al.**, [10.1057/s41599-018-0138-0](https://doi.org/10.1057/s41599-018-0138-0), r. 834 | A | Esperimento su 40 persone, generazione di nomi per riso e tè. Evidenza circoscritta a pensiero divergente, non miglioramento generale garantito della creatività. |
| **Vaillancourt et al.**, [10.1503/cmaj.180352](https://doi.org/10.1503/cmaj.180352), r. 864 | M | **Fonte inconferente**: partecipazione di pazienti e paramedici alla ricerca nell’emergenza preospedaliera. |
| **Wen et al.**, [10.3389/fnins.2018.01003](https://doi.org/10.3389/fnins.2018.01003), r. 864 | A | **Fonte inconferente**: connettività cerebrale durante compiti su filmati di animali, 12 partecipanti. Nessun sostegno alle percentuali di depressione nei musicisti. |

## E. Identità, interventi scolastici, memoria e socialità — righe 1069–1521

| Fonte e DOI | Verifica | Solidità e corrispondenza |
|---|---|---|
| **Heintz e Ruch**, [10.1515/humor-2017-0089](https://doi.org/10.1515/humor-2017-0089), r. 1069 | A | Studi con interviste cognitive su una scala di umorismo autosvalutante. Non dimostra una relazione generale dose-risposta “più ci prendiamo in giro, più siamo felici”. |
| **Hounkpatin et al.**, [10.1016/j.archger.2025.105763](https://doi.org/10.1016/j.archger.2025.105763), r. 1111 | A | Coorte inglese, 6.031 persone ≥50 anni, 14 anni. Relazione bidirezionale fra solitudine e multimorbilità. **Non identifica uno o due rapporti come soglia sufficiente**. |
| **Harvey et al.**, [10.1016/j.brat.2023.104408](https://doi.org/10.1016/j.brat.2023.104408), r. 1125 | A | Studio controllato **non randomizzato**, 1.071 adolescenti. Peggioramenti soprattutto subito dopo l’intervento; al follow-up molte differenze non restano dopo correzione multipla. La parafrasi temporale è fuorviante. |
| **Dejonckheere et al.**, [10.1038/s41598-021-04262-z](https://doi.org/10.1038/s41598-021-04262-z), r. 1126 | A | Trasversale, 7.443 partecipanti in 40 paesi. Gli autori escludono esplicitamente conclusioni causali. |
| **Kuyken et al., MYRIAD**, [10.1136/ebmental-2021-300396](https://doi.org/10.1136/ebmental-2021-300396), r. 1126 | A | Grande trial cluster-randomizzato, 8.376 studenti. **Nessuna superiorità** sui principali esiti a un anno; non equivale a un peggioramento generalizzato come quello attribuito a WISE Teens. |
| **Hunter et al.**, [10.3389/fpsyg.2019.00722](https://doi.org/10.3389/fpsyg.2019.00722), r. 1259 | A | 36 persone, misure ripetute per otto settimane. Associazione fra esperienza naturale e calo del cortisolo; non stabilisce una prescrizione universale di 20 minuti tre volte la settimana. |
| **Zwiky et al.**, [10.3389/fnbeh.2024.1396811](https://doi.org/10.3389/fnbeh.2024.1396811), r. 1259 | A | fMRI su 257 persone: preferenze cinematografiche associate a reazioni a **volti emotivi**, non prova che guardare thriller produca assuefazione. |
| **Colombo et al.**, [10.1007/s10902-024-00721-2](https://doi.org/10.1007/s10902-024-00721-2), r. 1355 | NV | Titolo pertinente a savoring e ricordo; disegno, durata ed effetto non verificati online. La frase è plausibile, ma non la considero confermata. |
| **Meade et al.**, [10.1038/s41598-024-80591-z](https://doi.org/10.1038/s41598-024-80591-z), r. 1356 | A | Studio esplorativo su **18 anziani** durante il lockdown, con app audio-video. Non prova specificamente diario della gratitudine o mindfulness. |
| **Kosak et al.**, [10.1016/j.actpsy.2019.01.003](https://doi.org/10.1016/j.actpsy.2019.01.003), r. 1357 | A | 473 partecipanti. Effetto sul giudizio retrospettivo immediato; chi ricordava meno di quattro eventi mostrava l’effetto opposto. Non dimostra benefici durevoli della pratica settimanale. |
| **Kyung et al.**, [10.1016/j.jesp.2009.09.003](https://doi.org/10.1016/j.jesp.2009.09.003), r. 1358 | A | Esperimenti pertinenti: rievocazione concreta → evento percepito più vicino; astratta → più lontano. Non misura automaticamente “vita più piena”. |
| **Kim e Zauberman**, [10.1037/a0017686](https://doi.org/10.1037/a0017686), r. 1358 | M | **Incongruenza tematica**: il titolo riguarda tempo anticipato e sconto temporale, non ricordi autobiografici collegati fra loro. |
| **Levy et al.**, [10.1037/0022-3514.83.2.261](https://doi.org/10.1037/0022-3514.83.2.261), r. 1411 | A, ricerca per titolo | Coorte di 660 persone: differenza osservata di 7,5 anni. La cautela sulla non causalità già presente è appropriata. Eviterei però “anche fino a”, che suggerisce una promessa individuale. |
| **Hart**, [10.1089/ict.2023.29074.jha](https://doi.org/10.1089/ict.2023.29074.jha), r. 1521 | M | Fonte secondaria sulla Harvard Study of Adult Development, non pubblicazione primaria di un singolo studio durato 85 anni. |
| **Wang, Fan, et al.**, [10.1038/s41562-023-01617-6](https://doi.org/10.1038/s41562-023-01617-6), r. 1521 | A | Meta-analisi di 90 coorti, circa 2,2 milioni di persone. Buon sostegno all’associazione con mortalità; **non misura direttamente felicità o superiorità delle “relazioni profonde” rispetto a tutti gli altri fattori**. |

---

# 2. Sostituzioni consigliate

Gli **originali riportati sotto sono estratti letterali**, anche quando presentano errori grammaticali. Le sostituzioni riguardano il testo argomentativo; le note bibliografiche vanno mantenute soltanto dove pertinenti.

## 2.1 Libero arbitrio: eliminare il “veto” dedotto dall’errore predittivo

**Righe 216–217 — DOI Koenig-Robert/Pearson**

**Originale**
> Questo significa tra i partecipanti, qualcuno in quei 200 millisecondi sia riuscito ad esercitare un 'veto consapevole' e inibire l'impulso prima di agire.

**Sostituzione**
> Un’accuratezza inferiore al 100\% non dimostra l’esistenza di un veto cosciente: può dipendere anche dai limiti della misurazione e del modello predittivo. Questo studio riguardava la scelta di un’immagine mentale, non la capacità di interrompere un movimento.

**Perché:** è l’errore inferenziale più netto del capitolo. L’imprecisione di una previsione non identifica il processo che l’ha resa imprecisa.

**Riga 202 — DOI Soon**

**Originale**
> ha identificato attività corticali che permettevano di predire la scelta (pulsante destro o sinistro) fino a 10 secondi prima della consapevolezza della decisione.

**Sostituzione**
> ha identificato segnali corticali che permettevano di prevedere la scelta fra due pulsanti con accuratezza superiore al caso, fino a circa 10 secondi prima della consapevolezza riferita dai partecipanti. Il risultato non dimostra che ogni decisione sia già determinata.

**Perché:** distingue previsione probabilistica, esperienza riferita e determinismo.

---

## 2.2 Complotti: un modello non è una legge

**Righe 326–330 — DOI Grimes**

**Originale**
> Un complotto può restare segreto per 5 anni se ci sono meno di 2521 persone a conoscenza e, 100 anni se i cospiratori sono meno di 125.

**Sostituzione**
> Nel modello di Grimes, la probabilità che un complotto venga scoperto aumenta con il numero dei partecipanti e con il tempo. Le stime numeriche dipendono però dalle ipotesi e dai parametri adottati e non costituiscono soglie universali.

**Originale**
> non sono riuscite ad eludere questa regola

**Sostituzione**
> mostrano che anche organizzazioni grandi e riservate possono subire fughe di informazioni

**Perché:** gli esempi storici servono a parametrizzare il modello; non ne dimostrano validità universale.

**Righe 336–338 — DOI Sandberg**

**Originale**
> La vita complessa dipende da un equilibrio delicatissimo, rendendo il nostro caso forse unico. Se l’umanità scomparisse, potremmo lasciare l’universo privo di altre forme di vita complesse.

**Sostituzione**
> Alcuni modelli ammettono che le civiltà tecnologiche siano estremamente rare. Non sappiamo però quanto siano diffuse la vita semplice e quella complessa: lo studio citato non dimostra che la scomparsa dell’umanità lascerebbe l’universo privo di vita complessa.

**Perché:** una stima condizionata sulle civiltà non autorizza conclusioni su tutte le forme di vita complessa. **Contenuto dello studio non verificato integralmente.**

---

## 2.3 Morti sul lavoro: separare esposizione e biologia

**Righe 356–357 — DOI Campo**

**Originale**
> Statisticamente, gli uomini, grazie alla loro conformazione fisica possono fare lavori più fisicamente logoranti e pericolosi.

**Sostituzione**
> Una parte della differenza può dipendere dalla diversa distribuzione di uomini e donne fra settori, mansioni ed esposizioni professionali. Per comprenderla occorre confrontare anche ore lavorate, condizioni di sicurezza e rischio a parità di mansione.

**Perché:** lo studio descrive eventi e rischi lavorativi, non dimostra che la conformazione fisica spieghi la differenza.

Per il dato “più del 90%” suggerisco una **fonte statistica nazionale con anno e denominatore espliciti**, invece di estendere questo campione a tutti gli incidenti.

---

## 2.4 Violenza sulle donne: chiarire quale prevalenza

**Riga 360 — DOI Bellizzi**

**Originale**
> Una donna su tre ha subito violenza domestica

**Sostituzione**
> Le stime sulla violenza contro le donne cambiano secondo il territorio, il periodo considerato, il tipo di violenza e il rapporto con l’autore. La prevalenza va quindi riportata insieme alla definizione utilizzata.

**Perché:** il contenuto della fonte non è stato verificato; la formula attuale può confondere violenza domestica con categorie più ampie.

### Violenza reciproca: correggere il denominatore

**Riga 361 — DOI Whitaker**

**Originale**
> Nella metà dei casi di coppia, la violenza è reciproca, mentre nell'altra metà il 70\% degli episodi di violenza è commessa dalle donne

**Sostituzione**
> Nel campione di giovani adulti statunitensi studiato, circa metà delle relazioni in cui era riportata violenza presentava violenza reciproca. Fra le relazioni con violenza non reciproca, oltre il 70\% riportava una donna come autrice. Questi dati non equivalgono alla quota femminile di tutti gli episodi di violenza e non descrivono da soli gravità, coercizione o contesto.

**Perché:** “relazioni” ed “episodi” non sono intercambiabili; il campione non rappresenta tutte le coppie.

### Filicidi

**Riga 366 — DOI Ferrara**

**Originale**
> Gli omicidi di bambini sotto l'anno di età sono compiute da donne nella maggioranza dei casi

**Sostituzione**
> Per confrontare gli autori dei filicidi occorre distinguere l’età delle vittime e specificare paese, periodo e criteri di inclusione. Questi dati non sono direttamente confrontabili con quelli sui maltrattamenti, che includono anche la trascuratezza.

**Perché:** la percentuale non è stata verificata; nel paragrafo si accostano fenomeni e denominatori diversi.

---

## 2.5 Scienza e scuola: evitare generalizzazioni di genere

**Riga 377 — DOI Miller**

**Originale**
> Nel 2018 la percentuale scese al 72\%, anche se risulta ancora piuttosto alta

**Sostituzione**
> Una meta-analisi pubblicata nel 2018 ha rilevato che, negli studi statunitensi più recenti, le rappresentazioni degli scienziati erano diventate meno esclusivamente maschili, pur mantenendo uno stereotipo di genere.

**Perché:** non trasforma l’anno di pubblicazione in una rilevazione effettuata in quell’anno.

**Riga 380 — DOI Terrier**

**Originale**
> osservano che, quando chi valuta non conosce il sesso dello studente, gli uomini tendono a ottenere punteggi più alti.

**Sostituzione**
> confrontano valutazioni anonime e non anonime per studiare possibili differenze di trattamento. I risultati devono essere riferiti alle materie e al contesto esaminati, senza estenderli al rendimento generale di ragazzi e ragazze.

**Perché:** la formulazione attuale confonde bias valutativo e differenza generale di prestazione. **Risultato specifico da verificare nel lavoro.**

**Riga 380 — DOI Markus**

**Originale**
> le bambine sono più felici a scuola, perchè le femmine ottengono più piacere dalle relazioni sociali, mentre i maschi più dall'attività fisica, che però a scuola è limitata.

**Sostituzione**
> nello studio, le bambine riportavano in media relazioni migliori con gli insegnanti e un atteggiamento più positivo verso la scuola. Il lavoro esamina il ruolo delle relazioni sociali, ma non dimostra che il minore benessere dei maschi dipenda dalla limitazione dell’attività fisica.

**Perché:** la seconda spiegazione non compare fra i risultati dell’abstract.

---

## 2.6 Divario salariale: niente soglia unica o spiegazione morale

**Riga 383 — DOI Harris; Boll/Lagemann**

**Originale**
> Con questi pesi, la distanza può scendere sotto al 5\%

**Sostituzione**
> Considerando ore lavorate, professione e altre caratteristiche, il divario stimato può ridursi, ma l’entità varia fra paesi, settori e modelli statistici. La parte spiegata da queste caratteristiche non è necessariamente priva di disuguaglianze strutturali.

**Perché:** evita una percentuale generalizzata e l’equivalenza fra “statisticamente spiegato” e “socialmente neutrale”.

**Riga 385 — DOI Adams/Berg**

**Originale**
> Le donne infatti, impegnate nella cura domestica, risultato più occupate e distratte, così devono accettare lavori più semplici e meno retribuiti.

**Sostituzione**
> Fra i crowdworker, i carichi di cura possono essere associati a minore disponibilità di tempo e a maggiori interruzioni. Per stabilire quanto questi fattori spieghino il divario occorre però distinguere i risultati osservati dalle possibili interpretazioni.

**Perché:** “distratte” suggerisce un tratto personale; “devono accettare lavori più semplici” è una catena causale non verificata.

La conclusione successiva sui congedi parentali necessita **una fonte autonoma**.

---

## 2.7 Ricerca della felicità: distinguere ossessione, associazione e causalità

**Riga 415 — DOI Mauss**

**Originale**
> per cercare la felicità, tra le cose da fare c'è proprio lo smettere di cercare

**Sostituzione**
> attribuire un’importanza eccessiva al sentirsi felici può, in alcune condizioni, aumentare la delusione per le proprie emozioni e ridurre il benessere

**Perché:** lo studio non prescrive di abbandonare obiettivi e attività che favoriscono benessere.

**Riga 415 — DOI Ford**

**Originale**
> In alcuni casi attribuire troppa importanza alla felicità può aumentare il rischio di depressione

**Sostituzione**
> In due campioni statunitensi, attribuire un’importanza estrema alla felicità risultava associato a maggiori sintomi depressivi o a una storia di depressione; lo studio non stabilisce la direzione causale del rapporto

**Perché:** non è uno studio prospettico sull’incidenza della depressione.

---

## 2.8 Scosse e noia: non chiamarla inattività mentale

**Riga 487 — DOI Wilson**

**Originale**
> In condizioni di totale inattività mentale, il cervello umano può preferire anche stimoli spiacevoli pur di ‘sentire qualcosa’.

**Sostituzione**
> In questo contesto sperimentale, una parte dei partecipanti si è somministrata scosse mentre era lasciata sola con i propri pensieri. Il risultato non indica assenza di attività mentale e non dimostra che la noia fosse l’unica motivazione.

**Perché:** i partecipanti stavano pensando; curiosità e altre motivazioni non vanno escluse senza misurazione.

Anche **“La metà dei partecipanti”** andrebbe sospeso finché non siano controllati campione ed eventuali differenze fra sottogruppi.

---

## 2.9 Mindfulness: non promettere autoregolazione sufficiente

**Riga 526 — DOI Keng**

**Originale**
> i pensieri che notiamo e mettiamo da parte, dedicando la nostra attenzione ad altro, spesso si autoregoleranno da soli, senza bisogno che vengano spiegati, elaborati o interpretati con il pensiero.

**Sostituzione**
> osservare i pensieri senza reagire automaticamente può contribuire alla regolazione emotiva. Questo non significa che ogni difficoltà si risolva da sola o che comprendere ed elaborare un’esperienza sia inutile.

**Perché:** la rassegna sostiene possibili benefici della mindfulness, non l’inutilità generale dell’elaborazione psicologica.

---

## 2.10 Alcol: rischio non significa danno certo a ogni bicchiere

**Riga 533 — DOI Jun e Yoo**

**Originale**
> Non esiste una soglia sicura: anche un bicchiere al giorno, o ogni tanto, produce effetti nocivi

**Sostituzione**
> Anche consumi bassi possono aumentare il rischio di alcuni tumori. Non è stata identificata una soglia di consumo sicuramente priva di rischio oncologico, ma questo non significa che ogni singolo bicchiere produca un danno clinicamente osservabile.

**Perché:** distingue rischio probabilistico e danno individuale certo; i lavori citati non sostengono tutti gli effetti su cervello e fegato elencati nel periodo precedente.

**Correzione bibliografica esatta**

- Originale: `https://doi.org/10.1001/jamanetworkopen.2022.28514`
- Sostituzione: `https://doi.org/10.1001/jamanetworkopen.2022.28544`

Andrebbe aggiornato anche il numero dell’articolo a **e2228544**.

---

## 2.11 Bambini e morale: descrivere il compito effettivo

**Riga 655 — DOI Kanakogi**

**Originale**
> a selezionare (ad esempio tramite tocco o sguardo) la sua rimozione dallo schermo

**Sostituzione**
> a dirigere lo sguardo verso l’aggressore, attivando così un evento in cui una pietra lo schiacciava sullo schermo

**Perché:** il paradigma era gaze-contingent; non era una generica scelta mediante tocco. La prudenza interpretativa già presente nel paragrafo è buona.

---

## 2.12 Benessere: separare gli esiti misurati

**Riga 670 — DOI Schneider, Romney, Scatliffe**

**Originale**
> Il contatto fisico positivo, come gli abbracci, può aumentare il rilascio di ossitocina e favorire il benessere

**Sostituzione**
> Il contatto affettuoso e desiderato è stato associato a migliori indicatori di benessere e, in alcuni studi, a variazioni dell’ossitocina salivare o del cortisolo. Queste associazioni non dimostrano un unico meccanismo causale.

**Perché:** le tre fonti studiano popolazioni e biomarcatori diversi.

**Righe 670–671 — DOI Schertz**

**Originale**
> Inoltre si raccomandano sette ore di  
> sonno e, mezz'ora di esercizio fisico al giorno per minimo tre volte la settimana, meglio se all'aria aperta in quanto si tende a fare più pensieri positivi rispetto allo stare al chiuso

**Sostituzione**
> Sonno adeguato e attività fisica regolare sono importanti per la salute. Le raccomandazioni quantitative dipendono dall’età e dalle condizioni individuali e richiedono fonti specifiche. Gli effetti dell’ambiente naturale sull’umore costituiscono una questione distinta.

**Perché:** la fonte sull’ambiente non sostiene le dosi di sonno ed esercizio.

### Genitorialità

**Riga 676 — tre DOI sugli stili genitoriali**

**Originale**
> la mancanza di limiti e di una disciplina coerente può contribuire allo sviluppo di ansia nei bambini.

**Sostituzione**
> alcuni studi osservazionali hanno rilevato associazioni fra stili genitoriali permissivi e indicatori di ansia. Non consentono però di isolare un effetto causale della mancanza di limiti, né di escludere influenze reciproche fra genitori e figli.

**Perché:** campioni differenti, misure diverse, possibile causalità bidirezionale.

### Riposo

**Riga 681 — DOI Rest Test**

**Originale**
> Le attività considerate riposanti, inoltre, non sono state quelle meno faticose, ma quelle in solitaria

**Sostituzione**
> Fra i volontari del sondaggio, molte delle attività più frequentemente indicate come riposanti erano svolgibili da soli. Il risultato descrive preferenze dichiarate, non dimostra che la solitudine sia più riposante per tutti.

**Perché:** non confonde popolarità delle risposte con efficacia comparativa.

---

## 2.13 Blue space: correggere il territorio

**Riga 685 — DOI Vitale**

**Originale**
> Una ricerca inglese condotta su 15.000 persone in 14 diversi Stati europei

**Sostituzione**
> Un’analisi internazionale condotta in 18 paesi

**Perché:** il titolo stesso della fonte indica 18 paesi. **Numerosità e distribuzione geografica completa restano da verificare.**

---

## 2.14 Esercizio: correggere confronto, curva e spiegazione

**Riga 688 — DOI Chekroud**

**Originale**
> I risultati hanno osservato che le persone fisicamente attive riportavano mediamente 1,49 giorni emotivamente negativi in meno ogni mese, quindi, 18 giorni di disagio in meno all'anno, rispetto alle persone inattive, ma più ricche.

**Sostituzione**
> Le persone fisicamente attive riportavano in media 1,49 giorni di cattiva salute mentale in meno nell’ultimo mese rispetto alle persone inattive comparabili per diverse caratteristiche, incluso il reddito. Trattandosi di uno studio trasversale, questa differenza non equivale a un beneficio annuale causato dall’esercizio.

**Originale**
> No, troviamo anche in questo fenomeno un andamento gaussiano, quindi se ci si allena troppo, o troppo poco, il benessere diminuisce.

**Sostituzione**
> L’associazione non era lineare: quantità maggiori di esercizio non corrispondevano sempre a migliori indicatori di salute mentale. Il disegno dello studio non permette però di stabilire una dose ottimale valida per tutti.

**Originale**
> Tuttavia, questo effetto potrebbe dipendere anche da fattori come stress da prestazione o sovraccarico fisico

**Sostituzione**
> Le ragioni di questa associazione richiedono ulteriori studi e non possono essere identificate con certezza da questi dati

**Perché:** “gaussiano” non è il termine appropriato; annualizzazione e confronto con persone più ricche sono impropri. **Rimuovere da quest’ultima frase il DOI Årnes**, che studia tolleranza al dolore.

---

## 2.15 Social: non equiparare dispositivi, piattaforme e modalità d’uso

**Riga 705 — DOI Nguyen**

**Originale**
> Chi usa i social network in modo attivo, ovvero pubblicando contenuti, può trarne benefici, anche se esiste il rischio di sviluppare comportamenti narcisistici.

**Sostituzione**
> Gli effetti dell’uso dei social possono variare secondo modalità, contenuti e caratteristiche personali. Lo studio qui citato riguarda l’uso passivo e non permette di concludere che pubblicare contenuti produca benefici o favorisca il narcisismo.

**Perché:** la fonte copre soltanto una parte dell’affermazione.

**Riga 718 — DOI Meijer**

**Originale**
> mostrando un comportamento intenzionale

**Sostituzione**
> mostrando che l’uso della ruota può verificarsi spontaneamente anche fuori dalla cattività

**Perché:** osservare una scelta spontanea non dimostra consapevolezza dell’intenzione o la stessa gratificazione in tutte le specie.

**Riga 723 — DOI Cha; Przybylski/Weinstein**

**Originale**
> Alcuni studi suggeriscono che un uso moderato dei social (1–2 ore al giorno) possa essere associato a migliori indicatori di benessere rispetto a un uso nullo, probabilmente perché permette di mantenere contatti sociali e senso di appartenenza

**Sostituzione**
> Alcune indagini su smartphone e uso ricreativo degli schermi hanno trovato associazioni non lineari con il benessere. Non stabiliscono però una dose ideale di social valida per tutti, né dimostrano che gli eventuali vantaggi dipendano dal senso di appartenenza.

**Perché:** misura, soglia e spiegazione causale sono state estese oltre i risultati.

---

## 2.16 Preoccupazioni: il periodo di osservazione conta

**Riga 819 — DOI LaFreniere/Newman**

**Originale**
> circa il 91\% delle loro preoccupazioni non si è mai realizzato.

**Sostituzione**
> il 91,4\% delle previsioni preoccupanti registrate da 29 partecipanti non si è verificato nel periodo di osservazione degli esiti, durato 30 giorni.

**Perché:** “mai” è più forte di quanto il protocollo possa dimostrare. È già utile la cautela successiva sulla non generalizzabilità.

---

## 2.17 Pause: le fonti non studiano video divertenti

**Riga 832 — quattro DOI sulle pause**

**Originale**
> Alcuni studi suggeriscono che brevi pause con contenuti piacevoli, come video divertenti, possono migliorare l’umore e facilitare il ritorno al lavoro dopo situazioni stressanti, con possibili benefici indiretti sulla produttività

**Sostituzione**
> Alcuni studi su brevi pause di movimento o rilassamento hanno osservato benefici su specifici indicatori di umore, recupero o attenzione. Le fonti citate non dimostrano che guardare video divertenti migliori la produttività.

**Perché:** i riferimenti includono interventi diversi, uno studio sui determinanti delle pause e un contributo di riflessione.

**Riga 834 — DOI Milner/Cote**

**Originale**
> un breve pisolino di 15-20 minuti può essere più efficace del caffè per aumentare l’energia e la concentrazione.

**Sostituzione**
> un breve sonnellino può migliorare vigilanza e alcune prestazioni cognitive; l’effetto varia secondo durata, orario e caratteristiche individuali.

**Perché:** la superiorità sul caffè non è confermata dall’abstract consultato.

**Riga 834 — DOI Yonemitsu**

**Originale**
> suggerisce che chiudere gli occhi per due minuti, può stimolare la generazione di idee più creative e flessibili.

**Sostituzione**
> in un esperimento su 40 partecipanti, tenere gli occhi chiusi durante un compito di ideazione ha favorito la produzione di idee divergenti. Non sappiamo quanto il risultato si estenda alla creatività quotidiana.

**Perché:** rende esplicita la portata limitata dell’esperimento.

---

## 2.18 Musicisti: ritirare percentuali e riferimenti

**Riga 864 — DOI Vaillancourt; Wen**

**Originale**
> Alcuni studi hanno evidenziato come musicisti professionisti e V.I.P., le quali vite vengono viste come perfette, soffrano di depressione in percentuali significativamente maggiori rispetto alla media della popolazione, con valori che possono variare da circa il 36\% fino al 69\%.

**Sostituzione**
> Fama e successo professionale non escludono difficoltà psicologiche. Le fonti qui citate, tuttavia, non riguardano la depressione nei musicisti e non consentono di quantificarne la prevalenza.

**Perché:** **entrambi i DOI sono estranei all’affermazione**. Eliminare anche le frasi successive con “tre volte” e “13–20%”, finché non siano disponibili fonti pertinenti e confrontabili per diagnosi, strumenti e periodo.

---

## 2.19 Autoironia e relazioni: evitare formule universali

**Riga 1069 — DOI Heintz/Ruch**

**Originale**
> più frequentemente riusciamo a prenderci in giro, più tendiamo ad essere felici

**Sostituzione**
> alcune forme di autoironia possono accompagnarsi a emozioni positive e relazioni migliori, mentre altre forme di umorismo autosvalutante possono avere significati ed effetti diversi

**Perché:** lo studio chiarisce il significato delle risposte a una scala; non stabilisce che più autoironia produca più felicità.

**Riga 1111 — DOI Hounkpatin**

**Originale**
> Anche solo una o due relazioni profonde e autentiche (amici intimi, un partner, familiari stretti) in cui ti senti compreso e al sicuro, bastano a garantire i benefici sul benessere.

**Sostituzione**
> Anche una cerchia ristretta di relazioni significative può essere importante. Lo studio citato, però, non identifica un numero minimo di rapporti sufficiente a garantire il benessere.

**Perché:** “una o due” e “garantire” non derivano dal lavoro.

---

## 2.20 WISE Teens: correggere il follow-up

**Riga 1125 — DOI Harvey**

**Originale**
> I risultati hanno osservato che, otto mesi dopo la conclusione dell’esperimento, gli studenti del primo gruppo presentavano livelli più elevati di depressione, ansia e difficoltà nella gestione delle emozioni rispetto al secondo gruppo, oltre a peggiori rapporti con i genitori.

**Sostituzione**
> In questo studio controllato non randomizzato, subito dopo l’intervento furono osservati peggioramenti o assenza di benefici rispetto alle lezioni abituali. Al follow-up, dopo la correzione per confronti multipli, molte differenze non risultavano più significative; restavano differenze sfavorevoli nella qualità percepita dei rapporti con i genitori.

**Perché:** la versione attuale trasferisce al follow-up un quadro più netto di quello riportato nell’abstract.

La frase **“Uno studente su otto…”** va controllata nel testo completo: occorre chiarire momento, soglia sintomatologica e analisi. Una soglia di questionario non equivale automaticamente a diagnosi.

### Pressione alla felicità

**Riga 1126 — DOI Dejonckheere**

**Originale**
> Il paradosso scoperto è che l’incoraggiamento sociale a mantenere un atteggiamento positivo potrebbe intensificare le emozioni negative.

**Sostituzione**
> La pressione percepita a essere felici e a non essere tristi risultava associata a un benessere peggiore. Il disegno trasversale non permette di stabilire se questa pressione provochi il malessere o ne sia anche una conseguenza.

### MYRIAD non è una replica del danno

**Riga 1126 — DOI Kuyken**

**Originale**
> avevano ottenuto risultati simili

**Sostituzione**
> avevano prodotto risultati differenti: nel trial MYRIAD, il programma scolastico di mindfulness non risultò superiore all’insegnamento abituale sui principali esiti a un anno, senza dimostrare un peggioramento generalizzato

**Perché:** **assenza di beneficio aggiuntivo e danno non sono sinonimi**. MYRIAD studia mindfulness scolastica, non genericamente sensibilizzazione sulle malattie mentali.

---

## 2.21 Natura e cinema: non trasformare associazioni in assuefazione

**Riga 1259 — DOI Hunter**

**Originale**
> durante questo tempo, i livelli di cortisolo tendono a ridursi

**Sostituzione**
> in un piccolo studio su 36 persone, il tempo trascorso in ambienti percepiti come naturali era associato a una riduzione del cortisolo salivare, tenendo conto del suo andamento giornaliero

**Perché:** descrive l’osservazione senza farne una prescrizione clinica universale.

**Riga 1259 — DOI Zwiky**

**Originale**
> se solitamente guardi commedie sarai più coinvolto da situazioni tese rispetto a chi guarda thriller, perché meno abituato

**Sostituzione**
> le preferenze per alcuni generi cinematografici erano associate a differenze nella risposta cerebrale a volti che esprimevano emozioni negative. Lo studio non dimostra che guardare thriller produca assuefazione o che preferire commedie renda più coinvolti nelle situazioni tese.

**Perché:** erano misurate preferenze e risposte fMRI, non gli effetti causali delle abitudini di visione.

---

## 2.22 Memoria e percezione del tempo: separare fenomeni diversi

**Riga 1356 — DOI Meade**

**Originale**
> Durante un'esperienza piacevole, annota consapevolmente ciò per cui sei grato

**Sostituzione**
> In un piccolo studio durante il lockdown, 18 anziani registravano eventi con brevi contenuti audio-video: gli eventi insoliti venivano ricordati con più dettagli. Il lavoro non verifica specificamente l’efficacia di un diario della gratitudine.

**Perché:** la citazione è collocata a sostegno di una tecnica non studiata. La tecnica può restare come proposta personale, ma non attribuita a questo articolo.

**Riga 1357 — DOI Kosak**

**Originale**
> le persone a cui veniva chiesto di richiamare alla mente almeno quattro eventi distinti degli ultimi cinque anni riferivano che quel periodo era trascorso più lentamente, rispetto a chi non faceva lo stesso esercizio

**Sostituzione**
> richiamare eventi autobiografici prima di valutare gli ultimi cinque anni modificava il giudizio sul loro scorrere: chi ricordava almeno quattro eventi lo percepiva come più lento, mentre chi ne ricordava meno mostrava l’effetto opposto

**Perché:** “almeno quattro” era una distinzione emersa nei risultati, non semplicemente l’istruzione data a tutti.

**Riga 1358 — DOI Kim/Zauberman**

**Originale**
> Analogamente, collegare un singolo ricordo ad altri eventi correlati, come, per esempio, riflettere su un colloquio di lavoro avvenuto due anni fa e poi ripercorrere tutti i cambiamenti lavorativi seguiti, rafforza la struttura temporale e rende l’esperienza più ricca e stratificata

**Sostituzione**
> Collegare ricordi diversi può essere un esercizio personale di ricostruzione autobiografica, ma la fonte qui citata riguarda la percezione del tempo futuro nelle scelte intertemporali e non dimostra questo effetto.

**Perché:** probabile associazione bibliografica errata.

**Riga 1358 — DOI Kyung**

**Originale**
> Quindi è preferibile ricordare i dettagli concreti invece di elementi astratti come i significati.

**Sostituzione**
> Dettagli concreti e significati astratti possono modificare diversamente la distanza temporale percepita: i primi tendevano a far sentire l’evento più vicino, i secondi più lontano. Lo studio non stabilisce quale modalità sia preferibile in assoluto.

**Perché:** il testo prima suggerisce un vantaggio dell’astrazione, poi conclude il contrario senza definire l’obiettivo.

---

## 2.23 Invecchiamento e Harvard: evitare promesse e graduatorie

**Riga 1411 — DOI Levy**

**Originale**
> anche fino a 7 anni

**Sostituzione**
> con una differenza osservata di circa 7,5 anni fra gruppi nello specifico campione studiato

**Perché:** non è un beneficio individuale ottenibile adottando un atteggiamento positivo. Conservare la cautela sulla non causalità.

**Riga 1521 — DOI Hart; Wang**

**Originale**
> ha osservato che le relazioni profonde e significative risultano tra i fattori con la più forte correlazione con longevità e felicità

**Sostituzione**
> ha contribuito a documentare l’importanza delle relazioni per salute e benessere. Separatamente, una meta-analisi di 90 studi prospettici ha rilevato associazioni fra isolamento sociale, solitudine e maggiore mortalità. Questi risultati non dimostrano una graduatoria universale dei fattori della felicità.

**Perché:** distingue fonte secondaria Harvard, esiti di mortalità della meta-analisi e affermazione comparativa non dimostrata.

---

# 3. Altre criticità importanti senza DOI

Questi problemi ricadono nelle righe richieste e incidono sulla credibilità dell’argomentazione.

### A. Bias: non tutti sono adattamenti dimostrati

**Originale**
> I bias cognitivi, o errori di giudizio, sono invece adattamenti evolutivi che hanno aiutato i nostri antenati a sopravvivere in un ambiente incerto.

**Sostituzione**
> Alcuni bias sono stati interpretati come possibili conseguenze di meccanismi adattativi; altri possono derivare da limiti cognitivi, apprendimento o caratteristiche del compito. Le spiegazioni evolutive richiedono verifiche specifiche.

**Perché:** gli esempi successivi sono ipotesi plausibili, non ricostruzioni storiche accertate. Inoltre **euristica e bias non sono sinonimi**.

### B. Ostracismo: significato invertito

**Originale**
> diminuiva drasticamente il rischio per la sopravvivenza dell'individuo.

**Sostituzione**
> poteva ridurre le possibilità di sopravvivenza dell’individuo.

**Perché:** nella versione attuale l’allontanamento dal gruppo diminuisce il rischio, anziché aumentarlo.

### C. Ricordi prima dei tre anni

**Originale**
> Sembra infatti impossibile avere ricordi avvenuti prima dei nostri 3 anni di età

**Sostituzione**
> I ricordi autobiografici dei primissimi anni sono generalmente scarsi e difficili da verificare, ma non è corretto considerarli tutti impossibili o necessariamente indotti.

**Perché:** l’amnesia infantile non è una soglia individuale assoluta.

### D. Citazioni e prestigio non certificano attendibilità

**Originale**
> rendendolo statisticamente più attendibile di uno studio ignorato o pubblicato su testate minori.

**Sostituzione**
> indicano che il lavoro ha ricevuto attenzione, non necessariamente conferme: un articolo può essere citato anche per criticarlo. L’attendibilità dipende soprattutto da metodi, dati, incertezza e convergenza con altre ricerche.

**Perché:** non esiste qui una base per “statisticamente più attendibile”. Anche l’Impact Factor è un indicatore della rivista, non della correttezza del singolo articolo.

### E. Grafici: sovrapposizione non equivale a non significatività

**Originale**
> non mostrando significative differenze tra uomini e donne

**Sostituzione**
> mostrando un’ampia sovrapposizione fra le distribuzioni. Dal solo grafico non possiamo stabilire la significatività statistica o la rilevanza pratica della differenza media.

**Perché:** distribuzioni molto sovrapposte possono avere medie statisticamente differenti.

### F. Femminicidi: confusione fra variazione percentuale e punti percentuali

**Originale**
> l'aumento del fenomeno nella sua totalità è del 0,00012\%.

**Sostituzione**
> usando questi conteggi e lo stesso denominatore, la quota passerebbe dallo 0,00031\% allo 0,00043\%: un aumento di circa 0,00012 punti percentuali, equivalente a circa il 38\% in termini relativi. Prima del confronto occorre però verificare che i conteggi adottino la stessa definizione.

**Perché:** entrambe le misure sono informative; una non annulla l’altra. I conteggi riportati non sono stati verificati e potrebbero mescolare omicidi di donne e femminicidi.

### G. Anna Lembke: nota bibliografica sbagliata

**Originale**
> Nel libro Nell'era della dopamina

La nota associata cita invece **Ben Goldacre, *Bad Pharma***.

**Raccomandazione:** sostituire la nota con l’edizione effettivamente consultata del libro di Anna Lembke. Non è una correzione stilistica: è una fonte attribuita all’autrice sbagliata.

### H. Stress contagioso: percentuali di persone, non aumento dell’ormone

**Originale**
> osservando un aumentodel 26\% fino ad arrivare addirittura al 40\%

**Sostituzione**
> verificando in quale percentuale degli osservatori comparisse una risposta del cortisolo allo stress altrui; occorre controllare nella fonte se i valori riportati descrivano partecipanti responsivi e non aumenti percentuali dell’ormone.

**Perché:** probabile confusione fra proporzione dei soggetti e intensità dell’aumento. **Fonte originale non verificata in questa analisi.**

### I. Indicazioni cliniche troppo assolute

**Originale**
> Se il problema è (troppo spesso) qualcos'altro, allora il problema potremmo essere noi.

**Sostituzione**
> Possiamo esaminare il nostro modo di reagire senza presumere che la responsabilità del disagio sia nostra: talvolta il problema riguarda davvero condizioni esterne o comportamenti altrui.

**Perché:** evita di trasformare un esercizio riflessivo in colpevolizzazione, soprattutto per chi subisce violenza.

---

# Priorità editoriali

**Prima della pubblicazione:**

1. **Correggere il DOI Yoo** e rimuovere i due riferimenti estranei sui musicisti.
2. Eliminare la deduzione del veto cosciente e correggere WISE Teens/MYRIAD.
3. Correggere denominatori della violenza, confronto dell’esercizio e soglia di “uno o due amici”.
4. Separare esplicitamente **risultati scientifici, ipotesi esplicative e suggerimenti personali**.
5. Controllare nei testi completi i dati numerici rimasti: mortalità lavorativa, Bellizzi, Ferrara, Terrier, salari, grafici, Rest Test, blue space e percentuali WISE Teens.

**Giudizio complessivo:** molte fonti sono pertinenti, ma il testo tende a ricavarne una spiegazione più generale, causale o prescrittiva di quella effettivamente dimostrata. La revisione più utile non consiste nell’aggiungere DOI: consiste nel **restringere ogni affermazione all’esito, al campione e al disegno dello studio che la sostiene**.