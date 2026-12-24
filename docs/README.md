# Technical documentation — Alarm Keypad Rust

This documentation provides the functional specification and development plan for the Rust port. It describes both the verified C++ baseline and design proposals that still need implementation and testing.

| Document | Subject |
|---|---|
| [AGENTS.md](../AGENTS.md) | Development and safety rules for AI agents and developers |
| [ROADMAP.md](../ROADMAP.md) | Phases, gates and open decisions |
| [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md) | License policy, third-party notices and pending audit |
| [Baseline](baseline.md) | Findings from the existing C++ code |
| [Hardware](hardware.md) | Pin assignments, keypad profiles and peripherals |
| [Architecture](architecture.md) | Rust modules, state machine and backend selection |
| [MQTT](mqtt-protocol.md) | Proposed versioned protocol and HA integration |
| [Homeyduino](homeyduino.md) | Existing wire protocol and compatibility |
| [Security](security.md) | Threat model and mandatory controls |
| [Migration](migration.md) | Toolchain, data, flash, release and rollback |
| [Test plan](testing.md) | Automated, physical and end-to-end acceptance tests |

Baseline: [commit 4ec2336](https://github.com/MacMannes/homey-alarm-keypad/commit/4ec23361192ada3f129271365286e781ea89209a), 10 May 2025. Static analysis only; no compilation, flashing or hardware tests performed. In a conflict, the code is evidence of existing behavior; these docs describe intended future behavior. Production configuration, WiFi credentials, entity IDs and PINs are not included.
