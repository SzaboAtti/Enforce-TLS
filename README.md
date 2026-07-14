# Enforce-TLS
# PowerShell Script – TLS 1.2 Aktivierung für Windows Server

## Übersicht

Dieses PowerShell-Skript aktiviert und erzwingt die Verwendung von **TLS 1.2** auf Windows-Systemen.

Viele moderne Dienste und APIs (z. B. Microsoft 365, Azure, Exchange Online, REST-APIs, Webservices und Sicherheitslösungen) setzen heute TLS 1.2 oder höher voraus. Ältere Windows-Installationen oder Anwendungen verwenden teilweise noch veraltete Protokolle wie TLS 1.0 oder TLS 1.1, wodurch Verbindungsprobleme entstehen können.

Das Skript passt die notwendigen **.NET Framework**- und **Schannel**-Einstellungen in der Windows-Registry an, damit Anwendungen TLS 1.2 standardmäßig verwenden.

---

## Funktionen

Das Skript führt folgende Anpassungen durch:

* Aktiviert TLS 1.2 für .NET Framework 4.x
* Aktiviert die Verwendung systemeigener TLS-Versionen
* Aktiviert starke Kryptografiealgorithmen für .NET-Anwendungen
* Konfiguriert TLS 1.2 für Windows Schannel
* Aktiviert TLS 1.2 sowohl für Client- als auch Server-Komponenten
* Erstellt fehlende Registry-Pfade automatisch
* Überschreibt bestehende Werte mit sicheren Einstellungen

---

## Technischer Hintergrund

### .NET Framework Einstellungen

Das Skript setzt folgende Registry-Werte:

```
HKLM\SOFTWARE\Microsoft\.NETFramework\v4.0.30319
```

und

```
HKLM\SOFTWARE\WOW6432Node\Microsoft\.NETFramework\v4.0.30319
```

mit:

| Registry-Wert                | Bedeutung                                                                   |
| ---------------------------- | --------------------------------------------------------------------------- |
| SystemDefaultTlsVersions = 1 | Anwendungen verwenden die vom Betriebssystem bereitgestellten TLS-Versionen |
| SchUseStrongCrypto = 1       | Erzwingt moderne und sichere Kryptografieprotokolle                         |

Diese Einstellungen betreffen:

* .NET Framework Anwendungen
* PowerShell-basierte Anwendungen
* Drittanbieter-Software mit .NET-Abhängigkeit

---

### Windows Schannel Einstellungen

Das Skript aktiviert TLS 1.2 über den Windows-Kryptografieprovider:

```
HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2
```

Es werden folgende Bereiche konfiguriert:

```
Client
Server
```

mit:

```
Enabled = 1
DisabledByDefault = 0
```

Damit wird TLS 1.2:

* aktiviert
* nicht als Standard deaktiviert
* für eingehende und ausgehende Verbindungen verfügbar

---

# Voraussetzungen

## Unterstützte Betriebssysteme

Getestet und geeignet für:

* Windows Server 2012 R2
* Windows Server 2016
* Windows Server 2019
* Windows Server 2022
* Windows Server 2025
* Windows 10
* Windows 11

---

## Berechtigungen

Das Skript muss mit administrativen Rechten ausgeführt werden.

Start:

```powershell
PowerShell → Als Administrator ausführen
```

---

# Verwendung

## 1. Skript herunterladen

Repository klonen:

```powershell
git clone https://github.com/szaboatti/TLS12-Enable.git
```

oder das Skript direkt herunterladen.

---

## 2. Ausführung erlauben

Falls die PowerShell-Ausführungsrichtlinie blockiert:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

---

## 3. Skript starten

```powershell
.\Enable-TLS12.ps1
```

---

# Beispielausgabe

Nach erfolgreicher Ausführung:

```
TLS 1.2 has been enabled.

You must restart the Windows Server for the changes to take effect.
```

---

# Neustart erforderlich

Nach der Änderung ist ein Neustart des Systems erforderlich.

Grund:

Die Windows-Komponente **Schannel** lädt die TLS-Konfiguration beim Systemstart.

Ohne Neustart können Anwendungen weiterhin alte TLS-Einstellungen verwenden.

---

# Überprüfung der Einstellungen

## Registry prüfen

.NET Framework:

```powershell
Get-ItemProperty `
"HKLM:\SOFTWARE\Microsoft\.NETFramework\v4.0.30319"
```

Erwartete Werte:

```
SystemDefaultTlsVersions : 1
SchUseStrongCrypto       : 1
```

---

TLS 1.2 Schannel:

```powershell
Get-ItemProperty `
"HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2\Client"
```

Erwartet:

```
Enabled            : 1
DisabledByDefault  : 0
```

---

# Warum TLS 1.2 aktivieren?

TLS 1.2 wird benötigt für:

* Microsoft 365 Verbindungen
* Exchange Online
* Azure Dienste
* Microsoft Graph API
* sichere HTTPS-Verbindungen
* moderne Webservices
* aktuelle Sicherheitsstandards

Viele Anbieter deaktivieren TLS 1.0 und TLS 1.1 vollständig. Systeme ohne TLS 1.2-Unterstützung können dadurch keine sicheren Verbindungen mehr herstellen.

---

# Sicherheitshinweis

Dieses Skript aktiviert ausschließlich TLS 1.2.

Es deaktiviert nicht automatisch:

* TLS 1.0
* TLS 1.1
* alte Cipher Suites

Eine vollständige Härtung von TLS sollte separat erfolgen und abhängig von Anwendungskompatibilität geplant werden.

---

# Lizenz

Dieses Projekt wird unter der MIT License veröffentlicht.

---

# Autor

PowerShell Automation Script für Windows Server Administration.

Verbesserungen und Pull Requests sind willkommen.
