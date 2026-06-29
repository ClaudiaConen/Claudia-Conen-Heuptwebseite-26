# Ausbau-Anleitung 2026 — Claudia Conen Website
**Ziel:** Alle Seiten auf „Stimme-Niveau", Top-10-Google-Ranking, top Handy-Ansicht — ohne Marke/Animationen zu verlieren.
Stand: 29.06.2026 · Live-Vorschau: hautpseite26.netlify.app (noindex aktiv bis Go-Live)

---

## 1. Bestand (Audit)
- **16 Hauptseiten** + **35 Artikel** (artikel/).
- Alle haben: `<title>`, `<h1>`, `meta description`, `canonical`, `noindex` (gewollt bis Launch).
- **Gold-Standard = `thema-stimmwirkung.html`**: Augen-Hero (Crossfade), Navy-Spotlights, Zahlen-Leiste, Echte-Stimmen-Block, 10 Navy-Q&A mit hellem Antwort-Panel, persönliche Story, brand-glow + Glas-Schimmer.

## 2. ✅ Schon umgesetzt (29.06.)
- **Ein-Wort-Wirkungskreis-Kacheln** (index): große Gold-Wörter (Stimme·Bühne·Unersetzbar·Story·Position·Redner·KI·Moderation·Coaching·Anlässe).
- **Open-Graph + Twitter-Cards** auf 13 Seiten ergänzt (Social-Sharing + SEO).
- **sitemap.xml** (49 URLs) + **robots.txt** (mit Sitemap-Verweis) erstellt.
- Stimme-Seite: Zahlen-Leiste + Echte-Stimmen-Block + helle Antwort-Panels (Edel-Fix).

## 3. SEO — Top-10-Hebel (Roadmap)
1. **Keyword pro Seite** (1 Hauptkeyword + Synonyme) in title/h1/erster Absatz/URL:
   - stimmwirkung → „Sprechwirkung / Stimme trainieren"; speaker → „Keynote Speaker buchen"; mensch-ki → „Mensch & KI Keynote"; storytelling, positionierung, moderation, redner-ausbildung (Speaker-Ausbildung), ki-einsteiger („KI für Einsteiger").
2. **Structured Data (JSON-LD)** ergänzen: `Person` + `Organization` (index/ueber-mich), `Service`/`Course` (Angebotsseiten), `BreadcrumbList` (alle), `FAQPage` (hat Stimme/index — auf alle Themenseiten ausrollen), `VideoObject` (Testimonials).
3. **Interne Verlinkung**: jede Themenseite verlinkt 3–4 verwandte Seiten + relevante Artikel (Silo-Struktur). Wirkungskreis ist der Hub.
4. **Content-Tiefe**: jede Themenseite ≥ 800–1.200 Wörter wertvoller Inhalt (wie Stimme: Anker-Frage→Story→Substanz→FAQ).
5. **Alt-Texte** für ALLE Bilder (Audit + ergänzen) — auch Ranking-/Accessibility-Faktor.
6. **Go-Live**: `noindex` entfernen (sonst kein Ranking!), bei Google Search Console Sitemap einreichen.

## 4. Handy-Ansicht (überzeugen)
- **Effekte automatisch/scroll-getriggert**, nie nur Hover (Handy hat kein Hover). [Regel gilt projektweit]
- **Tap-Flächen ≥ 44px**, genug Abstand.
- **Kontrast ≥ 4.5:1** (WCAG) prüfen — heller Goldtext auf Creme kann knapp sein.
- Slider: per Touch wischbar, nicht zu schnell.
- Schrift mind. 16px Fließtext, keine Quetschungen.

## 5. Performance (Tempo = Ranking + Mobil)
- Ziel: LCP < 2,5 Sek. (53% springen ab > 3 Sek.)
- **Bilder optimieren**: WebP/AVIF + responsive `srcset`, `loading="lazy"` (außer Hero), Maße begrenzen.
- Große Inline-SVGs (DNA-Spine) prüfen/auslagern.
- Fonts: `display=swap` (schon gesetzt), nur genutzte Schnitte.
- Video-Augen-Hero (geplant): kurz + komprimiert + `preload=metadata`.

## 6. Design-Trends 2026 (markengerecht einarbeiten)
- ✅ **Micro-Interactions** (Hover/Tap-Feedback, pulsierende Pfeile) — ausbauen.
- ✅ **Kinetische Typografie** dezent in Hero-Headlines (Wort-für-Wort-Einblenden) — NICHT im Fließtext.
- ✅ **Organische Trenner** (geschwungene SVG-Section-Divider) gegen Raster-Monotonie.
- ✅ **3D-Gold-Icons** (schon bei 3 Hebeln) — auf mehr Sektionen.
- ❌ **Anti-Design/Brutalismus** — bewusst WEGLASSEN (zerstört Luxus-Look).
- ❌ Dark Mode als Pflicht — optional, später.

## 7. Slider-Optimierung (Feedback-Videos)
- Echte Videos zuerst, Platzhalter dezenter (weniger „[VIDEO …]"-Text, mehr edle Poster-Optik).
- Sanftere Geschwindigkeit, Pause bei Hover/Touch, Wisch-Geste mobil.
- Einheitliche Kachelgröße quer/hochkant, Goldrahmen + Glas-Schimmer wie Marke.

## 8. Seiten-Build-out (auf Stimme-Niveau) — Reihenfolge
Pro Seite: Augen-/Bild-Hero + Zahlen-Leiste + Anker-Frage→Story→Substanz + Navy-Spotlights + FAQ (Navy-Q&A) + Echte-Stimmen + klarer CTA + interne Links + Schema.
1. speaker.html (Keynote — hohe Buchungsabsicht)
2. thema-mensch-ki.html (Flaggschiff-Thema)
3. thema-storytelling / positionierung / moderation / redner-ausbildung / ki-einsteiger
4. produkte.html (Angebot/Preise schärfen)
5. ueber-mich.html (Story/Trust)
6. wissen.html + 35 Artikel (Content-SEO, interne Links)

## 9. Go-Live-Checkliste
- [ ] `noindex` aus allen HTML entfernen
- [ ] Echtes Impressum + Datenschutz (DSGVO) einsetzen
- [ ] Calendly-Link überall einbauen
- [ ] 3–5 echte Testimonials (Name + Ergebnis + Video)
- [ ] Domain claudiaconen.com verbinden, Sitemap in Search Console
- [ ] Cookie-/Consent-Banner prüfen
