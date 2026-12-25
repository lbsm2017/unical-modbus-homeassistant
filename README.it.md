# Unical HP_OWER ONE R in Home Assistant via Modbus

[English](README.md)

Leggi una pompa di calore Unical HP_OWER ONE R da Home Assistant e, se vuoi, cambiane il modo di funzionamento, con un cavo RS485 locale. Niente cloud e niente gateway: sono pacchetti YAML per l'[integrazione Modbus](https://www.home-assistant.io/integrations/modbus/) già presente in Home Assistant.

**Progetto non ufficiale, non affiliato a Unical né approvato da Unical.** L'uso è a tuo rischio: collegarsi a una pompa di calore e scriverci dentro può influire sul funzionamento e sulla garanzia.

## Cosa contiene

| Pacchetto | Cosa fa |
| --- | --- |
| [`unical_modbus.yaml`](packages/unical_modbus.yaml) | Temperature di acqua, sanitario, esterna e circuito frigorifero, pressioni, velocità di ventilatore e circolatore, ore del compressore, stato |
| [`unical_status.yaml`](packages/unical_status.yaml) | Modo di funzionamento in testo, codici di allarme (`E001`, `E006`...), sbrinamento, ciclo antilegionella |
| [`unical_mode.yaml`](packages/unical_mode.yaml) | Facoltativo, **scrive** sulla pompa di calore: `select.unical_mode` con Standby, Heating, Heating + DHW (stand-by, caldo, caldo + sanitario) |

I primi due leggono soltanto. I nomi delle entità sono in inglese.

## Compatibilità

| Modello | Stato |
| --- | --- |
| HP_OWER ONE 120R (monofase) | Registri e cambio di modo provati su una macchina vera |
| Altre taglie HP_OWER ONE R | Non provate. Il manuale di controllo è lo stesso, quindi dovrebbero funzionare |
| MAXA i-32V5 | Non provata. Una [configurazione condivisa da altri utenti](https://community.home-assistant.io/t/modbus-heatpump-issue-configuration-esphome/650658) mostra la stessa mappa di registri |

Questi pacchetti sono la versione ripulita e rinominata di una configurazione in funzione su quella 120R. I file rinominati superano il controllo di configurazione di Home Assistant, ma non sono stati provati direttamente sulla macchina.

Se provi un altro modello, apri una issue e scrivi cosa funziona.

## Installazione

1. Collega un adattatore USB-RS485 alla pompa di calore: vedi [Wiring](docs/wiring.md) (in inglese).
2. Trova il percorso stabile dell'adattatore in Impostazioni > Sistema > Hardware > Tutto l'hardware. Comincia con `/dev/serial/by-id/`. Scrivilo in `secrets.yaml`:

   ```yaml
   unical_serial_port: /dev/serial/by-id/usb-...
   ```

3. Copia `unical_modbus.yaml` e `unical_status.yaml` in `/config/packages/` e abilita i pacchetti in `configuration.yaml`:

   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```

4. Controlla la configurazione, riavvia Home Assistant e confronta i valori con il display della macchina.
5. Solo quando le letture sono giuste, e solo se vuoi cambiare modo da Home Assistant, copia anche `unical_mode.yaml` e riavvia.

## Prima controlla ingresso e uscita dell'acqua

Secondo il manuale il registro 400 è l'ingresso dell'acqua e il 401 l'uscita, e i sensori usano questi nomi. Sulla 120R provata **si comportano al contrario**: quando il compressore scalda, il 400 è più caldo del 401. La causa non è nota; può dipendere da quella singola installazione.

Per controllare la tua: con il compressore in marcia in riscaldamento l'uscita (`water_outlet`) deve essere più calda dell'ingresso (`water_inlet`). Se non lo è, scambia i due valori `address` in `unical_modbus.yaml`. Le due letture valgono solo con il circolatore interno in marcia.

## Cambiare modo

`select.unical_mode` chiama `script.unical_set_mode`. Lo script accetta solo 0, 2 e 6, aspetta la conferma dal registro 200 e alla fine lascia utilizzabile il tasto MODE del pannello.

- Il comando di scrittura Modbus di Home Assistant non segnala gli errori a chi lo chiama. Fidati dello stato riletto, non del comando.
- Non si sa se le scritture finiscono nella memoria permanente del controllore. Non scrivere a ripetizione: scrivi solo quando il modo deve cambiare.
- Evita di cambiare modo con `binary_sensor.unical_defrost` acceso.
- Lo stand-by spegne il riscaldamento. D'inverno non usarlo senza sapere come il tuo impianto è protetto dal gelo.

## Cosa manca, di proposito

Setpoint, raffrescamento, solo sanitario, sbrinamento forzato, sfiato e ciclo antilegionella sono documentati in [Registers](docs/registers.md) ma non hanno un'entità, perché la loro scrittura non è stata provata su una macchina vera.

## Documentazione

- [Registers](docs/registers.md): la mappa completa, con ciò che è stato provato
- [Alarms](docs/alarms.md): codici e bit
- [Wiring](docs/wiring.md): morsetti, cavo, parametri seriali
- [Manuale di controllo Unical](https://www.unicalag.it/upload/blocchi/X4028allegatoMANUALE_UTENTE1-1X_00338956-manuale-controllo-hp_ower-one-r_ed5.pdf) (PDF): la fonte della mappa, capitolo 15

## Licenza

[MIT](LICENSE). Unical, HP_OWER e MAXA sono marchi dei rispettivi proprietari, citati solo per identificare i prodotti.
