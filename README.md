# Eigene AdGuard-DNS-Blocklisten

Kuratierte Filterlisten im AdGuard-Syntax-Format (`||domain.tld^`) für **AdGuard Home** und kompatible DNS-Blocker.

## Enthaltene Listen
* **`blocklist_afd.txt`** – Offizielle und parteinahe Domains der AfD (Bund, Länder, Fraktionen, Umfeld)
* **`blocklist_axelspringer.txt`** – Bereinigte Axel-Springer-Liste (Basis-Idee: [autinerd/anti-axelspringer-hosts](https://github.com/autinerd/anti-axelspringer-hosts))
* **`blocklist_desinformation.txt`** – Bekannte deutschsprachige Desinformations-, Verschwörungs- und Pseudowissenschafts-Portale

## Hinweis & Selbstbestimmung
Dies sind meine **privaten Blocklisten**, die ich lediglich öffentlich teile. Die Nutzung erfolgt komplett **auf eigene Gefahr** – es gibt keinen Anspruch auf Vollständigkeit, Fehlerfreiheit oder Verfügbarkeit.

Wer sich darüber echauffiert, darf sich an ein Grundprinzip erinnern lassen: **Meinungs- und Informationsfreiheit bedeutet auch die Freiheit, im eigenen Heimnetz selbst zu entscheiden, was man liest, welche Datenflüsse man zulässt und was draußen bleibt.** Niemand wird gezwungen, diese Listen einzubinden – aber jeder hat das Recht, seinen eigenen DNS-Server so zu konfigurieren, wie er es für richtig hält.

## Einbindung in AdGuard Home
Einfach den jeweiligen `Raw`-Link der gewünschten `.txt`-Datei unter **Filter → DNS-Sperrlisten → Sperrliste hinzufügen → Benutzerdefinierte Liste hinzufügen** eintragen.
