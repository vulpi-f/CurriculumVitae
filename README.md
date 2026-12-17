# Fabio Vulpi — One-page LaTeX CV

Questa repository contiene il CV professionale di Fabio Vulpi e il relativo
sistema di layout in LaTeX. Non è una riproduzione statica: è un documento vivo,
progettato per essere aggiornato nel tempo con nuove esperienze, competenze,
pubblicazioni e risultati.

L'obiettivo è mantenere una sola pagina moderna, leggibile e visivamente
equilibrata, massimizzando la densità di informazioni rilevanti. Gli
aggiornamenti possono essere eseguiti manualmente oppure con l'assistenza di un
agente AI, che deve sintetizzare i contenuti e rispettare i vincoli geometrici
del template.

## Principi editoriali

- Il CV deve restare su una sola pagina.
- Ogni frase deve aggiungere informazione professionale utile.
- Le esperienze più recenti e rilevanti ricevono più spazio.
- Le descrizioni privilegiano responsabilità, ambito, tecnologie e impatto.
- Ripetizioni, formule generiche e dettagli a basso valore vengono rimossi.
- La densità non deve compromettere leggibilità, gerarchia visiva o allineamenti.
- Il testo si adatta al layout prima di modificare la geometria strutturale.
- I contenuti visibili del CV sono scritti in inglese, con terminologia e tempi
  verbali coerenti tra voci equivalenti.
- Le date seguono il formato `MM/YYYY`; usare `current` per il ruolo in corso.
- Link, date, nomi, tecnologie e risultati devono essere verificabili e
  fattualmente corretti.

Il numero di caratteri è un utile indicatore preliminare dello spazio occupato,
ma l'autorità finale è sempre il rendering LaTeX: parole, punteggiatura,
maiuscole e link hanno larghezze differenti.

Budget orientativi, non rigidi:

- ruolo corrente o altamente rilevante: circa 280–420 caratteri;
- esperienza secondaria: circa 180–320 caratteri;
- esperienza breve o transitoria: circa 80–180 caratteri;
- premio o progetto sintetico: circa 220–380 caratteri.

Quando lo spazio non basta, ridurre prima ridondanze e contenuto meno rilevante.
La riduzione dei font o l'alterazione delle dimensioni della pagina sono misure
di ultima istanza.

## Build e validazione

```sh
latexmk -pdf -interaction=nonstopmode cv_eng.tex
python3 scripts/check_visual_metrics.py cv_eng.log
```

Il file generato è `cv_eng.pdf`. Dopo ogni modifica:

1. verificare che la compilazione termini senza errori;
2. verificare che il PDF contenga una sola pagina;
3. eseguire lo script delle metriche e richiedere esito positivo;
4. controllare `cv_eng.log` per nuovi `Overfull` o `Underfull`;
5. ispezionare il PDF a pagina intera e con zoom sui due margini inferiori,
   sulle intestazioni, sui link, sulle tabelle e sulle barre delle lingue.

Controllo rapido del numero di pagine nel log:

```sh
rg "Output written on cv_eng.pdf \\(1 page" cv_eng.log
```

### Versione italiana

`cv_it.tex` è la versione italiana del CV. Usa lo stesso layout di `cv_eng.tex`
(preambolo e componenti copiati) e si compila allo stesso modo, senza toccare
la build inglese:

```sh
latexmk -pdf -interaction=nonstopmode cv_it.tex
python3 scripts/check_visual_metrics.py cv_it.log
```

Quando si modifica il layout o un componente in `cv_eng.tex`, riportare la stessa
modifica in `cv_it.tex`. I contenuti italiani sono più lunghi: sintetizzarli
fino a tenere la stessa densità e lo stesso ritmo verticale della versione
inglese.

## Struttura della repository

