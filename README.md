# ospedale-soa-eda

Software didattico del libro tutorial su architetture SOA ed EDA: un piccolo ospedale inventato, che cresce capitolo dopo capitolo.

_Teaching software for a tutorial book on SOA and event-driven architectures. Documentation is in Italian for now._

> [!WARNING]
> Questo software serve solo a imparare. Non usarlo con pazienti veri: non è un dispositivo medico e non è pensato per la produzione. Tutti i pazienti, i medici e i referti sono finti.

## A chi serve

A chi sviluppa affidandosi all'IA e vuole capire quali pezzi chiederle, e perché. Bastano quattro parole di dominio:

- **Paziente**: la persona che arriva in ospedale.
- **Reparto**: dove viene seguita.
- **Esame**: quello che il medico richiede.
- **Referto**: il risultato dell'esame, firmato da un medico.

## Come sarà fatto

```mermaid
flowchart LR
  SSO[SSO] -.accesso.-> ACC[Accettazione]
  SSO -.accesso.-> LAB[Laboratorio]
  ACC -->|REST| LAB
  LAB -->|SOAP| EXT[Laboratorio esterno simulato]
  LAB -->|referto pronto| K[(Kafka)]
  K --> NOT[Notifiche]
  K --> REP[Avviso al reparto]
  K --> TER[Consumer esterno]
```

| Cartella | Contenuto |
|---|---|
| [`apps/accettazione`](apps/accettazione) | App dipartimentale: pazienti e appuntamenti |
| [`apps/laboratorio`](apps/laboratorio) | App dipartimentale: esami e referti |
| [`integrazioni/laboratorio-esterno`](integrazioni/laboratorio-esterno) | Adattatore verso un vecchio sistema SOAP simulato |
| [`consumer`](consumer) | Programmi minimi che ascoltano gli eventi |
| [`infra`](infra) | Database, SSO e Kafka da avviare sul proprio computer |
| [`docs/capitoli`](docs/capitoli) | Materiale di ogni capitolo |

## Stato

Per ora c'è solo la struttura: il codice arriva con i capitoli. Ogni capitolo avrà il suo tag (`capitolo-01`, `capitolo-02`, ...), così puoi scaricare il codice esattamente a quel punto. Le scelte tecniche possono ancora cambiare.

## Licenza

[MIT](LICENSE).
