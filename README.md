# altiboks_UDM

Oppskrift for å koble en UniFi Dream Machine Pro (UDM Pro) direkte mot Altibox fiber, med IPv4 og IPv6 (dual-stack).

> Sist gjennomgått: desember 2026. Menynavnene er fra UniFi Network 9.x/10.x. Skjermbildene er eldre (2023/2024), så det du ser kan avvike noe, men innstillingene er de samme.

## Innhold

- [Kort oppsummert](#kort-oppsummert)
- [Forutsetninger](#forutsetninger)
- [1. Internett (WAN) – IPv4 og VLAN](#1-internett-wan--ipv4-og-vlan)
- [2. Internett (WAN) – IPv6](#2-internett-wan--ipv6)
- [3. Lokale nettverk – IPv6](#3-lokale-nettverk--ipv6)
- [4. DNS](#4-dns)
- [5. Brannmur](#5-brannmur)
- [Kloning av MAC-adresse](#kloning-av-mac-adresse)
- [Feilsøking](#feilsøking)
- [IPTV](#iptv)
- [Kilder](#kilder)

## Kort oppsummert

| Innstilling | Verdi |
|---|---|
| VLAN ID (WAN) | **102** |
| IPv4 | DHCP |
| IPv6 (WAN) | DHCPv6 |
| Prefix Delegation Size | **56** |
| IPv6 på lokale nett | Prefix Delegation, én Prefix ID per nett |
| Router Advertisement | På (SLAAC) |

Altibox gir én offentlig IPv4-adresse via DHCP og et /56 IPv6-prefiks via DHCPv6-PD. Et /56 gir 256 /64-nett, så du har nok til et eget IPv6-nett for hvert VLAN.

## Forutsetninger

- Oppskriften gjelder kun **internett**, ikke TV eller telefoni (se [IPTV](#iptv)).
- Den forutsetter at UDM-en er koblet **direkte på fiberlinjen**, altså på mediekonverteren eller fiberterminalen, uten Altibox' hjemmesentral som ruter imellom. Det er da UDM-en selv som må tagge trafikken med VLAN 102.
- Hvis du i stedet beholder hjemmesentralen og setter den i **bromodus** (gjøres på altibox.no under *Mitt hjemmenett*), er det hjemmesentralen som håndterer VLAN. Da skal VLAN-feltet i UDM normalt stå av. Merk at en ny hjemmesentral arver bromodus fra den forrige.
- Har du TV eller telefoni fra Altibox, må du tenke deg om før du fjerner hjemmesentralen. Disse tjenestene går på egne VLAN og konfigureres ikke av denne oppskriften.

## 1. Internett (WAN) – IPv4 og VLAN

**Settings → Internet → velg WAN-porten (f.eks. «Altibox»)**

| Felt | Verdi |
|---|---|
| Advanced | Manual |
| VLAN ID | ☑ **102** |
| QoS Tag | None |
| IPv4 Connection | DHCP |
| MAC Address Clone | Normalt av (se [Kloning av MAC-adresse](#kloning-av-mac-adresse)) |
| Smart Queues | Av ved gigabit og raskere (koster mye CPU og er sjelden nødvendig på fiber) |
| Expected ISP Speeds | Valgfritt; brukes bare til statistikk og visning |

![Internett-innstillinger](https://github.com/fborch/altiboks_UDM/blob/main/2024-03-07%2012_52_15-UniFi%20Network%20-%20UDM-Pro%20%E2%80%94%20Mozilla%20Firefox.png)

![Generelle nettverksinnstillinger (2023)](https://github.com/fborch/altiboks_UDM/assets/14937023/7cfe0a22-e038-49ff-9b6e-8879377f8650)

## 2. Internett (WAN) – IPv6

**Settings → Internet → velg WAN → IPv6 Configuration**

| Felt | Verdi |
|---|---|
| IPv6 Connection | **DHCPv6** |
| Prefix Delegation Size | **56** |

Prefix Delegation Size må stemme med det Altibox deler ut (/56). Hvis den er feil, får UDM-en ofte IPv6 selv, men klientene får ikke kontakt med internett over IPv6.

![Internettinnstillinger (2023)](https://github.com/fborch/altiboks_UDM/assets/14937023/af7c9c47-62b1-45db-bfdd-75c72f51b103)

## 3. Lokale nettverk – IPv6

**Settings → Networks → velg nettverk → IPv6**

Gjør dette for hvert nett/VLAN som skal ha IPv6:

| Felt | Verdi |
|---|---|
| IPv6 Interface Type | **Prefix Delegation** |
| IPv6 Prefix ID | Unik per nett: 0, 1, 2 … (maks 255 med /56) |
| Router Advertisement (RA) | På |
| Klientadresser | SLAAC |

Eksempel med prefikset `2001:db8:1234:ab00::/56` fra Altibox:

| Nett | Prefix ID | Får prefiks |
|---|---|---|
| Default (LAN) | 0 | `2001:db8:1234:ab00::/64` |
| IoT | 1 | `2001:db8:1234:ab01::/64` |
| Gjest | 2 | `2001:db8:1234:ab02::/64` |

Tips: Prefix ID skrives i heksadesimal i adressen. Prefix ID 10 blir altså `…:ab0a::/64`, ikke `…:ab10::/64`.

![Innstillinger på ditt nettverk (2023)](https://github.com/fborch/altiboks_UDM/assets/14937023/7e0461eb-6d1f-4048-8226-9af1041a67df)

Les mer om SLAAC: <https://www.networkacademy.io/ccna/ipv6/stateless-address-autoconfiguration-slaac>

## 4. DNS

Standardvalget **Auto** bruker Altibox sine DNS-servere, og det er et godt valg for de fleste. De ligger nært nettverksmessig og gir rask oppslagstid.

Vil du bruke egne DNS-servere, er disse gode alternativer:

| Leverandør | IPv4 | IPv6 |
|---|---|---|
| Cloudflare | 1.1.1.1, 1.0.0.1 | 2606:4700:4700::1111, 2606:4700:4700::1001 |
| Quad9 (blokkerer kjente skadelige domener) | 9.9.9.9, 149.112.112.112 | 2620:fe::fe, 2620:fe::9 |
| Google | 8.8.8.8, 8.8.4.4 | 2001:4860:4860::8888, 2001:4860:4860::8844 |

Husk å sette IPv6-DNS også. Ellers vil klientene fortsatt spørre Altibox over IPv6.

Har du AdGuard Home, Pi-hole eller lignende lokalt, setter du heller den som DNS-server i DHCP-innstillingene på hvert nett.

## 5. Brannmur

Med IPv6 får alle klienter offentlige, rutbare adresser. UniFi blokkerer innkommende IPv6-trafikk som ikke er svar på noe klienten selv har startet, så dette er trygt som standard.

- I UniFi Network 9.x og nyere styres brannmuren med **sonebaserte regler** (*Settings → Policy Table* / *Zones*). Regler kan settes for IPv4, IPv6 eller begge.
- Skal du åpne en tjeneste utad over IPv6, trengs en egen tillatelsesregel. Port forwarding gjelder bare IPv4.
- Ikke lag en generell «tillat alt inn» for IPv6.

## Kloning av MAC-adresse

Altibox knytter DHCP-leasen til MAC-adressen som sist var koblet til linjen. Har du tidligere hatt en annen ruter eller hjemmesentralen koblet direkte, kan det hende UDM-en ikke får IP-adresse med en gang.

Det finnes to løsninger:

1. **Vent eller start linjen på nytt.** Ta strømmen av mediekonverteren eller fiberterminalen i et par minutter. Ofte holder det.
2. **Klon MAC-adressen** til det forrige utstyret: *Settings → Internet → WAN → MAC Address Clone*. Kryss av og skriv inn MAC-adressen til den gamle WAN-porten.

Når alt fungerer, kan du med fordel slå av kloningen igjen og starte linjen på nytt, så UDM-en bruker sin egen MAC.

## Feilsøking

| Symptom | Sjekk |
|---|---|
| Ingen IPv4-adresse på WAN | Er VLAN 102 satt? Står hjemmesentralen i bromodus samtidig (da skal VLAN av)? Prøv å starte fiberterminalen på nytt eller klone MAC. |
| UDM har IPv6, men klientene ikke | Er Prefix Delegation Size 56? Er IPv6 Interface Type satt til *Prefix Delegation* på nettet? Er RA slått på? |
| Klienter har IPv6-adresse, men ingen trafikk | Ofte feil Prefix Delegation Size. Kontroller også at to nett ikke har samme Prefix ID. |
| IPv6 faller ut etter en stund | Sjekk at klientene ikke har statisk IPv6. Prøv å slå av og på IPv6 på WAN for å hente nytt prefiks. |

Test oppsettet på <https://test-ipv6.com>. Målet er 10/10. Det kan ta et par minutter etter endringer før IPv6 er oppe.

## IPTV

Denne oppskriften dekker ikke TV. Litt informasjon for den som vil prøve:

- Altibox leverer TV som multicast på et eget VLAN (ifølge brukere 101), og bruker et eget VLAN for administrasjon av hjemmesentral og telefoni (100). Dette er ikke offisielt dokumentert og kan endre seg.
- Nyere UniFi-versjoner har innebygd **IGMP Proxy** (*Settings → Networks → Multicast*). Tidligere måtte man installere `udm-iptv` manuelt.
- Det enkleste for de fleste er å beholde hjemmesentralen for TV og bare la UDM-en håndtere internett. Eventuelt kan du bruke Altibox' TV-app i stedet for dekoder.

## Kilder

- Ubiquiti: [Configuring IPv6 in UniFi](https://help.ui.com/hc/en-us/articles/36378535649687-Configuring-IPv6-in-UniFi)
- Ubiquiti: [UniFi Gateway – Static IPv6 and DHCPv6 Prefix Delegation](https://help.ui.com/hc/en-us/articles/115005868927)
- Ubiquiti: [UniFi Gateway – IGMP Proxy (IPTV)](https://help.ui.com/hc/en-us/articles/14957610078615-UniFi-Gateway-IGMP-Proxy-IPTV-)
- Martin Polden: [OpenBSD, dhcp6leased and Altibox](https://mpolden.no/blog/posts/2024-10-11-openbsd-dhcp6leased-and-altibox.html) – bekrefter VLAN 102 og DHCPv6-PD
- cavelab.dev: [Altibox IPv6 med EdgeRouter](https://www.cavelab.dev/posts/altibox-ipv6-ubnt-edgerouter/) – /56 via DHCPv6-PD
- diskusjon.no: [Ubiquiti Dream Machine Pro mot Altibox fiber](https://www.diskusjon.no/topic/1886075-ubiquiti-dream-machine-pro-mot-altibox-fiber/) – lang brukertråd med mye erfaring
- Altibox: [Hjelp til hjemmesentral](https://www.altibox.no/privat/kundeservice/hjelp-til-internett/hjemmesentral/vmg-2/)
