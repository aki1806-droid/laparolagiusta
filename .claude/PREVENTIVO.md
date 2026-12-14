> Copia dal repository `aki1806-droid/Prove` (13/12/2026): i percorsi `progetti/strumenti/…` e `preventivo.py` sono di quel repository.

# Preventivo: la regola di sempre

Regola portatile, valida in qualunque progetto e ambiente. Data da Achille il 13 dicembre 2026, in tre passi:
«voglio sempre preventivi, ma anche alternative di qualità; voglio spendere meno ma non rinunciare alla qualità dei
contenuti», poi «ogni volta per lo stesso contenuto mi fai almeno 8 preventivi con combinazioni e qualità diverse», poi
«i preventivi devono riguardare anche gli altri connettori e strumenti, non solo Higgsfield».

## 1. Quando

**Prima di ogni progetto** (video, reel, clip, immagini, voce, corso, serie), e ogni volta che un progetto cambia
dimensione (più minuti, più clip, un formato in più). Il preventivo si presenta **insieme alle domande fisse** (voce,
destinatari, account HeyGen e avatar, strumento per immagini e clip, programmazione Robin): è una delle domande di
sempre, non un passaggio facoltativo. Senza la scelta di Achille non si genera nulla che costi crediti.

## 2. Come si prepara

1. **Si leggono i saldi veri** di tutti i portafogli, non quelli dell'ultima volta:
   Higgsfield (`balance`), HeyGen account 1 connettore (`get_current_user`), HeyGen chiave API
   (`heygen_api.py utente`), Heygen 2 (`mcp__Heygen_2__get_current_user`), ElevenLabs (`account_get_usage`).
   Higgsfield API: `python3 progetti/strumenti/hf_api_saldo.py` (repo Prove) verifica la chiave; il saldo in dollari
   l'API non lo dà (nessun endpoint, verificato il 14/12), si legge su console.higgsfield.ai e lo si dice.
   I nuovi saldi vanno in `progetti/strumenti/listino.json` → `saldi_ultimi`.
2. **Si contano le unità del contenuto**: immagini, clip da 5 s, minuti di voce, minuti di avatar, e quante clip sono
   «di copertina» (di regola un terzo: apertura, chiusura, momenti chiave).
3. **Si lancia il calcolatore su tutti i connettori**:
   `python3 progetti/strumenti/preventivo.py --immagini N --clip N --voce MIN [--avatar MIN] [--eroi N] --matrice`
   `--solo piattaforma` si usa solo se Achille chiede espressamente una piattaforma, e anche allora si mostra almeno
   un confronto con le altre.

## 3. Cosa si presenta

**Almeno otto pacchetti per lo stesso contenuto**, con combinazioni e qualità diverse. Il calcolatore ne fa nove:

| # | pacchetto | clip | immagini |
|---|---|---|---|
| 1 | Cinema | tutte su una strada «pregiata» (Seedance 2.5) | qualità 3 |
| 2 | Cinema sulle copertine | copertine pregiate, le altre qualità 3 economica (MAGI-2) | qualità 3 |
| 3 | Qualità piena | tutte qualità 3, la strada che pesa meno | qualità 3 |
| 4 | Equilibrio alto | copertine pregiate, le altre qualità 2 | qualità 3 |
| 5 | Equilibrio | copertine qualità 3 economica, le altre qualità 2 | qualità 3 |
| 6 | Mezze clip | metà qualità 3, l'altra metà diventa immagini animate gratis al montaggio | qualità 3 |
| 7 | Risparmio | tutte qualità 2 | qualità 2 |
| 8 | Mezze clip risparmio | metà qualità 2, il resto immagini animate al montaggio | qualità 2 |
| 9 | Solo immagini | nessuna clip: un'immagine per ogni clip, animata al montaggio | qualità 3 |

**Ogni pacchetto si mostra su tutti i connettori e strumenti**, non su uno solo:
- **clip** su Higgsfield (Grok, MAGI-2, Seedance), HeyGen account 1 (Seedance, happywan-prime), Heygen 2
  (happywan-prime), ElevenLabs (LTX, Seedance), più l'API Seedance di Higgsfield quando serve;
- **immagini** su Higgsfield, HeyGen account 1, Heygen 2, ElevenLabs, ChatGPT (OpenAI, in dollari);
- **voce** su tutte e tre le strade eleven_v4: ElevenLabs diretto, HeyGen passante con la chiave API, Higgsfield
  (voci clonate «Achille-1» e «Luca»);
- **avatar** su HeyGen account 1 (connettore o chiave API) e Heygen 2.

Per ogni riga: **costo nella valuta di ogni piattaforma** (i crediti non si sommano tra piattaforme diverse), percentuale
del saldo, e i segni: `*` scende a qualità 2 dove lo strumento non ha la 3, `$` una parte in dollari, `!` saldo
insufficiente. I costi di ElevenLabs si danno anche in dollari (1.000 crediti ≈ 0,165 $).
Si dice quali numeri sono **misurati** e quali **stimati**, come scritto nel listino.

**Formato**: una tabella con i pacchetti in riga e i connettori delle clip in colonna; sotto, in due righe, le
alternative per immagini e voce. Poi **una raccomandazione** motivata (quale pacchetto e su quale connettore) e le
domande fisse. Per contenuti in più formati (reel e video lungo) una tabella per formato.

## 4. I limiti che non si superano

- **Mai sotto la qualità 2.** La qualità 1 serve solo per le bozze, se Achille le chiede.
- **Le qualità vengono dalle prove alla cieca di Achille**; finché non ha scelto, sono provvisorie e lo si dice.
- **Le sorgenti della voce non si mescolano** dentro la stessa serie o lo stesso corso, qualunque pacchetto si scelga.
- **Ogni funzione nuova** (una clonazione, un modello mai usato, un servizio a pagamento) si quota **prima** di
  spenderci: si legge il prezzo e lo si dice ad Achille. Il 13/12 una clonazione da 40 crediti è partita senza prezzo:
  errore da non ripetere.
- **Una generazione non riuscita non si rilancia da sola**: ci si ferma e si spiega, perché ogni tentativo costa.
- Il risparmio gratis vale per tutti i pacchetti: animare al montaggio ciò che non deve muoversi, tracce di voce
  lunghe, bozze solo se servono (`metodo/RISPARMIO.md` §2).

## 5. Dopo la scelta

- Ogni spesa reale si registra subito: `preventivo.py registra <via> <modello> <costo> <progetto> [nota]` →
  `progetti/strumenti/costi.csv`.
- Il costo si verifica sul saldo letto prima e dopo; se una voce del listino era stimata, si aggiorna con il dato
  misurato.
- A fine progetto si dice ad Achille quanto è costato davvero rispetto al preventivo scelto.
- **Al termine di ogni lavoro, sempre** (Achille, 13/12/2026: «al termine mi dirai sempre quanto ho speso e il saldo di
  ogni connettore»): si chiude il messaggio con quanto si è speso, connettore per connettore, e il saldo appena riletto
  di **ogni** connettore (Higgsfield connettore, Higgsfield API, HeyGen 1 connettore, HeyGen 1 chiave API, Heygen 2, ElevenLabs), anche di quelli
  non usati.
