# ROT.TV 🧠

Ein unendlicher Brainrot-Feed im Browser. Vertikal scrollen, Videos spielen von selbst, die verlorenen Gehirnzellen werden gezählt.

![Slop](https://img.shields.io/badge/Slop-100%25-ff2fd0) ![Build](https://img.shields.io/badge/Build-keiner-c8ff00)

## Was es kann

- Vertikaler Scroll-Feed mit Snap, wie du es kennst
- Endlos: neue Clips werden nachgeladen, bevor der Feed endet
- Ton an/aus (Browser starten stumm, sonst gibt's Ärger)
- Herz-Button und Doppeltipp für Likes, inklusive Aura-Burst
- „Zellen weg"-Zähler, Neon-Slop, Laufband am unteren Rand
- Tastatur: `Leertaste` Play/Pause, `↑`/`↓` scrollen, `M` Ton

## Starten

`index.html` doppelklicken. Fertig. Kein Build, kein npm, keine Installation.

Oder lokal serven:

```bash
python -m http.server 8000
```

→ http://localhost:8000

## Eigene Clips

In `index.html` das Array `CLIPS` anpassen: `src` (MP4-URL), `emoji`, `cap` (der Spruch). Mehr ist nicht nötig.

Die mitgelieferten Clips sind öffentliche Beispielvideos (Pexels, W3C, MDN, test-videos.co.uk, samplelib) und werden direkt von deren CDN geladen – dadurch läuft die Seite ohne eigene Dateien. Die Quellen können jederzeit verschwinden oder blocken, dann einfach im `CLIPS`-Array austauschen.

> Hinweis: Die Videos sind absichtlich fremdgehostet. Willst du die Seite dauerhaft und offline-fähig, lade eigene MP4s in einen `videos/`-Ordner und passe die Pfade an.

## Deploy

GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / `/ (root)`**. Danach ist die Seite unter `https://<user>.github.io/rot-tv/` erreichbar.

## Rechtliches

Nur Spaß. Kein Anspruch auf Produktivität, Schlaf oder Bildung. Bei übermäßigem Konsum: Fenster schließen.
