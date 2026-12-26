# Open-Meteo WMO Weather SVG Icons (Jour / Nuit \& Animées)

Pack complet de **112 icônes SVG** pour les 28 codes météo WMO d'[Open-Meteo](https://open-meteo.com/), en versions **jour**, **nuit**, **statiques** et **animées** (animations CSS `@keyframes` intégrées directement dans le SVG, sans JavaScript requis).

## Structure de l'archive

* `day/` : 28 icônes de jour statiques (`0.svg` à `99.svg`)
* `night/` : 28 icônes de nuit statiques (lune, étoiles scintillantes et nuages sombres)
* `day-animated/` : 28 icônes de jour animées (rotation du soleil, nuages flottants, pluie, neige, brouillard, éclairs)
* `night-animated/` : 28 icônes de nuit animées
* `mapping.json` : correspondance complète entre chaque code WMO et les 4 variantes

## Exemple d'utilisation avec Open-Meteo (HTML / JS)

```html
<img id="weather-icon" src="day-animated/0.svg" alt="Météo" width="64" height="64">
<script>
  // Valeurs retournées par Open-Meteo (current.weather\_code et current.is\_day)
  const wmoCode = 61;
  const isDay = 0; // 1 = jour, 0 = nuit
  const animated = true;

  const folder = `${isDay ? 'day' : 'night'}${animated ? '-animated' : ''}`;
  document.getElementById('weather-icon').src = `${folder}/${wmoCode}.svg`;
</script>
```