- `cv_eng.tex`: contenuti, componenti e parametri del layout.
- `cv_eng.pdf`: output principale generato.
- `cv_it.tex` / `cv_it.pdf`: versione italiana e relativo output.
- `PDFs/`: copie archiviate dei PDF, nominate `CV_Vulpi_MMYY_eng.pdf` e
  `CV_Vulpi_MMYY_ita.pdf`.
- `scripts/check_visual_metrics.py`: validazione automatica degli invarianti
  geometrici.
- `FIGURES/CV_picture_canva.png`: immagine usata nell'header.
- `FIGURES/CV_side_arrow.png`: freccia delle intestazioni della sidebar.
- `FIGURES/CV_link_icon.png`: icona cliccabile delle pubblicazioni.
- `FIGURES/CV_orcid_icon.png`: icona ORCID cliccabile.

I PDF generati non devono essere modificati manualmente: ogni cambiamento deve
essere riproducibile a partire da `cv_eng.tex`.

## Organizzazione dei contenuti

La sidebar è definita in `\cvsidecontent` e contiene:

- profilo sintetico;
- competenze tecniche;
- lingue;
- pubblicazioni.

Il corpo principale è definito in `\cvmaincontent` e contiene:

- esperienze lavorative;
- formazione;
- attestati e premi nella sezione finale **CERTIFICATES**, con l'attestato
  MicroPilot sopra il premio RobotCraft.

Componenti semantici principali:

```tex
\jobentry{Ruolo}{Periodo}{Azienda con eventuale \cvlink}{Luogo}{\item ... \item ...}
\entry{Titolo di studio}{Periodo}{Ateneo}{Luogo}{Descrizione}
\certificateentry{Ente e luogo se disponibile}{Attestato o premio e data}{Descrizione}
\publication{URL}{\pubicon}{Titolo}
\skillgroup{Titolo}{Contenuto}
\languagelevel{Lingua}{Livello QCER}
```

Usare questi componenti invece di inserire spazi o coordinate locali. Le
pubblicazioni usano `\pubbreak` per suggerire interruzioni controllate senza
introdurre ritorni a capo rigidi nel testo ricercabile.

## Linee guida grafiche

### Gerarchia e disposizione

Mantenere una pagina A4 con intestazione orizzontale, foto a sinistra e due
colonne su fondo bianco. Allineare il lato destro della foto all'asse della
cornice. Il nome e il ruolo professionale restano centrati rispetto alla
colonna principale. Conservare il margine esterno di 3 mm e la stessa distanza
fra la cornice e il testo delle due colonne.

I titoli delle esperienze sono il primo elemento da leggere dopo l'intestazione.
Usare Montserrat in grassetto a 13,1 pt per i ruoli e 11,6 pt per le intestazioni
laterali. Mantenere le date allineate a destra e i punti elenco rientrati in
modo uniforme. La colonna sinistra raccoglie informazioni di supporto.

### Colori e linee

| Elemento | Colore | Spessore o dimensione |
|---|---|---|
| Fascia superiore | `cvteal` · `#028194` | 36,1 mm di altezza |
| Cornice laterale e linee dei titoli principali | `cvteal` | `\mainsectionrulethickness` · 1,30 pt |
| Divisori tra esperienze e tra colonne delle competenze | `cvteal` | 0,42 pt |
| Titoli dei ruoli e sottogruppi | `cvink` · `#1C323B` | Grassetto |
| Testo descrittivo | `cvtext` · `#3C454A` | Corpo di circa 10 pt |
| Barre delle lingue | `cvteal` su `cvtrack` · `#DDE3E5` | 1 mm di altezza |

Lasciare visibile il bianco della pagina dentro e fuori dalla cornice.
La parte superiore della cornice e i due angoli arrotondati devono rimanere
liberi da testo. Modificare lo spessore delle linee principali in un solo
punto, tramite `\mainsectionrulethickness`.

### Tabelle delle competenze

Ogni gruppo in **SKILLS** usa una tabella larga quanto il testo della colonna.
La prima colonna è allineata a sinistra, l'ultima a destra e l'eventuale colonna
centrale è centrata. Il comando `\skillsep` inserisce una linea verticale sottile.
Lo spazio elastico si distribuisce ai due lati di ogni linea.

