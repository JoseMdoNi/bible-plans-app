[← Torna alla vetrina](../README.it.md) · [English](engineering.md)

# Le decisioni di ingegneria

Per ogni scelta: il problema, le alternative, cosa è stato deciso e quanto è costato.

**Indice:** [Web app](#1-web-app-invece-degli-store) · [Permessi](#2-i-permessi-stanno-nel-database) · [Il server in mezzo](#3-il-browser-non-parla-mai-con-il-database) · [Account](#4-account-senza-email) · [Privacy](#5-privacy-per-dati-delicati) · [Giorni e timbri](#6-giorni-e-timbri-senza-doppioni) · [Guasti](#7-quando-il-database-non-risponde) · [Notifiche](#8-notifiche-che-non-stancano) · [Greco ed ebraico](#9-greco-ed-ebraico-parola-per-parola) · [Schermi](#10-un-solo-codice-per-tutti-gli-schermi) · [Lingue](#11-due-lingue) · [Prove](#12-come-si-prova)

## 1. Web app invece degli store

**Problema.** I ragazzi hanno telefoni diversi e l'app deve arrivare a tutti la stessa sera, con un link in chat.

**Alternative.** Due app native, oppure un'app ibrida pubblicata negli store.

**Scelta.** Una web app installabile (PWA), senza librerie aggiuntive: un manifest e un piccolo service worker. Una correzione è online in pochi minuti, senza revisione degli store.

**Costo.** Su iPhone le notifiche funzionano solo dopo aver aggiunto l'app alla schermata Home. Per questo l'app lo spiega passo per passo dalla prima apertura.

## 2. I permessi stanno nel database

**Problema.** Membri, leader, supervisori e admin vedono cose diverse. Se il controllo fosse solo nelle pagine, basterebbe dimenticarlo in una per mostrare i dati sbagliati.

**Scelta.** Ogni tabella ha regole riga per riga (Row Level Security di Postgres). Le operazioni delicate passano da funzioni del database che controllano chi le chiama.

**Costo.** Le regole SQL sono più difficili da scrivere e da correggere. Per questo hanno una propria serie di controlli automatici, vista al [punto 12](#12-come-si-prova).

Esempio: [la tabella delle note](../code/verse-marks.sql) e [le sue prove](../code/verse-marks.test.sql).

## 3. Il browser non parla mai con il database

**Problema.** Supabase permette di leggere i dati direttamente dal browser. È comodo, ma espone più superficie.

**Scelta.** Ogni richiesta passa dal nostro server, che usa la sessione della persona. Il browser può collegarsi solo al dominio dell'app, e una regola di sicurezza della pagina blocca il resto.

**Costo.** Un passaggio in più per ogni richiesta e niente aggiornamenti in tempo reale. Per una lettura al giorno non servono.

## 4. Account senza email

**Problema.** Molti ragazzi non usano l'email, e l'iscrizione libera avrebbe aperto l'app a chiunque.

**Scelta.** L'account lo crea il leader: nome utente, password provvisoria e un pulsante per mandarli in chat. Al primo accesso la password va cambiata.

**Costo.** Chi dimentica la password deve chiederla a una persona. In un gruppo che si vede ogni settimana è un limite accettabile.

## 5. Privacy per dati delicati

L'app riguarda la fede e, nei piani personali, argomenti come lutto, ansia o dipendenze.

- **Si raccoglie il minimo.** Per usare l'app non servono email né età.
- **Note e sottolineature** le legge solo chi le scrive. Nemmeno l'admin.
- **I piani personali** compaiono sul passaporto solo come numero. Chi può vederli è scritto nell'app, prima di iniziare.
- **Il report dell'anno** usa solo totali, mai nomi.
- **Le pagine personali** non vengono salvate nella memoria offline del telefono.
- **Cancellare un account** elimina anche i suoi dati.

## 6. Giorni e timbri senza doppioni

**Problema.** Il "giorno 12" di un gruppo dipende da quando è partito, dalle pause e dal fuso orario. E due tocchi veloci sull'ultimo giorno potevano dare due timbri.

**Scelta.** Il giorno si calcola sempre con l'orario di Roma, togliendo i giorni di pausa. È il database a controllare che il giorno sia aperto e a dare il timbro, nella stessa operazione della spunta. Una regola di unicità garantisce un solo timbro per ogni piano, in versione normale o intensa. Ogni avvio ricorda la sua versione, così chi stava già leggendo non ha visto cambiare nulla.

**Risultato.** Anche con richieste arrivate insieme, o rileggendo un piano già finito, il timbro resta uno.

## 7. Quando il database non risponde

**Problema.** Con il database lento, una pagina poteva restare ferma o, peggio, trattare la persona come se non avesse fatto l'accesso.

**Scelta.** Ogni richiesta ha un limite di [8 secondi](../code/timeout.ts). Il codice distingue "non hai fatto l'accesso" da "non riesco a saperlo": nel secondo caso mostra "Riprova" e nessuno viene scollegato.

Un altro limite nascosto: le risposte si fermano a 1000 righe senza avvisare. Chi aveva molte note ne vedeva solo una parte, quindi ora si [legge a blocchi](../code/in-blocks.ts).

## 8. Notifiche che non stancano

**Problema.** Un promemoria aiuta; dieci fanno disinstallare l'app.

**Scelta.** Ogni 15 minuti il database decide chi avvisare e il server spedisce. I limiti stanno in un punto solo:

- al massimo tre promemoria al giorno;
- un limite separato per risposte e inviti;
- silenzio dalle 22:30 alle 7:30;
- ogni tipo si può spegnere.

**Costo.** Un avviso può arrivare con qualche minuto di ritardo.

## 9. Greco ed ebraico parola per parola

**Problema.** Mostrare quale parola greca o ebraica sta dietro ogni parola italiana. Per la Riveduta 1927 non avevo un abbinamento pronto da usare.

**Scelta.** I testi originali vengono da STEP Bible, con licenza aperta. Uno script abbina le parole in anticipo e crea un file per ciascuno dei 1.189 capitoli. L'app scarica solo il capitolo aperto, senza interrogare il database. Il significato segue il senso della parola in quel versetto: la stessa parola ebraica può essere "casa" o "palazzo".

**Costo.** L'abbinamento automatico può sbagliare qualche parola, e l'app lo dice sotto il testo.

**Diritti.** Si usano solo testi di pubblico dominio o con licenza aperta. Altre fonti più comode vietano la copia, quindi sono state escluse.

## 10. Un solo codice per tutti gli schermi

**Scelta.** Gli stessi componenti cambiano posto secondo lo spazio. Panoramica e testo originale sono un foglio dal basso su telefono e un pannello a destra su tablet e computer. Il testo biblico resta in una colonna comoda da leggere anche su schermi molto larghi.

Nel pannello lo stesso elenco di voci crea la barra in basso su telefono e tablet e il menu a sinistra su computer.

## 11. Due lingue

**Scelta.** L'app è scritta in italiano. Un dizionario traduce sullo schermo testi, piani e nomi dei libri, e la Bibbia passa alla versione inglese.

**Costo.** Ogni testo nuovo va aggiunto anche al dizionario, altrimenti resta in italiano. In cambio il codice si legge senza chiavi al posto delle frasi.

## 12. Come si prova

| Controllo | Cosa protegge |
|---|---|
| **Oltre 500 controlli sul database** | Permessi di ogni ruolo, calcolo dei giorni, timbri, obiettivi e notifiche |
| **126 test sul codice** | Letture, testi biblici, account, traduzioni, report e guasti del database |
| **TypeScript e controllo dello stile** | Errori visibili prima di pubblicare |
| **Prove su schermo** | Le pagine a più larghezze, con persone inventate |

Le prove si fanno su una copia locale con dati finti, mai su quella vera.

**Cosa manca.** Non ci sono ancora test automatici per il percorso di accesso: oggi si prova a mano. È il prossimo passo.
