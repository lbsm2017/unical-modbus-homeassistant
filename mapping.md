# Mappa dei registri Modbus

[Torna al README](README.it.md)

Tutti i registri del capitolo 15 del [manuale di controllo Unical](https://www.unicalag.it/upload/blocchi/X4028allegatoMANUALE_UTENTE1-1X_00338956-manuale-controllo-hp_ower-one-r_ed5.pdf) (pp. 45-48), con una spiegazione in parole semplici.

## Come leggere le tabelle

- Sono tutti **holding register**: si leggono con la funzione 3, si scrivono con la 6 o la 16.
- **Scala**: per quanto si moltiplica il numero letto. Esempio: il registro 405 dà 290, scala 0,1, quindi 29,0 °C.
- Le temperature hanno il segno (`int16`): sotto zero, un programma che le legge senza segno mostra numeri come 65535 al posto di -0,1 °C.
- **R** si legge, **W** si scrive, **R/W** tutti e due.
- **Provato**: «sì» vuol dire letto, o scritto, su una HP_OWER ONE 120R vera. «No» vuol dire che la fonte è solo il manuale.

## Stato della macchina

| Registro | Nome | Cosa vuol dire | Scala | R/W | Provato |
| --- | --- | --- | --- | --- | --- |
| 200 | Stato attuale | Cosa sta facendo la macchina: vedi i valori sotto |  | R | sì |
| 242 | Setpoint attuale | Temperatura che la macchina vuole raggiungere adesso | 0,1 °C | R | sì |
| 247 | Temperatura di riferimento | Temperatura su cui la macchina si regola adesso | 0,1 °C | R | sì |
| 7214 | Sbrinamento | Bit 13: richiesto. Bit 14: in corso | bit | R | sì |
| 7216 | Antilegionella | Bit 5: ciclo in corso. Bit 6: ciclo fallito o interrotto | bit | R | sì |
| 7217 | Setpoint in uso | Bit 0: 0 = setpoint primari, 1 = secondari | bit | R | sì |

## Valori dello stato (200) e del modo (7200)

Il valore 3 non esiste.

| Valore | Modo | Provato |
| --- | --- | --- |
| 0 | Stand-by | sì |
| 1 | Raffrescamento | no |
| 2 | Riscaldamento | sì |
| 4 | Solo acqua calda sanitaria | no |
| 5 | Raffrescamento + sanitario | no |
| 6 | Riscaldamento + sanitario | sì |

## Temperature

| Registro | Nome | Cosa vuol dire | Scala | R/W | Provato |
| --- | --- | --- | --- | --- | --- |
| 400 | Ingresso acqua | Acqua che torna dall'impianto. [Da controllare](README.it.md#3-leggere): sulla macchina provata misura l'uscita | 0,1 °C | R | sì |
| 401 | Uscita acqua | Acqua che va all'impianto. Da controllare: sulla macchina provata misura l'ingresso | 0,1 °C | R | sì |
| 405 | Acqua calda sanitaria | Sonda del bollitore | 0,1 °C | R | sì |
| 428 | Aria esterna | Sonda sull'unità esterna. A ventilatore fermo può segnare qualche grado in più | 0,1 °C | R | sì |
| 422 | Aspirazione compressori | Gas che entra nel compressore | 0,1 °C | R | sì |
| 433 | Scarico compressore 1 | Gas caldo che esce dal compressore | 0,1 °C | R | sì |
| 253 | Evaporazione | Temperatura del gas nella parte fredda del circuito | 0,1 °C | R | sì |
| 254 | Condensazione | Temperatura del gas nella parte calda del circuito | 0,1 °C | R | sì |
| 440 | Remota impianto | Sonda aggiuntiva sull'impianto, se montata | 0,1 °C | R | no |
| 443 | Mandata miscelatrice | Acqua verso i pannelli radianti, se c'è la miscelatrice | 0,1 °C | R | no |
| 447 | Ricircolo preparatore ACS | Ricircolo del preparatore di acqua calda, se c'è | 0,1 °C | R | no |
| 437 | Collettore solare | Se c'è l'impianto solare | 0,1 °C | R | no |
| 438 | Accumulo solare | Se c'è l'impianto solare | 0,1 °C | R | no |

## Pressioni, velocità e ore

| Registro | Nome | Cosa vuol dire | Scala | R/W | Provato |
| --- | --- | --- | --- | --- | --- |
| 406 | Alta pressione | Pressione del gas nella parte calda del circuito | 0,01 bar | R | sì |
| 414 | Bassa pressione | Pressione del gas nella parte fredda del circuito | 0,01 bar | R | sì |
| 7000 | Ventilatore | Velocità del ventilatore | 0,1 % | R | sì |
| 7001 | Circolatore | Velocità della pompa dell'acqua interna | 0,1 % | R | sì |
| 305 | Ore compressore 1 | Ore di lavoro totali | 1 h | R | sì |

## Macchine con più compressori o due circuiti

Su una macchina con un solo compressore questi registri non servono.

| Registro | Nome | Cosa vuol dire | Scala | R/W | Provato |
| --- | --- | --- | --- | --- | --- |
| 307, 309 | Ore compressori 2 e 3 | Ore di lavoro | 1 h | R | no |
| 313, 315, 317 | Ore compressori 1, 2 e 3, circuito 2 | Ore di lavoro | 1 h | R | no |
| 434, 435 | Scarico compressori 2 e 3 | Gas caldo in uscita | 0,1 °C | R | no |
| 626, 627 | Evaporazione e condensazione, circuito 2 | Temperature del gas | 0,1 °C | R | no |
| 628 | Ventilatore, circuito 2 | Velocità | 0,1 % | R | no |
| 20406, 20414 | Alta e bassa pressione, circuito 2 | Pressioni del gas | 0,01 bar | R | no |
| 20422 | Aspirazione compressori, circuito 2 | Gas in ingresso | 0,1 °C | R | no |
| 20433, 20434, 20435 | Scarico compressori 1, 2 e 3, circuito 2 | Gas caldo in uscita | 0,1 °C | R | no |

## Dati della macchina

| Registro | Nome | Cosa vuol dire | Scala | R/W | Provato |
| --- | --- | --- | --- | --- | --- |
| 1 | Versione del firmware |  |  | R | no |
| 2 | Release del firmware |  |  | R | no |
| 3 | Sotto-release e giorno | Byte alto: sotto-release. Byte basso: giorno di creazione |  | R | no |
| 4 | Mese e anno | Byte alto: mese di creazione. Byte basso: anno |  | R | no |
| 80-97 | Matricola | Testo ASCII |  | R | no |
| 1135 | Indirizzo Modbus | Da 1 a 200. **Non scriverlo**: si perde il collegamento |  | R/W | no |

## Registri che si scrivono

Prima di scrivere va acceso il bit di abilitazione nel 7201. La procedura è nel [README](README.it.md#4-scrivere).

| Registro | Nome | Cosa vuol dire | Valori | Prima abilita | Scrittura provata |
| --- | --- | --- | --- | --- | --- |
| 7200 | Modo richiesto | Stessi valori del 200. Il modo vero si rilegge nel 200, non qui | 0, 1, 2, 4, 5, 6 | 7201 bit 0 | solo 0, 2 e 6 |
| 7201 | Abilitazioni | Dice cosa si può comandare da remoto: bit sotto | bit |  | solo il bit 0 |
| 7202 | Comandi | Comandi singoli: bit sotto | bit | vedi sotto | no |
| 7203 | Setpoint raffrescamento | Temperatura dell'acqua in freddo | 5,0-23,0 °C | 7201 bit 1 | no |
| 7204 | Setpoint riscaldamento | Temperatura dell'acqua in caldo | 25,0-55,0 °C | 7201 bit 1 | no |
| 7205 | Setpoint sanitario | Temperatura del bollitore | 25,0-55,0 °C | 7201 bit 1 | no |
| 7206 | Secondo setpoint raffrescamento | Vale con i setpoint secondari | 5,0-23,0 °C | 7201 bit 1 | no |
| 7207 | Secondo setpoint riscaldamento | Vale con i setpoint secondari | 25,0-55,0 °C | 7201 bit 1 | no |
| 7208 | Setpoint preparatore ACS | Se c'è il preparatore di acqua calda | 0,0-80,0 °C | 7201 bit 1 | no |

I setpoint si scrivono in decimi di grado: 37,0 °C è 370. Con il bit 1 del 7201 spento si leggono a 0 e la macchina usa quelli del pannello. **Non si sa** cosa faccia la macchina se si accende quel bit mentre valgono ancora 0.

## Bit del 7201, abilitazioni

| Bit | Cosa abilita da remoto |
| --- | --- |
| 0 | Cambio del modo (7200) |
| 1 | Setpoint (7203-7208) |
| 2 | Scelta fra setpoint primari e secondari (7202 bit 0) |
| 3 | Chiamata ambiente (7202 bit 1) |
| 4 | Chiamata sanitaria (7202 bit 2) |
| 5 | Ciclo antilegionella (7202 bit 3) |

Con il bit 0 acceso il tasto MODE del pannello non risponde: va spento dopo ogni scrittura.

## Bit del 7202, comandi

Nessuno di questi è stato provato. Il bit 4 non è documentato.

| Bit | Comando | Condizione |
| --- | --- | --- |
| 0 | 0 = setpoint primari, 1 = secondari. Si rilegge nel 7217 | 7201 bit 2 |
| 1 | Forza la chiamata ambiente: la casa chiede calore o freddo | 7201 bit 3 |
| 2 | Forza la chiamata sanitaria: il bollitore chiede calore | 7201 bit 4 |
| 3 | Avvia il ciclo antilegionella. Deve restare a 1 per tutto il ciclo | 7201 bit 5 |
| 5 | Sfiato dell'aria dall'impianto | solo in stand-by |
| 6 | Blocca la chiamata sanitaria senza cambiare modo | 7201 bit 3 |
| 7 | Forza uno sbrinamento | solo in riscaldamento (2 o 6) |

## Allarmi

Un bit acceso vuol dire allarme attivo; tutti i registri a 0, nessun allarme. Si leggono soltanto: il manuale non indica un registro per azzerarli. Soglie e rimedi sono alle pp. 42-44 del manuale. Sulla macchina provata è stato visto solo E001; gli altri vengono dal manuale. I codici dei moduli e dei componenti 2 e 3 riguardano macchine più grandi o ampliate.

| Registro | Bit | Codice | Significato |
| --- | --- | --- | --- |
| 950 | 0 | E001 | Alta pressione |
| 950 | 1 | E002 | Bassa pressione |
| 950 | 2 | E003 | Protezione termica del compressore |
| 950 | 3 | E004 | Protezione termica del ventilatore |
| 950 | 4 | E005 | Antigelo: acqua troppo fredda |
| 950 | 5 | E006 | Manca il flusso d'acqua |
| 950 | 6 | E007 | Preparatore ACS troppo freddo |
| 950 | 7 | E008 | Limitazione del driver del compressore (nella tabella dei bit: mancata lubrificazione) |
| 950 | 8 | E009 | Scarico del compressore 1 troppo caldo |
| 950 | 9 | E010 | Collettore solare troppo caldo |
| 950 | 12 | E013 | Protezione termica del compressore 2 |
| 950 | 13 | E014 | Protezione termica del ventilatore 2 |
| 950 | 15 | E016 | Protezione termica della pompa |
| 951 | 1 | E018 | Acqua troppo calda |
| 951 | 2 | E019 | Scarico del compressore 2 troppo caldo |
| 951 | 3 | E020 | Trasduttori di pressione invertiti |
| 951 | 6 | E023 | Protezione termica del compressore 3 |
| 951 | 7 | E024 | Protezione termica del ventilatore 3 |
| 951 | 9 | E026 | Protezione termica della pompa 2 |
| 951 | 11 | E041 | Temperature incongruenti, o valvola a 4 vie |
| 951 | 12 | E042 | Scambio di calore insufficiente in sanitario |
| 951 | 13 | E050 | Accumulo sanitario troppo caldo |
| 951 | 14 | E101 | Modulo I/O 1 scollegato |
| 951 | 15 | E102 | Modulo I/O 2 scollegato |
| 952 | 0 | E611 | Guasto: sonda ingresso acqua |
| 952 | 1 | E621 | Guasto: sonda uscita acqua |
| 952 | 2 | E631 | Guasto: sonda aspirazione compressore |
| 952 | 3 | E641 | Guasto: sonda scarico compressore, o pressostato di alta |
| 952 | 4 | E651 | Guasto: sonda aria esterna |
| 952 | 5 | E661 | Guasto: sonda acqua calda sanitaria |
| 952 | 6 | E671 | Guasto: sonda remota impianto |
| 952 | 7 | E681 | Guasto: sonda 8 (senza nome nel manuale) |
| 952 | 8 | E691 | Guasto: trasduttore di bassa pressione |
| 952 | 9 | E701 | Guasto: trasduttore di alta pressione |
| 952 | 10 | E711 | Guasto: ingresso 0-10 V |
| 952 | 11 | E612 | Guasto: sonda ingresso acqua, modulo 1 |
| 952 | 12 | E622 | Guasto: sonda uscita acqua, modulo 1 |
| 952 | 13 | E632 | Guasto: sonda aspirazione compressore, modulo 1 |
| 952 | 14 | E642 | Guasto: sonda scarico compressore, modulo 1 |
| 952 | 15 | E652 | Guasto: sonda aria esterna, modulo 1 |
| 953 | 0 | E662 | Guasto: sonda acqua calda sanitaria, modulo 1 |
| 953 | 1 | E672 | Guasto: sonda remota impianto, modulo 1 |
| 953 | 2 | E682 | Guasto: sonda 8 (senza nome nel manuale), modulo 1 |
| 953 | 3 | E692 | Guasto: trasduttore di bassa pressione, modulo 1 |
| 953 | 4 | E702 | Guasto: trasduttore di alta pressione, modulo 1 |
| 953 | 5 | E712 | Guasto: ingresso 0-10 V, modulo 1 |
| 953 | 6 | E613 | Guasto: sonda ingresso acqua, modulo 2 |
| 953 | 7 | E623 | Guasto: sonda uscita acqua, modulo 2 |
| 953 | 8 | E633 | Guasto: sonda aspirazione compressore, modulo 2 |
| 953 | 9 | E643 | Guasto: sonda scarico compressore, modulo 2 |
| 953 | 10 | E653 | Guasto: sonda aria esterna, modulo 2 |
| 953 | 11 | E663 | Guasto: sonda acqua calda sanitaria, modulo 2 |
| 953 | 12 | E673 | Guasto: sonda remota impianto, modulo 2 |
| 953 | 13 | E683 | Guasto: sonda 8 (senza nome nel manuale), modulo 2 |
| 953 | 14 | E693 | Guasto: trasduttore di bassa pressione, modulo 2 |
| 953 | 15 | E703 | Guasto: trasduttore di alta pressione, modulo 2 |
| 954 | 0 | E713 | Guasto: ingresso 0-10 V, modulo 2 |
| 954 | 1 | E801 | Inverter 1: manca la comunicazione |
| 954 | 2 | E802 | Inverter 2: manca la comunicazione |
| 954 | 3 | E803 | Inverter 3: manca la comunicazione |
| 954 | 4 | E851 | Inverter 1: guasto hardware |
| 954 | 5 | E852 | Inverter 2: guasto hardware |
| 954 | 6 | E853 | Inverter 3: guasto hardware |
| 954 | 7 | E861 | Inverter 1: corrente troppo alta |
| 954 | 8 | E862 | Inverter 2: corrente troppo alta |
| 954 | 9 | E863 | Inverter 3: corrente troppo alta |
| 954 | 10 | E871 | Inverter 1: temperatura troppo alta |
| 954 | 11 | E872 | Inverter 2: temperatura troppo alta |
| 954 | 12 | E873 | Inverter 3: temperatura troppo alta |
| 954 | 13 | E881 | Inverter 1: tensione di alimentazione fuori limiti |

Alcuni codici si vedono solo sul display, perché il manuale non assegna loro un bit: `E00` (spenta dall'ingresso on/off remoto) e da `E891` a `E971` (inverter).

## Cosa non c'è

Il manuale non documenta registri per la frequenza del compressore, la potenza elettrica, l'energia consumata e i parametri dell'installatore (per esempio la curva climatica).
