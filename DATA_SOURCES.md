# Fonti dati e metodologia — Football Edge 1.11.0

## Fonti

### open-matchday — dati stagionali correnti

Repository: https://github.com/oladeeayo/open-matchday

Football Edge consulta i file CSV pubblici per competizione e stagione:
- `fixtures_<stagione>.csv`: calendario;
- `results_<stagione>.csv`: risultati e statistiche di squadra (quando pubblicate);
- `odds_*.csv`: quote prepartita dei mercati di squadra coperti dal dataset;
- `players_<stagione>.csv`: statistiche individuali per partita, quando disponibili;
- `goals_<stagione>.csv`: eventi dei gol, marcatori e assist quando disponibili.

I file sono scaricati direttamente dal client e conservati nella cache dati locale già usata dall'app. La disponibilità varia per competizione e stagione. I dati non sono live e possono arrivare in ritardo o contenere campi vuoti.

**Condizioni d'uso:** il progetto open-matchday dichiara un utilizzo personale/non commerciale e richiama le condizioni dei fornitori originari dei dati. La presenza dei CSV su GitHub non equivale a una licenza generale che autorizza la redistribuzione in qualsiasi applicazione. Prima di pubblicare o distribuire Football Edge a terzi, soprattutto per usi commerciali, verificare i termini aggiornati e ottenere le autorizzazioni eventualmente necessarie dai titolari dei dati. Attribuire sempre la fonte a open-matchday e ai fornitori richiesti dai rispettivi termini.

### openplay — archivio storico per futura validazione

Repository: https://github.com/lmmaster/openplay

Il progetto pubblica dati storici di partite ed eventi con licenza CC BY 4.0, da attribuire come **openplay (Noah Bair)**. Il dataset verificato arriva alla stagione 2025/26 e non sostituisce la fonte della stagione corrente. In questa versione è documentato come possibile fonte per successive attività di backtesting e calibrazione; non viene interrogato dall'app durante l'analisi ordinaria.

Licenza: https://creativecommons.org/licenses/by/4.0/

## Mercati e modello

### Mercati di squadra

Il modello usa gli ultimi risultati disponibili prima della data della partita, distinguendo casa e trasferta. Quando i campi xG di squadra sono disponibili in un numero sufficiente di incontri, li combina con i gol osservati; in caso contrario usa i gol effettivi. I campi vuoti non vengono interpretati come zero.

Le distribuzioni di Poisson sono normalizzate conservando la probabilità residua nella coda della distribuzione. Per i cartellini vengono mantenute distinte:
- cartellini totali (con le limitazioni dei campi disponibili);
- cartellini gialli, usati nel nuovo mercato Over/Under 6,5 (almeno 7 gialli).

Il conteggio per la soglia 6,5 gialli non somma i cartellini rossi.

### Mercati individuali

Quando il file individuale è disponibile, l'app stima:
- almeno un gol;
- almeno un tiro in porta;
- almeno un cartellino giallo per il calciatore.

Il tasso per 90 minuti viene corretto verso una media di ruolo/campionato per ridurre l'instabilità di campioni piccoli. I minuti attesi sono stimati da minuti recenti e frequenza di titolarità. Per la probabilità di gol si applica inoltre una correzione limitata basata sui gol concessi dall'avversaria.

Le probabilità sono stime del modello, non quote bookmaker. La fonte stagionale non fornisce xG individuali in modo affidabile in questi file: l'app non li inventa. Non sono disponibili quote gratuite e verificate per i player props in questa integrazione; i relativi prezzi non vengono simulati né presentati come reali. Non essendoci una formazione ufficiale integrata, i minuti previsti non sono una conferma di titolarità.

Le etichette di campione (limitato/medio/ampio) descrivono soltanto la quantità di dati osservati; non sono una certificazione di accuratezza. Le stime non sono garanzie e non devono essere interpretate come suggerimenti certi di vincita.

## Limiti e responsabilità

- I dati sono prepartita/storici, non live.
- Campi mancanti e copertura diversa tra competizioni possono ridurre o impedire le stime.
- Il modello non è ancora una calibrazione indipendente pubblicata: occorre effettuare backtesting fuori campione prima di attribuirgli prestazioni predittive.
- Nessuna scommessa viene piazzata automaticamente.
- Verificare sempre la quota e le condizioni presso il bookmaker; una quota d'archivio non è un prezzo attualmente disponibile.
- Il gioco comporta il rischio di perdere denaro. Usare l'app solo a fini informativi e con responsabilità.
