# Traveler USB Mikroskop SU 1070 / Aldi - Windows Treiber

**USB ID:** `VID_093A & PID_2468`  
**Chipsatz:** Pixart Imaging PAC207 (SoC PC-Camera)  
**Treiber Version:** 1.0.4.20 (Genius Eye 110, 25.06.2009)

## Installation Windows 10/11

### Voraussetzung (hat bei mir auch ohne diesen Schritt geklappt): Treibersignatur-Prüfung deaktivieren

Da der Treiber von 2009 ist und keine gültige SHA-2 Signatur für Windows 10/11 64-Bit hat, muss die Treibersignatur einmalig deaktiviert werden:

1. Windows-Einstellungen → Update und Sicherheit → Wiederherstellung
2. Unter "Erweiterter Start" → "Jetzt neu starten"
3. Problembehandlung → Erweiterte Optionen → Starteinstellungen → Neu starten
4. Taste **F7** drücken: "Treibersignierung deaktivieren"
5. Windows bootet mit deaktivierter Signatur-Prüfung

### Treiber installieren

**Variante A - Manuell über Geräte-Manager:**
1. Geräte-Manager öffnen
2. "CIF Single Chip" (oder unbekanntes Gerät) rechtsklick → "Treiber aktualisieren"
3. "Auf dem Computer nach Treibern suchen"
4. "Aus einer Liste verfügbarer Treiber auf dem Computer auswählen"
5. "Datenträger" → Zu `PFC027.inf` navigieren
6. Warnung bzgl. fehlender Signatur bestätigen

**Variante B - Per pnputil (als Administrator):**
```
pnputil /add-driver PFC027.inf /install
```

## Software

Nach erfolgreicher Treiber-Installation kann das Mikroskop mit jeder Webcam-Software verwendet werden, z.B.:
- **AmCap** (im Lieferumfang)
- **Windows Kamera App**
- **Open Camera**
- **OBS Studio**

## Dateien

| Datei | Beschreibung |
|-------|-------------|
| `PFC027.inf` | Treiber-Informationsdatei |
| `PFC027.SYS` | Kernel-Treiber (64-Bit) |
| `PFC027.CAT` | Digitale Signatur (veraltet, nur für Win7/8) |

## Linux

Der PAC207 Chip wird nativ unterstützt (seit Kernel 2.6.27). Einfach `guvcview` oder `cheese` installieren:

```bash
sudo apt install guvcview   # Debian/Ubuntu
sudo pacman -S guvcview     # Arch
```

## Quelle

Der Treiber stammt vom **Genius Eye 110** (Hersteller: KYE SYSTEMS CORP., v1.0.4.20) und wurde von der offiziellen Genius-Website bezogen:  
https://www.geniusnet.com/en/support/view/415
