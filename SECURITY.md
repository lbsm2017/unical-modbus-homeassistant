# Security

[Italiano](#sicurezza)

**Report a vulnerability** privately: Security tab > *Report a vulnerability*. Please do not open a public issue for it. Only the latest version is maintained, on a best-effort basis.

**Using this safely**

- Modbus has no password and no encryption: anyone who can reach the bus can command the heat pump. Never expose a Modbus TCP gateway or Home Assistant's port directly to the internet.
- `unical.yaml` only reads. Install `unical_write.yaml` only if you need it.
- Never share your `secrets.yaml`, and remove serial numbers and addresses from logs before posting them.

This project does not replace the safety devices of the heat pump. For a fault or a gas or electrical hazard, contact Unical or a qualified technician.

## Sicurezza

**Segnala una vulnerabilità** in privato: scheda Security > *Report a vulnerability*. Non aprire una issue pubblica. Si mantiene solo l'ultima versione, nei limiti del tempo disponibile.

**Per un uso sicuro**

- Il Modbus non ha password né cifratura: chi raggiunge il bus può comandare la pompa di calore. Non esporre mai su internet un gateway Modbus TCP o la porta di Home Assistant.
- `unical.yaml` legge soltanto. Installa `unical_write.yaml` solo se ti serve.
- Non condividere `secrets.yaml` e togli matricole e indirizzi dai log prima di pubblicarli.

Questo progetto non sostituisce le protezioni della pompa di calore. Per un guasto, o un pericolo di gas o elettrico, chiama Unical o un tecnico qualificato.
