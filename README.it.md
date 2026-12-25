# Pompa di calore Unical via Modbus

[English](README.md)

Come leggere e comandare una pompa di calore **Unical HP_OWER ONE R** via Modbus, con un esempio pronto per Home Assistant.

Progetto non ufficiale, non affiliato a Unical. L'uso è a tuo rischio. Provato su una HP_OWER ONE 120R; le altre taglie hanno lo stesso manuale ma non sono state provate.

## 1. Collegare

Servono un adattatore USB-RS485 e un cavo schermato a coppia intrecciata, al massimo 50 m. **Prima spegni la pompa di calore e scollegala dalla corrente.**

| Morsetto della pompa di calore | Adattatore |
| --- | --- |
| X-5.2 (R+) | A / D+ |
| X-5.1 (R-) | B / D- |
| X-4.1 (GNDR) | GND |

Non collegare X-12: porta i 12 V per il touch screen Unical. Se la macchina non risponde, scambia A e B. Fonte: [manuale di installazione][inst], p. 26.

## 2. Configurare

Questi parametri valgono per qualunque programma Modbus:

| Parametro | Valore |
| --- | --- |
| Protocollo | Modbus RTU |
| Seriale | 9600 baud, 8 bit di dati, parità pari, 1 bit di stop |
| Indirizzo | 1 |
| Lettura | funzione 3 (holding register) |
| Scrittura | funzione 6 o 16 |

I numeri dei registri si usano così come sono stampati, senza scarti. Sul bus ci può essere un solo master: Home Assistant **oppure** il touch screen Unical, non tutti e due. Fonte: [manuale di controllo][ctrl], p. 45.

## 3. Leggere

I registri più utili (tutti gli altri, spiegati, sono in [mapping.md](mapping.md)):

| Registro | Contenuto | Unità |
| --- | --- | --- |
| 200 | Stato: 0 stand-by, 2 caldo, 4 sanitario, 6 caldo + sanitario | |
| 400 / 401 | Acqua in ingresso / in uscita | °C x 10 |
| 405 | Acqua calda sanitaria | °C x 10 |
| 428 | Aria esterna | °C x 10 |
| 950-954 | Allarmi, un bit ciascuno | |

Una lettura vera, grezza e convertita:

| Registro | Grezzo | Valore |
| --- | --- | --- |
| 200 | 6 | caldo + sanitario |
| 405 | 290 | 29,0 °C |
| 406 | 3702 | 37,02 bar |
| 428 | -1 | -0,1 °C |

Ecco 40 minuti su una 120R vera, letti ogni 10 secondi: si usa acqua calda, il bollitore si riscalda, poi uno sbrinamento e un allarme di alta pressione. Nel grafico (in inglese) 400 e 401 sono l'acqua, 405 il bollitore, 406 l'alta pressione.

![Grafico dei registri 400, 401, 405 e 406 in 40 minuti, con uno sbrinamento e un allarme E001](images/readings.png)

**In Home Assistant:**

1. Copia [unical.yaml](unical.yaml) in `/config/packages/`.
2. In `configuration.yaml`:

   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```

3. In `secrets.yaml`, il percorso del tuo adattatore (Impostazioni > Sistema > Hardware):

   ```yaml
   unical_serial_port: /dev/serial/by-id/usb-...
   ```

4. Riavvia e confronta i valori con il display della macchina.

**Controlla ingresso e uscita dell'acqua.** In riscaldamento l'uscita deve essere più calda dell'ingresso. Sulla macchina provata era il contrario: se succede anche a te, scambia gli indirizzi 400 e 401.

## 4. Scrivere

Per cambiare il modo di funzionamento:

1. Leggi 7201 e riscrivilo con il bit 0 acceso: abilita i cambi da remoto.
2. Scrivi il modo in 7200: `0` stand-by, `2` caldo, `6` caldo + sanitario.
3. Leggi 200 finché mostra il modo nuovo.
4. Scrivi 7201 con il bit 0 spento. Finché è acceso, il tasto MODE del pannello non funziona.

**In Home Assistant:** copia anche [unical_write.yaml](unical_write.yaml), riavvia e lancia `script.unical_set_mode`. Se il tasto MODE smette di funzionare, per esempio dopo un riavvio a metà scrittura, lancia di nuovo lo script.

- Scrivi solo quando qualcosa deve cambiare: non si sa se le scritture consumano la memoria del controllore.
- Non scrivere mai valori che non sono nel manuale: avverte che possono dare funzionamenti inattesi.
- Lo stand-by ferma il riscaldamento. D'inverno attenzione al gelo.
- Secondo il manuale si possono scrivere anche i setpoint, ma qui **non è stato provato**: vedi [mapping.md](mapping.md#registri-che-si-scrivono).

## Contribuire

Hai provato un altro modello, verificato un registro o trovato un errore? **Apri una pull request**: fai un fork, modifica il file su un nuovo branch e proponi la modifica. Scrivi che modello hai, cosa hai provato e, per un registro nuovo, la pagina del manuale. Se preferisci, apri una issue. Per i problemi di sicurezza vedi [SECURITY.md](SECURITY.md).

## Riferimenti Unical

- [Pagina del prodotto HP_OWER ONE R][prod]
- [Manuale di controllo][ctrl] (PDF): registri Modbus nel capitolo 15, pp. 45-48; allarmi alle pp. 42-44
- [Manuale di installazione][inst] (PDF): morsetti e cavo
- [Dati tecnici][data] (PDF)

[Licenza MIT](LICENSE). Unical e HP_OWER sono marchi del rispettivo proprietario.

[prod]: https://www.unicalag.it/prodotti/pompe-di-calore-5509/pompe-di-calore-aria-acqua/4028/hp_ower-one-r
[ctrl]: https://www.unicalag.it/upload/blocchi/X4028allegatoMANUALE_UTENTE1-1X_00338956-manuale-controllo-hp_ower-one-r_ed5.pdf
[inst]: https://www.unicalag.it/upload/blocchi/X4028allegatoMANUALE_INSTALLAZIONE1-1X_00338957-manuale-install-hp-ower-one-r-7-ed.pdf
[data]: https://www.unicalag.it/upload/blocchi/X4028allegatoDATI_TECNICI1-1X_hp_ower-one-r_05-2025_it.pdf