```tex
\skillgroup{Avionics \& robotics}{%
  \skilltable{ArduPilot \skillsep QGroundControl\\
              ROS       \skillsep Sensor fusion}}

\skillgroup{Programming \& tools}{%
  \skilltable[lcccr]{Python  \skillsep C/C++ \skillsep scikit-learn\\
                     Arduino \skillsep C\#   \skillsep Linux (Debian)}}
```

Usare due colonne per i nomi lunghi e tre per i termini brevi. Nella specifica
`lcr` o `lcccr` anche ogni separatore occupa una colonna. Raggruppare i nomi
più lunghi nella stessa colonna e tenere interi i nomi dei prodotti. In caso
di affollamento, ridistribuire le voci o aggiungere una riga. Verificare che
le linee restino continue e che ci sia aria tra ciascuna linea e il testo.

### Lingue e livelli QCER

Ogni riga presenta il nome della lingua, la barra e il livello in grassetto.
Usare ad esempio `\languagelevel{English}{C1}`. Il livello determina il
riempimento sulla scala ordinata dei sei livelli QCER.

| Livello | A1 | A2 | B1 | B2 | C1 | C2 |
|---|---|---|---|---|---|---|
| Frazione della barra | 1/6 | 2/6 | 3/6 | 4/6 | 5/6 | 6/6 |

La frazione indica la posizione nella scala. Il livello scritto resta il
riferimento anche nella stampa in bianco e nero. Riservare 15 mm al nome
e 6,5 mm al livello. La barra occupa la larghezza residua, circa 28,2 mm,
ed è centrata sull'altezza delle maiuscole. Se cambia la lingua più lunga,
regolare `\cvlangnamewidth` per tutte le righe insieme. Mantenere identici
gli estremi delle tracce e l'allineamento dei livelli.

## Vincoli verificati automaticamente

Durante la compilazione, `cv_eng.tex` emette righe `CVVISUAL|...` nel log.
`scripts/check_visual_metrics.py` applica le tolleranze correnti e fallisce
quando un invariante viene violato.

Le verifiche coprono:

- simmetria dei margini esterni;
- distanza coerente tra la cornice della sidebar e le due colonne;
- uguale spessore della cornice e delle linee dei titoli principali;
- larghezza delle tabelle delle competenze pari alla larghezza utile;
- larghezza uniforme delle barre e riempimento proporzionale al livello QCER;
- corrispondenza tra top, bottom e altezze utili;
- riempimento verticale esatto della sidebar;
- riempimento verticale esatto della colonna principale;
- spazi verticali calcolati non negativi;
- bilanciamento dei gap ordinari, dei divisori e dei titoli principali;
- allineamento delle frecce con i titoli della sidebar;
- centratura delle righe orizzontali sui titoli principali;
- simmetria degli spazi sopra e sotto i divisori;
- altezza e allineamento dei badge delle pubblicazioni;
- centratura e dimensione dell'icona interna ai badge.

Metriche principali:

- `page_margin_*`, `column_gutter_*`: margini e gutter orizzontali;
- `sidebar_rule_delta_pt` misura lo scarto fra gli spessori della cornice e dei titoli.
- `skill_table_width_delta_pt` confronta ciascuna tabella con la larghezza disponibile.
- `language_track_width_pt`, `language_fill_width_pt` e `language_level_pt` riportano
  larghezza totale, larghezza colorata e indice del livello da 1 a 6.
- `main_auto_gap_*`: distribuzione verticale del corpo principale;
- `sidebar_auto_gap_*`: distribuzione verticale della sidebar;
- `sidebar_auto_publication_gap_*`: spaziatura specifica delle pubblicazioni;
- `mainsection_rule_center_delta_pt`: centratura delle righe dei titoli;
- `divider_gap_delta_pt`: simmetria dei divisori;
- `sideheading_arrow_height_delta_pt`: altezza visiva delle frecce;
- `publication_*`: geometria dei badge e delle icone.

