# Changelog

## 10.0.1-dev-2026-12-24

- fix(sitemap): Profile mit „alle Sprachen“ (ohne feste Sprache) rufen `rex_clang::get()` nicht mehr mit `null` auf. Ab PHP 8.5 ist `null` als Array-Schlüssel eine Deprecation („Using null as an array offset is deprecated“); mit `debug.throw_always_exception` wirft REDAXO sie als Ausnahme und die Sitemap lieferte HTTP 500, im Debug-Modus stand die Meldung als HTML vor dem XML, sonst je Sitemap-Aufruf und Profil ein Eintrag im `system.log`

## 10.0.0-dev-2026-11-22

- fix(sitemap): Profil-URLs werden nach der Domain der Sitemap-Anfrage (Host) gefiltert, je URL in ihrer Sprache, statt nach der Domain des aktuellen Artikels; bei gemeinsam genutztem 404- oder Startartikel listete die Sitemap von Domain A sonst die Profile von Domain B und ließ die eigenen aus; bei unbekanntem Host bleibt die Sitemap ohne Profil-URLs (#50)
