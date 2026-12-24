# Homeyduino — compatibiliteitscontract

Status: baseline geverifieerd in meegeleverde library; Rust-adapter nog niet gebouwd. Bron: [Homey.h](https://github.com/MacMannes/homey-alarm-keypad/blob/4ec2336/lib/homey/Homey.h), [Homey.cpp](https://github.com/MacMannes/homey-alarm-keypad/blob/4ec2336/lib/homey/Homey.cpp), [main.cpp](https://github.com/MacMannes/homey-alarm-keypad/blob/4ec2336/src/main.cpp).

## Protocolbaseline

| Veld | Bestaand |
|---|---|
| version | 1.0.2 |
| id | Alarm Keypad |
| type | homeyduino |
| class | remote |
| Discovery | UDP 46639, index response |
| Inkomende HTTP | TCP 46639 |
| Master | registreert IP en poort; initieel onbekend, default port 9999 |
| Transport | Plain HTTP; geen ingebouwde authenticatie |

Index-JSON bevat id, version, type, class, master en api-lijst met name/type; remote configuration-velden alleen wanneer ingeschakeld (niet voor bestaande applicatie). De bestaande library luistert naar UDP, retourneert index en ondersteunt HTTP index, masterregistratie en action/condition-dispatch. Gebruik een robuuste bounded HTTP-parser, correcte framing en JSON-escaping; geen letterlijke port van de legacy parser.

## Compatibiliteitsvereisten

| Registratie | Type | Argument / resultaat | Semantiek |
|---|---|---|---|
| Set Alarm State | act | numerieke legacy mode | huidige code applyState, kan triggeren; exacte Flow-benutting verifiëren |
| handleEufyStateChange | act | Eufy string (trim/lowercase) | update na waargenomen Eufy-stand, geen nieuwe trigger |
| Get Alarm State | con | numerieke resultaatcode | in nieuwe code uitsluitend verse bevestigde mode; fout indien onbekend (Flow-compatibiliteit verifiëren) |
| setAlarmToHome | trg | Boolean true | aanvraag HOME |
| setAlarmToAway | trg | Boolean true | aanvraag AWAY |
| setAlarmToSleep | trg | Boolean true | aanvraag SLEEP |
| setAlarmToAlert | trg | Boolean true | aanvraag ALERT |
| setAlarmToSchedule | trg | Boolean true | aanvraag SCHEDULE |
| getAlarmState | trg | null-type, legacy lege string | vraag actuele mode |
| state | cap | Number | legacy uitgaande capability-update; niet expliciet geregistreerd in setup |

Legacy modecodes 0/1/2/3/8/9 en Eufy strings uit hardware.md. Geen disarm-trigger toevoegen zonder besluit over compatibiliteit en Eufy-mapping. Behoud registratie/naam/argumenttype; test device pairing en bestaande Flow-kaarten op echte Homey. Compatibiliteit met een specifieke Homey-versie is nog niet aangetoond.

Index, endpoint en envelope-contract: reguliere responses volgens bestaande library met type `t` en value `r`; outgoing emit gebruikt type en argument in JSON. Legacy type-identifiers: String, Number, Boolean, null; act/con/cap/trg. Maak golden fixtures uit de baseline en capture in eigen test-LAN voordat wire protocol als gevalideerd wordt beschouwd.

## Veilige subset en afwijkingen

- Alleen de benodigde application endpoints, discovery, masterregistratie en uitgaande triggers. Geen remote GPIO/configuration, geen generieke raw event uitvoer of willekeurige callbacks.
- Modus alleen opt-in; netwerkrestricties voor vertrouwde Homey (firewall/VLAN en bronallowlist waar technisch mogelijk); geen toegang vanuit internet of gastnetwerk. IP-allowlist is geen cryptografische authenticatie.
- Masterregistratie alleen binnen expliciete pairing/configuratieperiode, aan geconfigureerde peer binden; verificatie of bestaande Homey hiermee kan pairen. Nooit willekeurige master accepteren. Geen automatische switch naar MQTT.
- Voor Set Alarm State valideren we de mode, maken we onderscheid tussen opdracht en status en voorkomen we trigger-lussen. Toetsen-PIN beschermen tegen remote omzeiling waar toepasselijk; beheer van bevoegdheden op Homey blijft noodzakelijk. Bestaande Flow-semantiek expliciet bespreken.
- Homeyduino heeft geen request-ID ingebouwd. Een valide, verse callback na een aanvraag kan alleen bevestigen dat Eufy de gevraagde mode meldt; geen bewezen oorzaak/gecorreleerde ACK. Bij afwijking of timeout: resync en fout, niet retryen. Bij reconnect geen cache als actuele mode vertrouwen.
- Geen succesgeluid op netwerk-TCP-succes alleen; state-update uit waargenomen Eufy-mode afleiden.

## Testen

1. Fixture-tests voor index, registratie, actions/conditions, emits, typed responses en foutpaden.
2. Onvolledige HTTP, verkeerde types, ongeldige mode, bovenlimiet payloads en garbage UDP veilig afhandelen.
3. Pairing en herstart Homey/keypad, DHCP-wijziging en resync in afgezonderd eigen testnetwerk.
4. Alle bestaande Flows vergelijken; Eufy-moduswijziging via Homey en externe app observeren.
5. Loss of connectivity, timeout, dubbele callback, stale/tegenstrijdige mode en triggerloops testen.
6. Eigenaar keurt eventuele incompatibiliteit goed voordat oude firmware vervangen wordt.

Referentie: [officiële Homeyduino-app](https://homey.app/nl-nl/app/com.athom.homeyduino/Homeyduino/).
