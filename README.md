
# MetalDetectorAudioMatcher (Kotlin)
App Android **offline** per:
- **Impara**: registra dal microfono, rileva superamento soglia (mV→dBFS), isola il segnale e salva in libreria.
- **Ascolta**: ascolto continuo, confronto **in tempo reale** con i campioni salvati (fingerprint spettrale + **cosine similarity**), mostra **nome file** e **%** di corrispondenza.
- **Settaggi**: soglia in mV, soglia corrispondenza (0–100%), **Elimina libreria**.

## Build
- Apri in **Android Studio** (Gira su Android 8.0+).
- Concedi permesso **microfono** al primo avvio.

## Note tecniche
- Cattura: `AudioRecord` 16 kHz, 16 bit, mono (MIC).
- Rilevazione: calcolo **RMS dBFS**, mappato da mV con stima conservativa (vedi `AppSettings.thresholdAsDbfs()`).
- Taglio automatico: `AudioProcessor.trimToActive()`.
- Salvataggio: WAV PCM16 + indice `index.json` nella cartella interna `files/library`.
- Matching: fingerprint spettrale medio con **FFT** (Hann, finestra 1024, hop 512) e **cosine similarity**, indipendente dall'ampiezza.
- Mutua esclusione: `RunState` impedisce che **Impara** e **Ascolta** funzionino contemporaneamente.

## Flusso "Impara"
1. Premi **Impara** → **Avvia**.
2. Al superamento soglia, registra e taglia automaticamente il campione utile.
3. Prompt per **nome file** → **Salva** oppure **Annulla** (torna alla home).
4. Per salvare un nuovo file, è **necessaria** una nuova registrazione.

## Flusso "Ascolta"
1. Premi **Ascolta** → **Avvia**.
2. La UI mostra in tempo reale il **miglior match** e la **%**. Se < soglia, mostra **Sconosciuto**.
3. Premi **Stop** per fermare.

## Limitazioni e consigli
- Il mapping tra mV e dBFS è indicativo (dipende dalla sensibilità del microfono/ingresso).
- Per ingressi cablati (USB-C → 3.5mm) assicurati che Android instradi l'audio sul microfono esterno.
- Per campioni molto brevi, registra almeno ~0.5–1.0 s per un fingerprint robusto.
