# Technische documentatie — Alarm Keypad Rust

Deze documentatie vormt de functionele specificatie en het ontwikkelplan voor de Rust-port. Ze beschrijft zowel de vastgestelde C++-baseline als ontwerpvoorstellen die nog moeten worden geïmplementeerd en getest.

| Document | Onderwerp |
|---|---|
| [AGENTS.md](../AGENTS.md) | Werk- en veiligheidsafspraken voor AI en ontwikkelaars |
| [ROADMAP.md](../ROADMAP.md) | Fasering, gates en open beslissingen |
| [Baseline](baseline.md) | Bevindingen uit de bestaande C++-code |
| [Hardware](hardware.md) | Pinbezetting, keypadprofielen en periferie |
| [Architectuur](architecture.md) | Rust-modules, state machine en backendkeuze |
| [MQTT](mqtt-protocol.md) | Voorgesteld versieerbaar protocol en HA-integratie |
| [Homeyduino](homeyduino.md) | Bestaand wire protocol en compatibiliteit |
| [Beveiliging](security.md) | Dreigingsmodel en verplichte controles |
| [Migratie](migration.md) | Toolchain, data, flash, release en rollback |
| [Testplan](testing.md) | Automatische, fysieke en end-to-end acceptatie |

Baseline: [commit 4ec2336](https://github.com/MacMannes/homey-alarm-keypad/commit/4ec23361192ada3f129271365286e781ea89209a), 10 mei 2025. De analyse is statisch; geen compile-, flash- of hardwaretests uitgevoerd. Bij conflict geldt de code als bewijs voor bestaand gedrag; de docs beschrijven het beoogde toekomstige gedrag. Productieconfiguratie, WiFi-credentials, entity-ID's en PIN's zijn niet opgenomen.
