# Client Concepts

Live site: https://nox-do.github.io/client-concepts/

A small collection of static concept pages, pitches, and lightweight product prototypes.

## Concepts

- OS 2031 — https://nox-do.github.io/client-concepts/os2031/ — filmischer Zukunftspitch über ein Betriebssystem, das aus Absichten dynamisch passende Arbeitsräume entstehen lässt. Eigenständige HTML-Datei mit eingebettetem Audio, ohne Build-Prozess. Originaldauer: 69,3 Sekunden; Leertaste pausiert und setzt fort.

- Wartezimmer - https://nox-do.github.io/wartezimmer/ — lokale Praxisorganisation; Source-available. Quellcode: https://github.com/nox-do/wartezimmer. Downloads: https://github.com/nox-do/wartezimmer/releases/tag/v6.1.7
- Klartext fuer LinkedIn - https://nox-do.github.io/klartext-fuer-linkedin/
- Abyssal Garden - https://nox-do.github.io/abyssal-garden/ — prozedurale Unterwasserwelt mit WebGPU und Web Audio in einer offline nutzbaren HTML-Datei. Erweiterter Fork des Originals von Maksymilian Dendura (Noniv), MIT. Quellcode: https://github.com/nox-do/abyssal-garden.
- Staticseal - https://nox-do.github.io/staticseal/
- Daniel Deuter — https://deuter.org/ — persönliche Website; ausschließlich die öffentliche Website verlinken, nicht das private Repository.

- BB Pilot — https://bbpilot.de/de — öffentliche Website und App, kein Repository-Link.
- SokoBoulder — https://github.com/nox-do/sokoboulder — native macOS-Spiele; Downloads über Releases.
- Gedankenpalast — frühes Experiment mit einer statischen Luanti-Bibliotheksprobe; noch keine öffentliche Demo und kein Repository-Link.

## OS 2031 – Film und Wiedergabe

- **Film:** [OS 2031 ansehen](https://nox-do.github.io/client-concepts/os2031/). Für die Wiedergabe den Ton einschalten. Der Film startet als HTML-Animation im Browser und benötigt keinen Server, Build-Prozess oder externe Ressourcen.
- **Bedienung:** Leertaste pausiert bzw. setzt fort. Die interne Schnittstelle `OS2031.seek(seconds)` dient dem reproduzierbaren, zeitgenauen Rendern von Einzelbildern und Videofassungen; sie ist kein sichtbares Bedienelement.
- **Vorschaubild:** Ein echtes Standbild des Films nach Öffnung des Vorhangs (ca. 2,4 Sekunden), nicht ein generierter Mock-up. Für die Projektübersicht als kompaktes WebP-Daten-URI direkt in `index.html` eingebettet; keine zusätzliche Bilddatei erforderlich.
- **Videoexport:** Eine separate MP4-Fassung für LinkedIn kann lokal aus der HTML-Timeline erstellt werden. MP4-Dateien müssen nicht ins Repository: Die eigenständige HTML-Datei bleibt die öffentliche Quelle. Die bestehende Musiksynchronisation ist zu bewahren.

## Gestaltung und Bilder

Dunkler Hintergrund, orange Akzente, dünne Linien und Projektkacheln. Statische
HTML-Seite ohne Build-Schritt. Lokale Vorschau: `python3 -m http.server 8765`.

Die Bilder liegen unter `assets/`: Wartezimmer-Raumpanel aus den Website-Assets,
Klartext-Produktansicht, Staticseal-Produktansicht und das bereits für deuter.org
verwendete Porträt. Das Porträt wurde anhand echter Fotos mit ImageGen überarbeitet.
Abyssal Garden ist eine Browseraufnahme des öffentlichen Forks; Original von
Maksymilian Dendura (Noniv), MIT. Bildausschnitte werden ausschließlich per CSS gesetzt.

Zusätzliche Motive: BB-Pilot-Dashboard aus der bereits öffentlichen Produktansicht,
SokoBoulder aus dem dokumentierten Spiel-Screenshot. Gedankenpalast verwendet eine
lokal erstellte SVG-Konzeptskizze; sie ist ausdrücklich keine Produktaufnahme.