Un esito positivo dello script è necessario ma non sufficiente: il controllo
visivo resta obbligatorio per intercettare sillabazioni sgradevoli, righe troppo
dense, collisioni e gerarchie poco equilibrate.

## Parametri utili per modifiche manuali

Modificare prima i parametri nominati nella parte iniziale di `cv_eng.tex`. Evitare
coordinate assolute locali finché esiste un controllo dedicato.

### Geometria generale

- `\cvphotomarginvalue`: margine esterno condiviso.
- `\cvsidecolumnbasewidthvalue`, `\cvmaincolumnbasewidthvalue`: larghezze base
  delle colonne.
- `\cvsidebarframerulewidthvalue` converte automaticamente in millimetri lo
  spessore di `\mainsectionrulethickness`. Le colonne compensano la variazione
  in parti uguali.
- `\cvsidebarframetopvalue`, `\cvsideframetopinsetvalue`,
  `\cvcontentbottom`: limiti verticali utili.

### Ritmo verticale

- `\cvmainbodygapshare`, `\cvmaindividergapshare`,
  `\cvmainsectiongapshare`: pesi dei gap della colonna principale; la loro
  somma deve restare pari a `1`.
- `\cvsidepublicationgapfactor`: rapporto tra gap delle pubblicazioni e gap
  ordinari della sidebar.
- `\cvaboutheadingcontenttrim`,
  `\cvpublicationheadingtoptrim`, `\cvpublicationheadingcontenttrim`:
  micro-correzioni visive locali.

### Tipografia e intestazioni

- `\cvsidebodyfontsize`, `\cvsidebodybaselineskip`,
  `\cvskillbodybaselineskip`: testo della sidebar.
- `\sideheadingfontsize`, `\sideheadingbaselineskip`: titoli della sidebar.
- `\sidearrowheight`, `\sidearrowxshift`, `\sideheadingtextoffset`: freccia e
  distanza dal titolo.
- `\sectiontitlegap`, `\mainsectionrulethickness`: titoli del corpo principale.
- parametri `\cvheader...`: tipografia e coordinate dell'header.

### Elementi speciali

- `\cvjobtitle` e `\cveducationtitle` regolano separatamente i caratteri dei
  ruoli e dei titoli di studio.
- `\cvskillgroupvspace` regola lo spazio sotto le intestazioni dei gruppi di
  competenze.
- `\cvthinrulewidth` regola lo spessore dei divisori fra le voci e nelle tabelle.
- `\cvlangnamewidth`, `\cvlanggradewidth` e `\cvlangbarheight` regolano le
  due colonne di testo e l'altezza della barra delle lingue.
- `\pubiconwidth`, `\pubiconboxwidth`, `\pubicongap`,
  `\publinkiconsize`, `\publineheight`: pubblicazioni.
- `\orcidboxwidth`, `\orcidartsize`, `\orcidurl`: icona e link ORCID.
- parametri `trim`: ritaglio della tela trasparente delle immagini; non
  modificarli per compensare problemi di testo.

## Strategia per aggiungere nuove esperienze

1. Raccogliere soltanto informazioni confermate: ruolo, azienda, luogo, date,
   responsabilità, tecnologie, standard, dominio e risultati.
2. Collocare la nuova esperienza in ordine cronologico inverso.
3. Scrivere una prima versione ad alta densità informativa.
4. Eliminare contenuti già impliciti nel titolo del ruolo o ripetuti altrove.
5. Preferire verbi specifici: `designed`, `integrated`, `validated`,
   `configured`, `developed`, `led`, `optimized`.
6. Conservare sigle e tecnologie utili ai sistemi ATS, accompagnandole con
   contesto sufficiente.
