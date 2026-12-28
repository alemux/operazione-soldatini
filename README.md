# 🪖 Operazione Soldatini

> **Il pavimento è il campo di battaglia. I soldatini sono l'esercito. Il telefono è l'arbitro.**

Operazione Soldatini trasforma una scatola di soldatini di plastica in un vero gioco di guerra da tavolo (o da tappeto) per **2 o 3 giocatori**, pensato per giocare insieme **bambini dagli 8 anni e adulti**.

Non è un videogioco: i soldatini si muovono con le mani, sul pavimento, tra cuscini e libri. L'app fa tutto il resto: lancia i dadi in 3D, detta i turni, risolve le battaglie con un duello a fumetti, fa arrivare a sorpresa carri armati, elicotteri e paracadutisti, tiene i conti e ci mette sopra spari, esplosioni e colonna sonora.

Nessuna installazione, nessun account, nessun server: è una pagina web statica.

---

## Indice

- [Cosa serve](#cosa-serve)
- [Come si avvia](#come-si-avvia)
- [Preparare la partita](#preparare-la-partita)
- [Preparare il campo](#preparare-il-campo)
- [Il turno](#il-turno)
- [Battaglia](#battaglia)
- [Tiratori scelti](#tiratori-scelti)
- [Assalto alla base](#assalto-alla-base)
- [Eventi a sorpresa](#eventi-a-sorpresa)
- [Mezzi speciali](#mezzi-speciali)
- [Chi vince](#chi-vince)
- [Scenari e colonna sonora](#scenari-e-colonna-sonora)
- [Suoni](#suoni)
- [Tabella delle probabilità](#tabella-delle-probabilità)
- [Com'è fatto](#comè-fatto)
- [Personalizzare](#personalizzare)
- [Sviluppi futuri](#sviluppi-futuri)
- [Crediti e licenze](#crediti-e-licenze)

---

## Cosa serve

| Cosa | Note |
|---|---|
| Soldatini di plastica in 2 o 3 colori | Il gioco è pensato per il classico kit **beige, rossi e verdi**. Stesso numero per ogni esercito (di base 12, regolabile da 4 a 40). |
| Una matita o una penna | È il **metro del gioco**, uguale per tutti: le distanze si misurano in "matite". |
| Una base per ogni giocatore | Un bicchiere, un tappo, una scatolina. |
| Ostacoli | Libri, cuscini, scatole: sono colline e ripari. |
| Una scatola | È la **prigione** dei soldati catturati. |
| Un telefono o un tablet | Fa da arbitro e passa di mano in mano. |
| *Facoltativo:* tiratori scelti | I soldatini **sdraiati** del kit: sparano da lontano. |
| *Facoltativo:* 1 carro armato, 1 robot, 1 elicottero, 1 jet | Sono i **mezzi speciali**: aspettano nell'hangar e arrivano a sorpresa. |

Non servono dadi veri: li lancia l'app.

## Come si avvia

**Online.** Se la repo ha GitHub Pages attivo (Settings → Pages → branch `main`, cartella `/`), il gioco è su:

```
https://alemux.github.io/operazione-soldatini/
```

**In locale.** Serve un piccolo server web, perché i browser non caricano i file audio da `file://`:

```bash
git clone https://github.com/alemux/operazione-soldatini.git
cd operazione-soldatini
python3 -m http.server 8000
# poi apri http://localhost:8000
```

Aprendo `index.html` con un doppio clic il gioco funziona lo stesso, ma con i suoni sintetici di riserva al posto di quelli registrati.

**Sul telefono.** L'audio parte al primo tocco sullo schermo. Su iPhone conviene comunque togliere il silenzioso e alzare il volume. La partita in corso resta salvata nel browser: se chiudi la pagina, la ritrovi.

## Preparare la partita

Nella schermata **Nuova partita** si sceglie:

- **Quanti giocatori:** 2 o 3.
- **Scenario:** decide colonna sonora e colore del campo (vedi [Scenari](#scenari-e-colonna-sonora)).
- **Generali:** nome e colore dell'esercito (verdi, rossi, beige).
- **Giovane generale:** spuntalo per i bambini. Chi ce l'ha **vince i pareggi** in battaglia: serve a bilanciare la sfida con un adulto.
- **Soldati per esercito:** contateli, devono essere uguali per tutti.
- **Armi speciali:** tiratori scelti e mezzi a sorpresa, attivabili separatamente.
- **Durata:** *Breve* (6 giri), *Media* (10 giri) o *Fino alla fine* (si gioca finché resta un solo esercito).

## Preparare il campo

1. **Il campo:** un tappeto, un tavolo o il pavimento. Disponete libri, cuscini e scatole come colline e ripari.
2. **La base:** ogni generale sceglie un angolo e ci mette la sua base. Ogni base ha **3 cuori**.
3. **I soldati:** si schierano vicino alla propria base, a non più di una matita di distanza.
4. **La matita:** è il metro del gioco, uguale per tutti.
5. **La prigione:** la scatola dove finiscono i soldati catturati.
6. **L'hangar:** carro armato, robot, elicottero e jet stanno fuori dal campo finché non vengono chiamati.
7. **I tiratori scelti:** piazzateli bene, sparano fino a 4 matite.

L'app sorteggia chi comincia.

## Il turno

1. **Evento a sorpresa** (forse). Dal secondo giro, circa un turno su due si apre con un evento.
2. **Ordini di marcia.** L'app lancia due dadi:
   - il primo dice **quanti soldati** puoi muovere (da 1 a 6);
   - il secondo dice **di quanto**: 1-2 → 1 matita, 3-4 → 2 matite, 5-6 → 3 matite.
3. **Movimento.** Muovi i soldati con le mani. Non si passa attraverso gli ostacoli: bisogna girarci intorno.
4. **Azioni.** Nell'ordine che preferisci, puoi fare fino a:
   - **2 battaglie**
   - **1 tiro scelto**
   - **1 assalto alla base**
5. **Fine turno.** Passa il telefono al prossimo generale.

## Battaglia

Puoi dichiarare battaglia se un tuo soldato è **a meno di 1 matita** da un nemico e **riesce a vederlo**.

1. Si sceglie chi viene attaccato (se i nemici sono due).
2. Si dichiara **quanti soldati partecipano** per parte, da 1 a 3: contano quelli a meno di 1 matita dalla mischia.
3. L'attaccante tocca i suoi due dadi. Poi tocca al difensore, e lì parte il **duello a fumetti**.
4. Vince il **totale più alto**: somma dei due dadi più i bonus.

| Bonus | Quanto |
|---|---|
| Ogni soldato in più nella mischia (fino a 3) | +1 |
| Difensori al riparo dietro un ostacolo | +1 alla difesa |
| Robot di guardia | +2 alla difesa |
| Evento "Carica!" | +1 all'attacco |

**Esito**

- Chi perde manda **un soldato in prigione**.
- **Vittoria schiacciante:** chi perde di 4 punti o più, e aveva almeno 2 soldati nella mischia, ne perde **due**.
- **Pareggio:** nessuno cade, tutti i soldati della mischia arretrano di 1 matita. Se uno solo dei due è *giovane generale*, vince lui.
- **Medaglia:** chi vince tirando una **coppia** (due dadi uguali) guadagna una medaglia.

## Tiratori scelti

I soldatini sdraiati sono tiratori scelti. Una volta per turno, uno di loro può sparare a un nemico che **vede entro 4 matite**.

- Due dadi: colpisce con **8 o più**.
- Se il bersaglio è al riparo serve **10 o più**.
- Se sbaglia non succede niente: il tiratore resta nascosto.
- Colpo a segno con una coppia: medaglia.

## Assalto alla base

Serve un tuo soldato che **tocca la base nemica**.

- Due dadi: con **7 o più** la base perde un cuore, tu guadagni una medaglia e il tuo eroe torna alla tua base.
- Con **6 o meno** le guardie catturano il tuo soldato.
- Una base protetta dal robot non si può assaltare.

## Eventi a sorpresa

Dal secondo giro, circa un turno su due inizia con un evento pescato a caso.

| Evento | Effetto |
|---|---|
| **Arrivano i rinforzi!** | Riprendi un tuo soldato dalla prigione e mettilo accanto alla base. |
| **Lancio di paracadutisti** | Un aereo decolla dalla tua base. Il primo dado dice quanti si lanciano (da 1 a 3), il secondo come atterrano: con 3 o più atterraggio perfetto dove vuoi, con 1 o 2 c'è vento forte e un avversario sposta ogni paracadutista di 1 matita. |
| **Artiglieria a lunga gittata** | I cannoni della tua base sparano ovunque sul campo: con 8 o più catturi un soldato, con 11 o 12 due. |
| **Tempesta di sabbia** | In questo turno ti muovi al massimo di 1 matita. |
| **Marcia forzata** | In questo turno ogni soldato fa 1 matita in più. |
| **Bandiera bianca** | Tregua: puoi muovere, ma niente battaglie e niente assalti. |
| **Carica!** | +1 a tutti i tuoi attacchi di questo turno. |
| **Arriva il medico** | La tua base recupera un cuore. |
| **Furia in battaglia** | In questo turno puoi fare 3 battaglie invece di 2. |
| **Sfida del Generale** | Una prova vera, da fare in piedi: saluto militare, saltelli da paracadutista, verso dell'elicottero… Se ci riesci muovi 2 soldati in più. |

## Mezzi speciali

Carro armato, robot, elicottero e jet arrivano come evento a chi è di turno, fanno il loro dovere e tornano all'hangar. Non appartengono a nessun esercito: oggi a me, domani a te.

| Mezzo | Cosa fa |
|---|---|
| **Carro armato** | Parte dalla tua base, avanza fino a 3 matite e spara a un nemico che vede. Con 6 o più lo cattura; se i due dadi sono uguali ne cattura due. |
| **Jet** | Sorvola il campo e bombarda un punto a tua scelta. Con 7 o più cattura un soldato lì vicino, con 10 o più due. |
| **Elicottero** | Carica fino a 3 tuoi soldati e li porta in volo dove vuoi, ma non attaccati a una base nemica. |
| **Robot** | Si piazza davanti alla tua base e fa la guardia fino al tuo prossimo turno: la base non può essere assaltata e i tuoi soldati hanno +2 in difesa. |

## Chi vince

Un esercito è **sconfitto** se resta senza soldati o se la sua base perde tutti i cuori.

- Vince **l'ultimo esercito rimasto**.
- Se i giri finiscono prima, vince chi ha **più punti**:

| | Punti |
|---|---|
| Ogni soldato rimasto | 1 |
| Ogni cuore della base | 2 |
| Ogni medaglia | 1 |

Se i conti dell'app non coincidono con i soldatini sul campo, c'è il tasto **Correggi i conti**.

## Scenari e colonna sonora

| Scenario | Musica |
|---|---|
| **Giungla '68** | Rock anni '60 e '70 |
| **Sbarco '44** | Marcia da film di guerra |
| **Deserto '85** | Synth d'azione anni '80 |

Ogni scenario ha due brani originali che si alternano e diventano più incalzanti durante battaglie, tiri scelti e assalti. La musica è **generata in tempo reale dal browser** (Web Audio API): nessun file, nessun brano protetto.

**Vuoi musica vera?** In *Nuova partita* c'è "Oppure usa i tuoi brani dal telefono": scegli i tuoi file audio e l'app li suona in ordine casuale al posto della musica dello scenario. I file restano sul tuo dispositivo e vanno riscelti a ogni apertura.

In alto ci sono due tasti separati, **Musica** ed **Effetti**, per spegnerli singolarmente.

## Suoni

Nella cartella `sfx/` ci sono gli effetti registrati. Ogni file sostituisce il suono sintetico corrispondente; se un file manca, il gioco usa il suono sintetico di riserva.

| File | Quando si sente |
|---|---|
| `carica.mp3` | Si dichiara una battaglia o un assalto |
| `spari1.mp3`, `spari2.mp3` | Lancio dei dadi in battaglia (uno dei due, a caso) |
| `esplosione.mp3` | Vince l'attaccante |
| `esplosione-grande.mp3` | Vittoria schiacciante, doppio centro |
| `respinto.mp3` | Vince il difensore |
| `pareggio.mp3` | Pareggio |
| `cecchino.mp3` | Tiro scelto |
| `mortaio.mp3` | Artiglieria, assalto alla base |
| `base-colpita.mp3` | Una base perde un cuore |
| `carro.mp3`, `jet.mp3`, `elicottero.mp3` | I mezzi speciali |
| `aereo.mp3` | Lancio dei paracadutisti |
| `evento.mp3` | Arriva un evento a sorpresa |
| `tamburo.mp3` | Cambio turno |
| `click.mp3` | Tasti |

Restano sintetici: dadi, robot, vittoria e sconfitta brevi, fanfara finale, "whoosh" e impatto del duello.

## Tabella delle probabilità

Per chi vuole ritoccare l'equilibrio del gioco: con due dadi a sei facce.

| Serve almeno | Probabilità | Dove si usa |
|---|---|---|
| 6 | 72% | Carro armato |
| 7 | 58% | Assalto alla base, jet (1 soldato) |
| 8 | 42% | Tiro scelto, artiglieria (1 soldato) |
| 10 | 17% | Tiro scelto su bersaglio al riparo, jet (2 soldati) |
| 11 | 8% | Artiglieria (2 soldati) |
| Coppia | 17% | Medaglia, doppio colpo del carro armato |

## Com'è fatto

```
operazione-soldatini/
├── index.html      tutto il gioco: struttura, stile e logica in un solo file
├── sfx/            effetti sonori registrati (MP3)
└── README.md
```

- **Zero dipendenze, zero build.** HTML, CSS e JavaScript puri in un unico file. Gli unici caricamenti esterni sono tre font da Google Fonts.
- **Dadi 3D** in CSS: sono cubi veri che ruotano e si fermano, per costruzione, sulla faccia estratta.
- **Duello a fumetti** in CSS: pannelli diagonali, "VS", scritte tipo KABOOM! e CLANG!. Con l'opzione di sistema "Riduci movimento" le animazioni vengono saltate.
- **Audio** con Web Audio API: campioni MP3 per gli effetti, un piccolo sequencer per la colonna sonora, sintesi di riserva per tutto.
- **Layout adattivo:** telefono in verticale, telefono in orizzontale, tablet. Sugli schermi larghi il tabellone passa in una colonna laterale.
- **Salvataggio** della partita in `localStorage`, solo sul dispositivo di chi gioca.

## Personalizzare

Tutto sta in `index.html`, nella parte `<script>`:

| Cosa vuoi cambiare | Dove guardare |
|---|---|
| Eventi, testi e soglie dei dadi | l'oggetto `EV` |
| Sfide del Generale | l'elenco `SFIDE` |
| Scenari e colori del campo | l'oggetto `SC` |
| Brani della colonna sonora | l'oggetto `SONGS` (note MIDI e durate) |
| Abbinamento file audio → momento di gioco | l'oggetto `SAMPLES` |
| Colori degli eserciti | l'oggetto `COL` |
| Regole mostrate in app | la costante `RULES` |

Per sostituire un effetto basta mettere un MP3 con lo stesso nome nella cartella `sfx/`.

## Sviluppi futuri

- [ ] **Traduzioni:** italiano (lingua predefinita), inglese, francese, tedesco e spagnolo, con scelta della lingua dall'app.
- [ ] **Colonne sonore registrate** per ogni scenario, al posto della musica sintetizzata, con un brano più teso per le battaglie.

## Crediti e licenze

- **Ideazione e prove sul campo:** [alemux](https://github.com/alemux), con i suoi giovani generali.
- **Sviluppo:** realizzato in conversazione con Claude (Anthropic).
- **Effetti sonori in `sfx/`:** generati dall'autore con [Suno](https://suno.com). Il loro riutilizzo è soggetto ai termini di Suno validi per il piano con cui sono stati creati: verificali prima di ridistribuirli o usarli altrove.
- **Colonna sonora:** composta per questo gioco e sintetizzata dal browser.
- **Licenza del codice:** [MIT](LICENSE). Puoi usarlo, modificarlo e ridistribuirlo liberamente, citando l'autore. La licenza non copre i file audio della cartella `sfx/`.

---

**Buona battaglia, generali. E ricordate: chi perde rimette a posto i soldatini.**
