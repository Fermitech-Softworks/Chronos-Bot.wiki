# Response of endpoint
The response provided by the endpoint `https://corsi.unibo.it/magistrale/informatica/orario-lezioni/@@orario_reale_json?anno={year}&curricula={code}&start={yyyy-mm-dd}&end={yyyy-mm-dd}` is as it follows.
## Response Schema
* . : [Corso]

## Corso Schema
* CFU: int,
* cod_modulo: int,
* cod_sdoppiamento: int,
* docente: str,
* end: str (UTC datetime),
* extCode: str,
* note: str,
* periodo: str,
* start: str (UTC datetime),
* teledidattica: bool,
* teams: str,
* time: str,
* title: str,
* val_crediti: int,
* aule: list (Aule)

## Aula Schema
* des_edificio: str,
* des_indirizzo: str,
* des_piano: str,
* des_risorsa: str,
* des_ubicazione: str,
* raw: Raw

## Raw Schema
* abilitato: bool,
* attivo: bool,
* bloccato: bool,
* capienza: int,
* capienzaEffettiva: int,
* clienteId: str,
* codice: str,
* dataCreazione: str (UTC datetime),
* dataModifica: str (UTC datetime),
* descrizione: str,
* divisoreCapienza: int,
* edificioCodice: int,
* edificioId: str,
* extCode: str,
* mappaUrl: str,
* metriQuadri: float,
* numeroPostazioni: int,
* pianoId: string,
* tipoAulaId: str,
* tolleranza: int,
* unitaOrganizzativaId: str,
* utenteCreazioneId: str,
* utenteModificaId: str,
* _id: str,
* edificio: Edificio,
* piano: Piano,
* servizi: Servizi,
* tipoAula: TipoAula,

## Edificio Schema
* attivo: bool,
* bloccato: bool,
* cap: str,
* clienteId: str,
* codice: str,
* comune: str,
* dataCreazione: str (UTC datetime),
* dataModifica: str (UTC datetime),
* descrizione: str,
* extCode: str,
* metriQuadri: float,
* plesso: str,
* provincia: str,
* utenteCreazioneId: str,
* utenteModificaId: str,
* via: str,
* _id: str,
* geo: Geo

## Geo Schema
* lat: float
* lng: float

## Piano Schema
* codice: str,
* descrizione: str,

## Servizi Schema
* accessoDisabili: bool,
* audio: bool,
* aulaDiPregio: bool,
* aulaStudio: bool,
* banchiElettrificati: bool,
* climatizzazione: bool,
* conferenceCall: bool,
* didatticaADistanza: bool,
* documentCamera: bool,
* id: ???,
* lavagna: bool,
* lavagnaLuminosa: bool,
* lim: bool,
* maxiSchermo: bool,
* monitorTouch: bool,
* postazionePcDocente: bool,
* proiettore: bool,
* puntoRistoro: bool,
* rete: bool,
* webcam: bool,
* wifi: bool,

## TipoAula Schema
* codice: str,
* descrizione: str,