7. Compilare e leggere i gap calcolati.
8. Se i gap diventano negativi o il layout è troppo affollato, abbreviare in
   questo ordine:
   - nuova descrizione;
   - descrizioni meno recenti;
   - dettagli ridondanti di formazione e premi;
   - contenuti della sidebar a minore priorità.
9. Ritoccare il layout solo dopo aver esaurito una ragionevole sintesi
   editoriale.

Una buona descrizione segue, quando possibile, questa sequenza:

```text
Azione e responsabilità → sistema o dominio → tecnologie/metodi → risultato o impatto
```

Non inventare metriche quantitative. Se l'impatto non è numericamente
documentato, descriverlo in termini di scopo, responsabilità o risultato
tecnico.

## Istruzioni operative per agenti AI e LLM

Questa sezione è normativa per gli agenti che modificano il CV.

### Priorità

1. Accuratezza fattuale.
2. Rilevanza professionale.
3. Vincolo di una pagina.
4. Densità informativa.
5. Leggibilità e qualità visiva.
6. Conservazione dello stile esistente.

### Procedura obbligatoria

1. Leggere `cv_eng.tex`, `README.md` e lo stato Git prima di intervenire.
2. Preservare modifiche esistenti non correlate.
3. Distinguere tra modifica dei contenuti e modifica del layout.
4. Per nuovi contenuti, modificare prima `\cvmaincontent` o `\cvsidecontent`.
5. Usare i componenti semantici esistenti; non duplicarne il markup.
6. Stimare il budget di caratteri confrontando la nuova voce con voci di pari
   importanza già presenti.
7. Compilare dopo ogni variazione sostanziale.
8. Eseguire `scripts/check_visual_metrics.py`.
9. Controllare il log per overflow e confermare una sola pagina.
10. Renderizzare e ispezionare visivamente il PDF completo e le aree modificate.
11. Verificare che URL e annotazioni cliccabili siano ancora presenti.
12. Riportare sinteticamente contenuti modificati, compromessi editoriali e
    verifiche eseguite.

### Regole di sintesi

- Non aggiungere aggettivi promozionali privi di evidenza.
- Non trasformare un elenco di attività in prosa diluita.
- Accorpare attività correlate in una sola frase quando migliora la densità.
- Mantenere parole chiave tecniche importanti per ATS e selezionatori.
- Espandere un acronimo solo se non è comunemente riconoscibile o se il contesto
  lo richiede.
- Evitare ripetizioni dello stesso dominio, standard o tecnologia nella stessa
  voce.
- Dare più caratteri alle esperienze recenti, distintive e coerenti con il
  profilo target.
- Non alterare date, titoli, aziende, luoghi o link senza una fonte fornita o
  una verifica esplicita.
- Proteggere i caratteri speciali LaTeX (`&`, `%`, `#`, `_`) quando compaiono
  nei contenuti o negli URL.

### Regole di layout

- Non aumentare la pagina oltre una pagina.
- Non accettare gap automatici negativi.
- Non coprire un overflow con spazi negativi arbitrari.
- Non ridurre globalmente i font per inserire una singola nuova frase.
- Non modificare contemporaneamente molti parametri geometrici senza una
  motivazione verificabile.
- Preferire parametri nominati e modifiche reversibili.
- Conservare simmetria dei margini, gutter, allineamento dei titoli e
  riempimento fino al fondo.
- Dopo una modifica alle colonne o alla cornice, verificare entrambe le colonne,
  non soltanto quella interessata.
- Dopo una modifica alle pubblicazioni, verificare altezza dei badge, line
  break, link di tutte le icone e link ORCID.

### Condizioni di completamento

Un aggiornamento è completo soltanto quando:

- il contenuto richiesto è presente e accurato;
- `cv_eng.pdf` è stato rigenerato;
- il PDF è di una pagina;
- lo script delle metriche termina con successo;
- non sono stati introdotti overflow;
- il controllo visivo non mostra collisioni o tagli;
- i link interessati risultano cliccabili;
- il diff non contiene modifiche estranee.
