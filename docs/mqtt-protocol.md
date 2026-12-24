# MQTT / Home Assistant — protocolontwerp v1

Status: ontwerp, nog niet geïmplementeerd. Voorbeeld-ID's zijn fictief. Werkelijke HA-entity-ID's, Eufy-modi en leases worden na integratietest gekozen. Dit document definieert een eigen apparaatprotocol, niet het native MQTT alarm_control_panel-contract van Home Assistant.

## Rollen

ESP32 valideert PIN lokaal en vraagt een mode aan. HA-side bridge (bij voorkeur ingebouwde MQTT-integratie plus een voldoende betrouwbare automatisering/script; anders kleine bridge indien protocol niet betrouwbaar met YAML kan) vertaalt naar de echte Eufy-entiteit, observeert het apparaat en bevestigt. Eufy blijft gezaghebbend. Een succesvolle servicecall is niet voldoende; de state/entity moet aantoonbaar de werkelijk teruggelezen Eufy-status weergeven. Verifieer of de community-integratie optimistische statusupdates gebruikt. Kan dit niet betrouwbaar, dan blijft die mode onbeschikbaar.

## Topicnamespace

`alarm_keypad/<device_id>/`, met uniek, stabiel en URL/topic-veilig device_id (bijv. een niet-geheim, lokaal provisioned identifier). Geen persoonlijke namen of locatiegegevens. Producer/consumer en ACL per device.

| Suffix | Producer → consument | QoS | Retain |
|---|---|---:|---|
| availability | keypad → HA | 1 | ja (LWT offline) |
| backend/availability | HA bridge → keypad | 1 | ja (liveness lease, zie onder) |
| sync/request | keypad → HA bridge | 1 | nee |
| sync/response | HA bridge → keypad | 1 | nee |
| request | keypad → HA bridge | 1 | nee |
| result | HA bridge → keypad | 1 | nee |
| alarm/state | HA bridge → keypad | 1 | nee in v1; eventueel retain later uitsluitend als hint |
| diagnostics | keypad → HA | 0/1 | optioneel, geen geheimen |

ACL: keypad mag alleen eigen uitgaande topics en expliciet toegewezen Discovery-configtopics publiceren; alleen eigen inkomende topics lezen. HA bridge mag de omgekeerde set gebruiken; geen cross-device writes of unrestricted wildcards voor keypad. Geen PIN, wachtwoorden, certificaat-private keys of ruwe toetsdata in payloads.

## Sessies, versheid en replay

- TLS met brokernaam en geldig servercertificaat. Unieke credentials; geen fallback naar plain MQTT.
- Iedere nieuwe connect of actieve-backendwissel begint met een nieuw onvoorspelbaar session_id (CSPRNG). Start clean session zonder offline command queue; oude sessies ongeldig. Bridge biedt nieuwe handshake-ID en een begrensde lease na challenge/sync. Bridge weigert opdrachten uit andere of verlopen sessies.
- Een request heeft unieke request_id, huidige session_id en handshake token. Gebruik korte, overeengekomen validiteit en een vertrouwde, gesynchroniseerde klok voor bridge-side expiry (of bewezen equivalent met verse, eenmalige serverchallenge). Keypad gebruikt monotone deadline voor eigen response-timeout. Bij ongeldige tijd of handshake: geen alarmbediening.
- Bridge dedupliceert per device/session/request_id binnen geldigheidsvenster; een duplicaat mag nooit opnieuw een Eufy-actie starten. Zelfde ID met ander payload: afwijzen. QoS1 betekent at-least-once, geen exactly-once garantie.
- Bij timeout, disconnect of reboot: pending request wissen, niet opnieuw publiceren; bridge mag oude opdrachten niet alsnog uitvoeren. Een reeds uitgevoerde fysieke wijziging kan niet worden teruggedraaid door timeout; daarom opnieuw actuele status opvragen.
- `backend/availability` en eventueel retained status zijn hints, geen actuele zekerheid. Vereis een verse niet-retained sync/response en Eufy-reachability/lease. Heartbeat stopt bij onbereikbaarheid; keypad expireert op monotone timer. HA-LWT alone zegt niets over Eufy.

Concrete tijdwaarden worden afgestemd tijdens proof of concept; voorstel response-deadline 10 s, heartbeat 10 s, lease 30 s. Verifieer exit/entry-delay-gedrag en kies passende timeouts; geen command replay.

## Berichten (synthetische voorbeelden)

Sync-request:

```json
{"version":1,"session_id":"demo-session","request_id":"demo-sync"}
```

Sync-response met verse gezaghebbende observatie:

```json
{"version":1,"session_id":"demo-session","request_id":"demo-sync","handshake_id":"demo-lease","mode":"home","reachable":true,"observed_at":"2026-12-24T12:00:00Z","lease_seconds":30}
```

Mode request:

```json
{"version":1,"session_id":"demo-session","handshake_id":"demo-lease","request_id":"demo-request-01","action":"set_mode","mode":"away","expires_at":"2026-12-24T12:00:10Z"}
```

Resultaat na teruggelezen Eufy-status:

```json
{"version":1,"session_id":"demo-session","request_id":"demo-request-01","result":"confirmed","mode":"away","observed_at":"2026-12-24T12:00:03Z"}
```

`result`: confirmed / rejected / timeout / unavailable / conflict; niet-bevestigde resultaten mogen geen succesfeedback opleveren. `alarm/state` geeft externe en andere verse observaties met versie, sessie, mode, reachable en observed_at; bridge gebruikt monotone sequence binnen sessie om ordering te bewaken. Version 1 kent vaste allowlist van velden/waarden; begrens message size, strings, namespaces en JSON-nesting. Geen vrije payloads naar Eufy.

## Mapping

| Interne mode | Legacy Eufy string | HA-mapping |
|---|---|---|
| home | home | nog te verifiëren |
| away | away | nog te verifiëren |
| sleep | custom_1 | nog te verifiëren |
| alert | custom_2 | nog te verifiëren |
| schedule | schedule | nog te verifiëren |
| disarmed | disarmed | nog te verifiëren; code 9 niet actief in oude handler |

Geen fictieve entity-ID's of services vastleggen; Home en Disarmed gescheiden houden. Als mode niet ondersteund is: reject expliciet. De native Eufy alarm entity blijft primaire HA-alarmcentrale. Keypad mag diagnostische sensoren, beschikbaarheid, backend en laatst bevestigde mode als eigen apparaat aanbieden; vermijd dubbel alarm control panel.

## HA Discovery en beheer

Stabiele device identifiers en unieke entity unique_id's. Discovery via `homeassistant/<component>/<object_id>/config` (feitelijke prefix configureerbaar), herpubliceer op reconnect en HA birth (`homeassistant/status` standaard) of zorgvuldig retained config; LWT koppelen aan keypadavailability. Valideer diagnostic sensors, bereikbaarheid en state bij HA restart. HA UI en YAML concrete configuraties pas opleveren nadat Eufy entiteiten, broker, ondersteunde mode en secrets-provisioning vastgesteld zijn. Geen direct internetbereikbare broker.

Officiële referenties: [MQTT](https://www.home-assistant.io/integrations/mqtt/), [MQTT Alarm control panel](https://www.home-assistant.io/integrations/alarm_control_panel.mqtt/). Communitykandidaat: [ha-eufy-sdk](https://github.com/mega-yfue/ha-eufy-sdk); compatibiliteit met eigen HomeBase, bridge-versie en werkelijke status moet in testopstelling worden aangetoond.
