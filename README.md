<div align="center">

<a href="https://nanus.it">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/logo-negativo.svg">
    <img src=".github/assets/logo.svg" alt="nanus." width="260">
  </picture>
</a>

### Il gestionale italiano per la fatturazione elettronica

Fatture elettroniche, preventivi, DDT, ordini, magazzino, scadenze e prima nota.<br>
Nel browser, sullo smartphone e sul computer, anche senza connessione.

[![Ultima versione](https://img.shields.io/github/v/release/dioxvi/nanus-download?label=versione&color=1F5F8B&style=flat-square)](https://github.com/dioxvi/nanus-download/releases/latest)
[![Data](https://img.shields.io/github/release-date/dioxvi/nanus-download?label=pubblicata&color=1F5F8B&style=flat-square)](https://github.com/dioxvi/nanus-download/releases/latest)
[![Download](https://img.shields.io/github/downloads/dioxvi/nanus-download/total?label=download&color=1F5F8B&style=flat-square)](https://github.com/dioxvi/nanus-download/releases)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-14232F?style=flat-square)
![Linux](https://img.shields.io/badge/Linux-AppImage%20%7C%20deb%20%7C%20rpm-14232F?style=flat-square)

<br>

[![Scarica Nanus](https://img.shields.io/badge/Scarica_Nanus-1F5F8B?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0xMSAzaDJ2OS4yTDE2LjYgOC42bDEuNCAxLjRMMTIgMTZsLTYtNiAxLjQtMS40TDExIDEyLjJ6TTQgMThoMTZ2Mkg0eiIvPjwvc3ZnPg==)](https://github.com/dioxvi/nanus-download/releases/latest)
&nbsp;
[![Apri nel browser](https://img.shields.io/badge/Apri_nel_browser-14232F?style=for-the-badge)](https://app.nanus.it)
&nbsp;
[![nanus.it](https://img.shields.io/badge/nanus.it-E6EEF4?style=for-the-badge)](https://nanus.it)

[Italiano](#scarica) · [English](#english)

</div>

<br>

<p align="center">
  <img src=".github/assets/fattura.gif" alt="Animazione: in Nanus si crea una fattura scegliendo il cliente e gli articoli dal codice, e la si emette" width="88%">
</p>
<p align="center"><sub>Una fattura dall'inizio all'emissione, registrata sull'app con i dati di un'azienda d'esempio.</sub></p>

---

## Scarica

Questo repository contiene **solo gli installer** dell'app desktop di Nanus. Ogni versione è nella sezione
[Releases](https://github.com/dioxvi/nanus-download/releases), con le note di rilascio in italiano e in inglese.

| Sistema | File da scaricare | Requisiti |
|---|---|---|
| **Windows** | `Nanus_X.Y.Z_x64-setup.exe` (consigliato)<br>`Nanus_X.Y.Z_x64_en-US.msi` per le reti aziendali | Windows 10 o 11, 64 bit |
| **Linux** | `Nanus_X.Y.Z_amd64.AppImage` (qualsiasi distribuzione)<br>`Nanus_X.Y.Z_amd64.deb` per Debian e Ubuntu<br>`Nanus-X.Y.Z-1.x86_64.rpm` per Fedora e openSUSE | 64 bit (x86_64) |
| **macOS** | In arrivo: nel frattempo usa Nanus [nel browser](https://app.nanus.it) | macOS 11 o successivo |

**[⬇ Scarica l'ultima versione](https://github.com/dioxvi/nanus-download/releases/latest)** · oppure dalla pagina
**[nanus.it/download](https://nanus.it/download)**, che mostra il file giusto per il tuo computer con la sua impronta SHA-256.

> Nel browser e sullo smartphone non c'è nulla da installare: basta aprire **[app.nanus.it](https://app.nanus.it)**.

## Installazione

<details open>
<summary><b>Windows</b></summary>

1. Scarica `Nanus_X.Y.Z_x64-setup.exe` e aprilo.
2. Segui la procedura: l'installer è **firmato digitalmente da Maingage S.r.l.**, quindi Windows mostra il nome
   dell'editore.
3. Apri Nanus dal menu Start.

Il pacchetto `.msi` serve a chi distribuisce il programma su più computer di un'azienda (Criteri di gruppo,
Intune e simili).
</details>

<details>
<summary><b>Linux</b></summary>

**AppImage**, senza installare nulla:

```bash
chmod +x Nanus_*_amd64.AppImage
./Nanus_*_amd64.AppImage
```

**Debian e Ubuntu**:

```bash
sudo apt install ./Nanus_*_amd64.deb
```

**Fedora e openSUSE**:

```bash
sudo dnf install ./Nanus-*.x86_64.rpm      # Fedora
sudo zypper install ./Nanus-*.x86_64.rpm   # openSUSE
```
</details>

## Aggiornamenti automatici

L'app si aggiorna da sola. All'avvio, e poi ogni 6 ore se resta aperta, controlla se c'è una versione nuova,
la scarica mentre lavori e **ne verifica la firma digitale** prima di tenerla pronta. L'aggiornamento si installa
alla chiusura, oppure subito con **Aggiorna ora** nella Home. I tuoi dati restano dove sono.

Con i pacchetti `.msi`, `.deb` e `.rpm` l'aggiornamento chiede la password di amministratore: è normale.

## Verifica il file scaricato

Ogni versione ha il file `SHA256SUMS.txt` con l'impronta SHA-256 di tutti gli installer. Calcola quella del file
scaricato e confrontala:

```powershell
# Windows (PowerShell)
Get-FileHash .\Nanus_X.Y.Z_x64-setup.exe -Algorithm SHA256
```

```bash
# Linux e macOS (Terminale), nella cartella dei file scaricati
sha256sum --ignore-missing -c SHA256SUMS.txt
```

## Cosa fa Nanus

<table>
<tr>
<td width="62%" valign="top">

- **Fattura elettronica** verso privati, aziende e Pubblica Amministrazione, con invio e ricezione diretti
  dallo SDI e i controlli fiscali prima dell'invio. Lo stato di consegna è sempre chiaro, anche quando lo SDI
  mette la fattura nel cassetto fiscale del cliente: «Consegnata (cassetto fiscale)». Le fatture alla PA si
  firmano con la firma remota Aruba, anche più fatture insieme con un solo codice OTP. Se scegli Nanus per
  inviare e ricevere (cloud), il tuo codice destinatario SDI è **18IE4LL**.
- **Conservazione a norma gratuita** con il servizio dell'Agenzia delle Entrate: nelle impostazioni i passi per
  aderire e un promemoria che ogni tre anni ti ricorda di controllare l'adesione.
- **Preventivi, ordini, DDT** e fatture che nascono l'una dall'altra, con stampa e invio per email. Gli
  ordini elettronici NSO delle aziende sanitarie e degli enti pubblici si importano come ordini da fatturare,
  con il numero dell'ente e i suoi codici articolo; ogni ente può avere la sua serie di fatture (per esempio FATTPA);
  con più DDT spuntati stampi o mandi per email il giro di consegne e scrivi una volta sola l'inizio del
  trasporto per tutti (nel DDT nuovo è proposto con la data e l'ora dell'emissione), e a fine mese crei in
  blocco le fatture differite, una per cliente. Ogni documento si vede in **anteprima PDF** anche prima di salvarlo, e ha
  quattro **campi tuoi** (per esempio Commessa) che passano da un documento all'altro; sulle righe i campi
  tuoi sono sei.
- **Clienti e fornitori** con la scheda che si compila da sola dalla partita IVA, persone di riferimento e
  scadenze proprie del singolo cliente.
- **Magazzino** con giacenze, depositi, varianti, lotti e matricole.
- **Scadenze**, incassi, pagamenti, RiBa e SDD con lo stato di ogni effetto (da emettere, emesso, saldato o
  insoluto, con la data); **prima nota** di casse, conti e carte; bonifici ai fornitori in un file per la banca.
- **Contabilità** ricavata dai documenti: registri e liquidazioni IVA con il file della comunicazione
  trimestrale, partita doppia con piano dei conti, giornale, mastrini e bilancio, ratei, risconti e chiusura
  dell'anno. È a uso interno: libri obbligatori e dichiarazioni restano al commercialista.
- **Documenti più veloci**: subtotali e righe in percentuale, margine e disponibilità per riga, invio con
  WhatsApp, foto degli articoli con catalogo e preventivo illustrati, modifica di più schede insieme. Su
  Windows «Apri WhatsApp con il PDF» apre la chat del cliente nell'app WhatsApp con il PDF già allegato:
  controlli e premi Invio. Con l'app collegata a Nanus Cloud il PDF può anche viaggiare come collegamento
  nel messaggio; nel PDF della fattura ogni ritenuta ha il suo nome e la sua aliquota.
- **Estratto conto e trasporto** (3.17.0): dalla scheda del cliente crei l'estratto conto in PDF, con
  documenti, incassi e saldo, e lo mandi con email o WhatsApp scegliendo quali voci mostrare. Nei DDT e
  nelle fatture accompagnatorie colli, peso lordo e peso netto si propongono da soli dagli articoli, la
  causale si sceglie tra le più comuni (omaggio, conto vendita, tentata vendita…) e il luogo di partenza
  si stampa quando la merce esce da un deposito con un altro indirizzo. Sul computer le voci di «Altro»
  sono pulsanti già in vista.
- **DDT da correggere e con i prezzi** (3.18.0): il DDT emesso si modifica finché non è in una fattura, con lo
  stesso numero e il magazzino che si aggiorna da solo; nelle righe vedi l'ultimo prezzo fatto a quel cliente,
  e i prezzi si stampano su tutti i DDT, solo per certi clienti o una volta sola.
- **Banca dall'elenco, ricevute SDI e commercialista** (3.19.0): la banca del cliente si sceglie da un elenco e
  l'ABI si compila da solo; le fatture XML importate con le ricevute dello SDI mostrano l'esito vero; con Nanus
  Cloud inviti il commercialista con un ruolo suo, che non occupa le connessioni del piano. Dall'elenco degli
  articoli stampi le etichette solo di quelli spuntati.
- **Banco con buoni e gift card, macchine dei clienti, calcoli nei campi** (3.20.0): al banco fai lo sconto sul
  totale, dividi il pagamento tra contanti e carta, vendi una gift card con il suo codice e la fai spendere anche
  in più volte. Nella scheda del cliente tieni macchine e impianti con matricola e garanzia, li scegli nel
  rapporto d'intervento e ne vedi lo storico. In quantità e prezzi scrivi «12*3,5» e resta il risultato. La
  campanella avvisa dei lotti in scadenza e dal DDT o dalla fattura stampi le etichette della merce.
- **Backup dove vuoi tu** (3.20.0): «Scarica il backup» apre «Salva con nome», così scegli cartella e nome del
  file. Con l'app collegata al cloud puoi far salvare da sola, ogni giorno, una copia nella cartella che scegli.
- **I numeri di sempre anche senza internet** (3.22.0): se DDT e fatture li emetti solo da quel computer, con
  l'app collegata al cloud scegli «Continua con i numeri di sempre»: quando la connessione manca i documenti
  proseguono il progressivo normale, con numeri definitivi, e li stampi subito.
- **Autofatture più chiare, elenchi più veloci** (3.22.0): la scheda dell'autofattura mostra i dati del file e la
  fattura collegata; quelle che tornano dallo SDI vanno da sole tra le autofatture, senza registrarle due volte.
  Negli elenchi elimini più righe insieme, con conferma, e il nome del cliente o del fornitore apre la sua scheda.
- **Righe da riordinare e FatturaPA 1.5** (3.23.0): in preventivi, ordini, DDT, fatture e acquisti trascini le
  righe con il mouse o con il dito, oppure premi Alt con la freccia su o giù. Le fatture elettroniche seguono le
  nuove specifiche FatturaPA 1.5, con il regime RF21 degli enti del Terzo settore.
- **PDF e file salvati nell'app desktop** (3.24.0): anteprime e PDF scaricati si aprono dentro Nanus, con la cartella
  in vista e il pulsante per aprirla. Nelle impostazioni scegli una cartella fissa o «Chiedi ogni volta».
- **Statistiche ridisegnate** (3.24.0): scegli l'anno con un clic, premi un indicatore e grafico e tabella lo
  seguono; un clic su un mese, un cliente o un articolo apre il suo dettaglio.
- **Duplica dagli elenchi** (3.24.0): scegli un preventivo, un ordine, un DDT, una fattura o un articolo e ne apri
  la copia, pronta da salvare. Nazione e provincia si scelgono scrivendo le iniziali.
- **Dal magazzino al documento** (3.24.0): nei movimenti apri con un clic la fattura, il DDT, l'acquisto, l'arrivo
  o la vendita che ha mosso la merce.
- **Fatture d'acquisto complete** (3.24.0): quelle importate da un altro programma con i soli importi prendono voci e
  ritenuta dal loro file XML.
- **L'agente si legge dalla fattura** (3.24.0): l'agente vede i documenti con il suo nome e su quelli matura la
  provvigione, anche se il cliente non è suo. Se lo togli da una fattura, quella non la vede e non conta.
- **Cloud, computer o rete dell'ufficio dal primo avvio** (3.25.0): appena aperta, l'app desktop chiede se usarla
  collegata al tuo account cloud, con i dati su questo computer o collegata a un altro computer dell'ufficio
  (rete locale, anche senza internet). La scelta si cambia quando vuoi dalle impostazioni.
- **Email di accesso che cambi da solo** (3.25.0): in Impostazioni → Utenti e accesso scrivi il nuovo indirizzo e
  lo confermi dal collegamento che riceve; con l'app di autenticazione attiva serve anche il suo codice.
- **Rete dell'ufficio anche con il computer principale spento** (3.26.0): gli altri computer tengono una copia
  dei dati e continuano a lavorare; quando il principale torna gli mandano il lavoro e ti dicono che cosa è cambiato.
- **Canale diretto di Nanus anche dall'app desktop** (3.26.0): con la licenza invii e ricevi le fatture
  elettroniche con il codice destinatario 18IE4LL, senza PEC né intermediari; serve internet solo per inviare e ricevere.
- **Produzione con la distinta base e gruppi di prodotti** (3.27.0): Nanus scarica i componenti, carica il prodotto
  assemblato al loro costo e ti dice quanti ne puoi fare. Con un gruppo entrano nel documento tutti i componenti.
- **Listini con la formula** (3.27.0): un listino parte dal prezzo base, dal costo o da un altro listino, con
  percentuale, importo fisso e arrotondamento.
- **Banco a tocco e tessera cliente** (3.27.0): tasti grandi per categoria e articolo, importi rapidi per i contanti
  e una tessera con codice a barre che mette il cliente sulla vendita.
- **Elenchi raggruppati** (3.27.0): per cliente, per stato o per mese, ogni gruppo con i suoi subtotali.
- **Maiuscole a posto** (3.27.0): «Normalizza maiuscole» sistema nome e indirizzo arrivati tutti in maiuscolo.
- **Archivi su chiavetta, disco esterno o NAS** (3.28.0): in Impostazioni → Importazione e backup → Archivi ne crei
  quanti vuoi, completi o solo per il magazzino, anche con una password. All'avvio scegli quale aprire.
- **Un testo per ogni email** (3.28.0): fattura, preventivo, DDT, sollecito e gli altri documenti hanno ognuno il
  proprio testo, e un'etichetta dice se la posta in uscita funziona o che cosa correggere.
- **Fattura d'acconto dall'ordine** (3.29.0): scegli una percentuale o un importo e la fattura è pronta. Quando poi
  fatturi la merce, dall'ordine o dai DDT, l'acconto viene tolto da solo, con il riferimento alla sua fattura.
- **Un anno in un clic** (3.23.0): accanto alla ricerca degli elenchi scegli Tutto, l'anno in corso, quello prima
  o un altro anno in cui hai documenti, e vedi subito che cosa hai venduto o comprato, con i totali.
- **Fatture dei fornitori** registrate con «Registra» (conto di costo, rate, data di competenza IVA) e
  leggibili in un PDF ordinato, oltre al foglio dell'Agenzia delle Entrate. Parcelle con ritenuta e fatture con
  il bollo addebitato arrivano con il totale e il netto da pagare che chiede il fornitore.
- **Stampe con il tuo modello**: logo, colori e testi, e un modello diverso per ogni tipo di documento, se vuoi.
  Nei documenti da pagare con bonifico le coordinate bancarie complete: intestatario, banca, IBAN e BIC/SWIFT.
  Il pagamento sta sotto i totali in fatture, preventivi, pro forma e ordini; con la RiBa compare la banca
  d'appoggio del cliente.
- **Settori** (centri di costo e di ricavo) e **statistiche** per capire quale ramo dell'attività rende di più.
- **Agenti** con la loro area riservata e le provvigioni, più aziende nello stesso programma, **API e webhook**.
- **Passa a Nanus** da Easyfatt, Invoicex o Fatture in Cloud portando con te l'archivio, e scarica tutti i
  tuoi dati quando vuoi.
- **Elenchi come un foglio di calcolo**: cifre allineate a destra, imponibile accanto al totale, riga dei
  totali in fondo, selezione delle righe con le caselle, Ctrl e Maiusc, filtro sotto ogni colonna con la
  tendina per stati e pagamenti, **Stampa** ed **Excel** di ogni elenco.
- **Indietro che ricorda il percorso**: da ogni pagina torni a quella da cui sei arrivato, come nel browser,
  con l'elenco della sezione accanto.
- **Menu a tua misura**: una voce diretta per note di credito, parcelle, pro forma e gli altri tipi di
  documento che usi di più.
- **Anche senza mouse**: Tab tra campi e linguette, frecce tra le righe, Ctrl+S per salvare, Esc per tornare
  indietro.

Tutte le funzioni: [nanus.it/funzionalita](https://nanus.it/funzionalita) ·
Novità di ogni versione: [nanus.it/novita](https://nanus.it/novita)

</td>
<td width="38%" align="center" valign="top">
<img src=".github/assets/m-home.webp" alt="Nanus sullo smartphone" width="240">
</td>
</tr>
</table>

<table>
<tr>
<td width="50%"><img src=".github/assets/fatture.webp" alt="Elenco delle fatture con lo stato di consegna allo SDI"></td>
<td width="50%"><img src=".github/assets/scadenze.webp" alt="Scadenzario con incassi e pagamenti"></td>
</tr>
<tr>
<td align="center"><sub>Fatture e stato di consegna allo SDI</sub></td>
<td align="center"><sub>Scadenze, incassi e pagamenti</sub></td>
</tr>
<tr>
<td width="50%"><img src=".github/assets/prima-nota.webp" alt="Prima nota con i saldi di casse, conti e carte"></td>
<td width="50%"><img src=".github/assets/settori.webp" alt="Ricavi e costi per settore nelle statistiche"></td>
</tr>
<tr>
<td align="center"><sub>Prima nota di casse, conti e carte</sub></td>
<td align="center"><sub>Ricavi e costi per settore</sub></td>
</tr>
</table>

## I tuoi dati

- Sull'app desktop i dati stanno **in una cartella del tuo computer** e Nanus funziona anche senza connessione.
- Ogni giorno Nanus fa da solo una copia dei dati e conserva le ultime 14: le ripristini da
  Impostazioni → Importazione e backup → Backup e ripristino.
- Con un piano a pagamento l'app desktop può anche lavorare **collegata al cloud**, con gli stessi dati che vedi
  nel browser. **Se internet manca continui a lavorare** (3.18.0) con la copia tenuta sul computer: al ritorno
  della connessione Nanus manda tutto al cloud, dà i numeri definitivi e ti mostra che cosa è cambiato. Se devi
  stampare e consegnare anche in quei momenti, attivi una numerazione propria del computer, come 1/PC1.
- Se l'app non è collegata al cloud, dalla 3.19.0 ti chiede una volta se vuoi partecipare al **conteggio anonimo**
  delle app in uso. È facoltativo e solo a fini statistici: senza il tuo sì non parte niente; con il sì, una volta
  al giorno e se c'è internet, manda solo la versione di Nanus e il sistema operativo. Cambi idea quando vuoi in
  Impostazioni → Utenti e accesso → Desktop e rete.

## Piani

Il piano **Free** è gratuito sull'app desktop, fino a 100 documenti l'anno, con gli stessi controlli fiscali dei
piani a pagamento. Con il piano Free i PDF dei documenti portano in fondo alla pagina una riga piccola e chiara,
«Documento creato con Nanus - nanus.it»; con i piani a pagamento non c'è. Cloud, invio automatico allo SDI,
magazzino e più persone al lavoro sono nei piani Essenziale, Pro e Business. Dettagli e prezzi:
[nanus.it/prezzi](https://nanus.it/prezzi).

## Aiuto e contatti

- 📖 Manuali: [nanus.it/manuali](https://nanus.it/manuali)
- ✉️ Assistenza: [info@nanus.it](mailto:info@nanus.it), oppure dall'app da Impostazioni → Assistenza e segnalazioni
- 🔒 Privacy: [privacy@nanus.it](mailto:privacy@nanus.it) · [Informativa](https://nanus.it/privacy)

Per segnalare un problema scrivici all'indirizzo di assistenza: in questo repository le issue non sono seguite.

---

<a id="english"></a>

## English

**Nanus** is Italian e-invoicing and business management software: e-invoices sent and received directly
through the SDI, quotes, orders, delivery notes, inventory, due dates, cash book, cost and revenue centres,
sales agents, reports, API and webhooks, in the browser, on your phone and on your computer, also offline.
This repository only hosts the **desktop app installers**.

| System | File | Requirements |
|---|---|---|
| **Windows** | `Nanus_X.Y.Z_x64-setup.exe` (recommended), or `.msi` for managed networks | Windows 10 or 11, 64-bit |
| **Linux** | `.AppImage` (any distribution), `.deb` (Debian, Ubuntu), `.rpm` (Fedora, openSUSE) | 64-bit (x86_64) |
| **macOS** | Coming soon: meanwhile use Nanus [in your browser](https://app.nanus.it) | macOS 11 or later |

**[⬇ Download the latest version](https://github.com/dioxvi/nanus-download/releases/latest)** or go to
**[nanus.it/en/download](https://nanus.it/en/download)**.

- **Signed:** the Windows installer is digitally signed by Maingage S.r.l.; every update is signed and verified
  by the app before it is installed.
- **Automatic updates:** the app checks at start-up and every 6 hours, downloads in the background and installs
  when you close it, or right away with **Update now**.
- **Checksums:** every release includes `SHA256SUMS.txt`.
- **Your data** stays in a folder on your computer, with a daily backup (last 14 kept).
- **Fast data entry:** new contacts filled in from the VAT number, and the whole app usable with the
  keyboard alone (Tab between fields and tabs, arrows between lines, Ctrl+S to save, Esc to go back).
- **Lists like a spreadsheet:** right-aligned figures, net amount next to the total, a totals row at the
  bottom, row selection with checkboxes, Ctrl and Shift, a filter under every column, with a dropdown for
  statuses and payment methods, and **Print** and **Excel** for every list.
- **A Back button that remembers your path:** from any page you return to the one you came from, as in a
  browser, with the section's list next to it.
- **A menu that fits you:** a direct item for credit notes, professional fee invoices, pro forma and the
  other document types you use most.
- **Bank transfers from abroad too:** documents payable by bank transfer show the full bank details, with
  account holder, bank, IBAN and BIC/SWIFT. The payment prints below the totals on invoices, quotes, pro forma
  invoices and orders; with a bank receipt (RiBa) the customer's bank appears instead.
- **Bank receipts (RiBa) and direct debits** show where each item stands: to be issued, issued, settled or
  unpaid, with the date. NSO electronic orders from health authorities and public bodies import as sales orders, with the body's own order number and item codes, and each body can have its own invoice series (for example FATTPA).
- **Nanus's SDI code:** if you choose Nanus to send and receive e-invoices (cloud), your SDI recipient code
  is **18IE4LL**.
- **Free legal archiving** with the Revenue Agency's service: the settings give the steps to join and a
  reminder to check your agreement every three years.
- **A clear delivery status:** an invoice the SDI places in the customer's tax drawer reads
  “Delivered (tax drawer)”, with a reminder to let the customer know. Invoices to public bodies can be signed
  with Aruba remote signing, several at once with a single OTP code.
- **Delivery runs:** tick several delivery notes to print the run summary or email it in one go, and write
  the transport start once for all of them (a new delivery note suggests the date and time of issue). At
  month end, deferred invoices are created in bulk, one per customer.
- **Accounting from your documents:** VAT registers and settlements with the quarterly communication file,
  double entry with chart of accounts, journal, ledgers and balance sheet, accruals, deferrals and year-end
  closing, for internal use. Supplier bank transfers in one file for the bank.
- **Faster documents:** subtotals and percentage lines, margin and availability per line, sending by
  WhatsApp, product photos with an illustrated catalogue and quote, editing several records together. On
  Windows “Open WhatsApp with the PDF” opens the customer's chat in the WhatsApp app with the PDF already
  attached: check it and press Enter. With the app connected to Nanus Cloud the PDF can also travel as a
  link in the message; in the invoice PDF every withholding has its own name and rate.
- **Statement of account and transport** (3.17.0): from the customer record you create the statement as
  a PDF, with documents, payments and balance, and send it by email or WhatsApp choosing which entries to
  show. On delivery notes and accompanying invoices packages, gross and net weight are suggested from the
  items, the reason is picked among the most common ones (free gift, sale or return, van sale…) and the
  place of departure is printed when goods leave from a warehouse with a different address. On a computer
  the entries of “More” are buttons already in view.
- **Delivery notes you can correct, with prices** (3.18.0): an issued delivery note can be edited until it is
  invoiced, keeping its number while stock updates on its own; lines show the last price you gave that
  customer, and prices can be printed on every delivery note, only for some customers or just once.
- **Banks from a list, SDI receipts and accountant** (3.19.0): pick the customer's bank from a list and the ABI
  code fills in by itself; XML invoices imported with their SDI receipts show the real outcome; with Nanus Cloud
  you invite your accountant with a role of their own, which takes up no connection of your plan. From the item
  list you print labels for the ticked items only.
- **Counter with vouchers and gift cards, customers' machines, calculations in fields** (3.20.0): at the counter
  you give a discount on the total, split the payment between cash and card, sell a gift card with its own code
  and let it be spent in several goes. The customer record keeps machines and systems with serial number and
  warranty; you pick them in the service report and see their history. In quantities and prices type "12*3.5"
  and the result stays. The bell warns about batches close to expiry, and labels print from a delivery note or
  an invoice.
- **Backup where you want it** (3.20.0): "Download backup" opens "Save as", so you choose folder and file name.
  With the app connected to the cloud, a copy can be saved by itself every day in the folder you choose.
- **The usual numbers even without internet** (3.22.0): if you issue delivery notes and invoices only from
  that computer, with the app connected to the cloud choose "Carry on with the usual numbers": when the
  connection is down documents carry on the normal sequence, with final numbers, and you print them right away.
- **Clearer self-invoices, quicker lists** (3.22.0): the self-invoice page shows the file's data and the linked
  invoice; those coming back from the SDI go by themselves among self-invoices, without being recorded twice.
  In lists you delete several rows at once, with a confirmation, and the customer or supplier name opens its record.
- **Lines you can reorder and FatturaPA 1.5** (3.23.0): in quotes, orders, delivery notes, invoices and
  purchases you drag lines with the mouse or your finger, or press Alt with the up or down arrow. E-invoices
  follow the new FatturaPA 1.5 specifications, including the RF21 regime for third-sector bodies.
- **PDFs and files saved by the desktop app** (3.24.0): previews and downloaded PDFs open inside Nanus, with the
  folder in view and a button to open it. In the settings you choose a fixed folder or “Ask every time”.
- **Redesigned statistics** (3.24.0): pick the year in one click, press a figure and the chart and table follow
  it; one click on a month, a customer or an item opens its detail.
- **Duplicate from the lists** (3.24.0): pick a quote, order, delivery note, invoice or product and open its copy,
  ready to save. Country and province are picked by typing the first letters.
- **From inventory to the document** (3.24.0): in the movements, one click opens the invoice, delivery note, purchase,
  goods receipt or sale that moved the goods.
- **Complete purchase invoices** (3.24.0): those imported from another program with amounts only get their lines and
  withholding tax from their XML file.
- **The agent comes from the invoice** (3.24.0): agents see the documents that name them and earn commission on
  those, even if the customer is not theirs. Remove them from an invoice and they neither see it nor earn on it.
- **Cloud, computer or office network from the first launch** (3.25.0): as soon as it opens, the desktop app asks
  whether to use it connected to your cloud account, with the data on this computer or connected to another
  computer in the office (local network, even without the internet). You can change the choice in the settings.
- **A sign-in email you change yourself** (3.25.0): in Settings → Users and sign-in you enter the new address and
  confirm it from the link it receives; with an authenticator app on, its code is needed too.
- **Office network even when the main computer is off** (3.26.0): the other computers keep a copy of the data
  and carry on working; when the main one is back they send it the work and tell you what changed.
- **Nanus's direct channel from the desktop app too** (3.26.0): with a licence you send and receive e-invoices
  with recipient code 18IE4LL, with no PEC mailbox or intermediary; the internet is needed only to send and receive.
- **Production with a bill of materials and product groups** (3.27.0): Nanus unloads the components, loads the
  assembled product at their cost and tells you how many you can make. A group adds all its components to the document.
- **Price lists with a formula** (3.27.0): a list starts from the base price, the cost or another price list, with a
  percentage, a fixed amount and rounding.
- **Touch Counter and customer card** (3.27.0): large keys by category and item, quick cash amounts and a card with a
  barcode that puts the customer on the sale.
- **Grouped lists** (3.27.0): by customer, by status or by month, each group with its subtotals.
- **Capital letters tidied up** (3.27.0): "Fix capital letters" corrects names and addresses written all in capitals.
- **Archives on a USB stick, external disk or NAS** (3.28.0): in Settings → Import and backup → Archives you create
  as many as you like, in full or for the warehouse only, with a password too. At start-up you choose which to open.
- **A text for each email** (3.28.0): invoices, quotes, delivery notes, reminders and the other documents each have
  their own text, and a label tells you whether outgoing mail works or what to fix.
- **Advance invoice from the order** (3.29.0): choose a percentage or an amount and the invoice is ready. When you
  later invoice the goods, from the order or the delivery notes, the advance is deducted by itself, with its reference.
- **One year in one click** (3.23.0): next to the search of every dated list you choose All, the current year, the
  previous one or any other year with documents, and see at once what you sold or bought, with the totals.
- **Keeps working when the internet goes down** (3.18.0): the desktop app connected to the cloud (paid plans)
  carries on with the copy on the computer; when the connection is back it sends everything to the cloud,
  assigns the final numbers and shows you what changed. If you need to print and deliver in the meantime, turn
  on the computer's own numbering, such as 1/PC1.
- **Anonymous count, only if you say yes** (3.19.0): an app that is not connected to the cloud asks once whether
  you want to take part in the anonymous count of apps in use. It is optional and for statistics only: once a
  day, if there is internet, it sends just the Nanus version and the operating system. Nothing is sent without
  your consent and you can change your mind in the settings.
- **PDF preview and your own fields:** every document can be previewed as a PDF even before saving, and has
  four fields of your own (for example Job) that pass from one document to the next; lines have six.
- **Supplier invoices:** recorded with **Record** (expense account, instalments, VAT accrual date) and
  readable as a tidy PDF, besides the Revenue Agency sheet; a different print template for each document
  type, if you want. Invoices with withholding tax or stamp duty charged come in with the total and the net
  to pay the supplier asks for.
- **Switching:** bring your archive from Easyfatt, Invoicex or Fatture in Cloud, and download all your data
  whenever you want.
- **Free plan:** up to 100 documents a year on the desktop app; document PDFs carry a small, faint line at the
  bottom of the page, “Made with Nanus - nanus.it”, which paid plans do not have. Plans:
  [nanus.it/en/pricing](https://nanus.it/en/pricing).
- **Help:** [manuals](https://nanus.it/en/manuals) · [info@nanus.it](mailto:info@nanus.it)

---

<div align="center">
<sub>
Nanus è un prodotto di <b>Maingage S.r.l.</b> · Via Grotte 42, 70013 Castellana Grotte (BA) · P.IVA 08372160724<br>
I nomi di altri programmi citati appartengono ai rispettivi titolari e servono solo a indicare da dove si importano i dati.<br>
© Maingage S.r.l. Tutti i diritti riservati. Il codice sorgente di Nanus non è pubblico.
</sub>
</div>
