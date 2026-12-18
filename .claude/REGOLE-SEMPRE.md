# Le regole di sempre (Achille)

Regola portatile, valida in qualunque progetto e ambiente. Copiata dal repository `aki1806-droid/Prove` il 13/12/2026:
lì stanno gli strumenti citati (`progetti/strumenti/…`) e la versione sempre aggiornata (`CLAUDE.md`, `metodo/`).

## 1. Le domande prima di cominciare

Prima di ogni video, immagine, clip o progetto si chiede ad Achille, insieme:
1. **voce**: quale delle tre strade (vedi §2);
2. **destinatari**: provinciale (AOUP Padova, ULSS 6 Euganea, ULSS 5 Polesana) o solo AOUP;
3. **HeyGen**: connettore account 1, chiave API (account 1) o «Heygen 2» (account 2), e con Heygen 2 quale avatar
   (regola completa in `HEYGEN-2.md`);
4. **strumento per immagini e per clip**, proponendo sempre tutte le opzioni con costi e tempi (§3);
5. **preventivo**: almeno otto pacchetti su tutti i connettori (§4 e `PREVENTIVO.md`);
6. **programmazione su Robin**: quando e su quali canali.

Non si sceglie da soli, nemmeno se una strada è già stata usata nel progetto. Una generazione non riuscita non si
rilancia da sola: ci si ferma e si spiega.

## 2. Voce: sempre eleven_v4, tre strade

| strada | come | voce di Achille |
|---|---|---|
| ElevenLabs diretto | `creative_generate_speech`, `eleven_v4` | `KerPEYZvLEWNATg4AARX` |
| HeyGen passante | `heygen_api.py voce` (chiave API, account 1) | `9b851842ce54449fb9ff501751ca0271` |
| Higgsfield | `generate_audio`, model `elevenlabs_v4`, `voice_type: element` | «Achille-1» `5ea65dbf-4833-47b1-9236-5ab7eb70452c` |
| Higgsfield, narratore | come sopra | «Luca» `fc6a1779-e2cb-4d6c-afe3-a68856a912be` |

- Mai il TTS proprio di HeyGen (`create_speech` dei connettori, heygen_voice, starfish, orca) né il Video Agent per la voce.
- Le sorgenti non si mescolano dentro la stessa serie o lo stesso corso.
- Higgsfield non dà i tempi delle parole: un pezzo per frase, o una trascrizione per tagli e sottotitoli.
- Nel parlato «OSS» si dice sempre «operatori socio sanitari».

## 3. Immagini e clip: si chiede sempre con quale strumento

**Immagini**: Higgsfield (`generate_image`), ElevenLabs (`creative_generate_image`), HeyGen account 1 (`create_image`),
Heygen 2 (`mcp__Heygen_2__create_image`), ChatGPT (API OpenAI `gpt-image-2.6-flare`: la chiave è un segreto di rete
per `api.openai.com`, all'SDK si passa `proxy-injected`; una sola richiesta, senza riprovare).

**Clip**: Higgsfield connettore (`generate_video`), Higgsfield API Seedance 2.5 (`progetti/higgsfield-seedance/main.py`,
chiave `HF_KEY`), ElevenLabs (`creative_generate_video`), HeyGen account 1 (`image_to_video`: code che possono durare ore),
Heygen 2 (`mcp__Heygen_2__image_to_video`).

## 4. Preventivo e spese

- Prima di ogni progetto si leggono i saldi veri e si presentano **almeno otto pacchetti** (Cinema, Cinema sulle
  copertine, Qualità piena, Equilibrio alto, Equilibrio, Mezze clip, Risparmio, Mezze clip risparmio, Solo immagini),
  ognuno su **tutti** i connettori, con costi nella valuta di ogni piattaforma e percentuale di saldo, poi una
  raccomandazione. Mai sotto la qualità 2. Ogni funzione nuova si quota prima di spendere.
- **Al termine di ogni lavoro** si dice quanto si è speso per connettore e il saldo riletto di **ogni** connettore:
  Higgsfield connettore, Higgsfield API, HeyGen 1 connettore, HeyGen 1 chiave API, Heygen 2, ElevenLabs, anche quelli non usati.
  Higgsfield API: `hf_api_saldo.py` verifica la chiave; il saldo in dollari si legge solo su console.higgsfield.ai.
- Regola completa: `PREVENTIVO.md`.

## 5. AOUP e social

- Mail di contatto nei materiali AOUP: **cisl.fp@aopd.veneto.it**, con Achille 391 127 1018 e Giovanna Vullo 389 928 5301.
  `fp.padova.rovigo@cisl.it` solo per il provinciale e il piè di pagina con le sedi.
- Canali AOUP su Robin: YouTube 18260, TikTok 18053, Instagram 18045, Facebook **29022 e 18051** (sempre tutte e due).
- **Ogni post ha due commenti**: uno che invita agli altri social, uno nello stile del post. Facebook: due voci in
  `comments`; Instagram e YouTube: un solo commento con i due testi; TikTok e storie: niente commenti.

## 6. Altro

- I figli di Achille sono **due bambini maschi**, fratelli («il grande» e «il piccolo»), capelli corti; l'adulto è il papà.
  Ogni immagine si controlla prima di animarla.
- Script e testi di un progetto si committano e si pushano appena creati: il container può essere sostituito.
- I repository sono pubblici: nessuna chiave o segreto nei file, niente audio o video pesanti nel repository.

## 7. Gemini (API Google): dal 13/12/2026

Achille (13/12): Gemini si aggiunge tra le API. La chiave è un segreto di rete dell'ambiente «Aki 3» per
`generativelanguage.googleapis.com`: non si chiede, non si cerca nei file, la aggiunge il proxy.
- **Verificata il 13/12** sull'endpoint compatibile OpenAI (`/v1beta/openai/models`: risposta 200, 70 modelli).
- Il segreto è salvato con l'intestazione `Authorization` (Bearer), e l'endpoint nativo (`/v1beta/models/...`) risponde 401.
  Per usare i modelli d'immagine con l'API nativa l'intestazione va cambiata in `x-goog-api-key` nelle impostazioni
  dell'ambiente (Network secrets).
- **Immagini**: `gemini-3-pro-image` (Nano Banana Pro), `gemini-3.1-flash-image`, `gemini-3.1-flash-lite-image`,
  `gemini-2.5-flash-image`. Gemini entra nella domanda sullo strumento per le immagini, accanto alle altre cinque strade.
- **Clip**: con questa chiave non si vede nessun modello Veo, quindi per ora Gemini non fa clip.
- Ci sono anche voci TTS Gemini (non si usano: la voce resta eleven_v4) e la musica Lyria 3.
- Costo: si quota prima della prima immagine; ogni spesa si registra con `preventivo.py registra gemini ...`.

## 8. Clip: mai avanti e indietro (18/12/2026)

Nel montaggio le clip non vanno mai a ping-pong (avanti e poi al contrario): è fastidioso. Se la scena è più lunga della
clip: solo in avanti (fino a 1,5× più lenta), poi fermo sull'ultimo fotogramma con uno zoom lentissimo, o un'altra clip.
Il contrario solo quando è un effetto voluto e utile al racconto, dicendolo ad Achille.
