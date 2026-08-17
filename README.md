# GINO Prüfhelfer (Pro) — Downloads

Hier liegen ausschließlich die fertigen Release-ZIPs. Der Quellcode ist nicht
öffentlich.

## Diese Fassung braucht einen GINO-Server

**Ohne eine erreichbare GINO-Instanz und einen aktiven Prüferzugang ist der Pro
Prüfhelfer nicht nutzbar.** Er holt seine zentralen Textbausteine und die
Besichtigungsorte vom Server und muss dafür einmalig gekoppelt werden — per
Kopplungscode aus dem GINO-Profil oder per Prüfernummer und PIN. Wer keinen
GINO-Zugang hat, kommt über den Kopplungsschritt nicht hinaus.

Installiert wird die Erweiterung entpackt über `chrome://extensions` →
Entwicklermodus → „Entpackte Erweiterung laden".

## Ohne GINO-Zugang: die offene Fassung

Der **Prüfhelfer Lite** hat dieselben Kernfunktionen, arbeitet aber vollständig
ohne Netz und ohne Konto — eigene Textbausteine, lokal gespeichert:

https://github.com/funkedipasys-dot/pruefhelfer

## Wofür das gedacht ist

Chrome-Erweiterung (Manifest V3) für Prüfingenieure. Sie läuft im GTÜ-Prüftool
mit und trägt Werte auf Klick in die Formularfelder ein. Sie schlägt vor und
trägt ein — entschieden wird nichts still, und was im Prüfbericht steht,
verantwortet der Prüfer.
