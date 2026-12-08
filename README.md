# Allarme animato per Home Assistant 🛡️

Card per [Alarmo](https://github.com/nielsfaber/alarmo) con uno scudo animato e tutti i sensori di porte e finestre sotto controllo.

- **Disinserito:** scudo verde, tutto tranquillo
- **In attivazione:** il radar gira veloce in ambra mentre hai il tempo per uscire
- **Inserito:** un fascio azzurro gira intorno allo scudo come un radar
- **Allarme:** l'anello pulsa di rosso e il sensore aperto lampeggia

Ogni porta e finestra ha la sua icona (porta, finestra, box) ed è verde quando è chiusa e ambra quando è aperta. In alto c'è il riepilogo: "Tutto chiuso" oppure "2 aperte".

## Cosa serve
- [button-card](https://github.com/custom-cards/button-card) installata da HACS
- [Alarmo](https://github.com/nielsfaber/alarmo) installato e configurato
- I sensori di apertura di porte e finestre (`binary_sensor.*`)

Non servono script né helper: Alarmo è locale e risponde subito.

## Installazione
1. Apri `allarme-animato.yaml` e copia tutto.
2. In Home Assistant: **Modifica dashboard → Aggiungi card → Manuale**, poi incolla.
3. Modifica la lista `entita` in cima al file (vedi sotto).

## Configurare i sensori
In cima alla card c'è una lista, l'**unica parte da modificare**:

```yaml
variables:
  entita: &entita
    - alarm_control_panel.alarmo        # la centrale Alarmo (sempre per prima)
    - binary_sensor.porta_ingresso      # poi i tuoi sensori, quanti vuoi
    - binary_sensor.porta_finestra_salotto
    - binary_sensor.finestra_cucina
```

- **Il primo elemento** è la centrale Alarmo. `alarm_control_panel.alarmo` è l'ID predefinito: cambialo solo se il tuo è diverso.
- **Gli altri** sono i sensori di porte e finestre. Aggiungine o toglierne quanti vuoi: la griglia si adatta da sola e la card si aggiorna appena uno cambia.
- Anche nei **pulsanti in fondo** compare `alarm_control_panel.alarmo`: se l'hai cambiato sopra, cambialo anche lì con **Trova e sostituisci**.

I nomi sotto le icone vengono presi dal nome del sensore in Home Assistant, togliendo parole come "Sensore" o "Contact". L'icona (porta, finestra o box) dipende dalla classe del sensore (`door`, `window`, `garage_door`).

## Come si usa
- **Tocco sulla card:** apre il pannello di Alarmo
- **Fuori casa / Notte:** inserisce l'allarme nella modalità scelta
- **Disinserisci:** apre il tastierino di Alarmo, dove inserisci il codice. Il codice non viene mai scritto nella card, per sicurezza.

## Problemi comuni
- **"Alarmo non trovato":** l'ID della centrale non è `alarm_control_panel.alarmo`. Trovi quello giusto in Strumenti per sviluppatori → Stati, cercando "alarm".
- **Un sensore mostra "Non disponibile":** l'ID nella lista è sbagliato oppure il sensore è offline.
- **Fuori casa / Notte non fanno niente:** in Alarmo controlla che la modalità sia attiva e che l'inserimento non richieda il codice. Se lo richiede, usa il tocco sulla card e inserisci da lì.
