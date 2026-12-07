# Repères dans le code

Le code (pages et scripts) n'a pas de commentaires : tout ce qui est servi se
lit dans le code source, et le dépôt est public (règle du 5 décembre 2026, voir
`~/Developer/CLAUDE.md`). Les explications qui étaient en commentaires sont
ici, par fichier ; chacune est rattachée à la ligne de code qu'elle précédait
(entre accents graves). Les fichiers communs sont expliqués dans
`outils/communs/CODE.md`.

## `css/style.css`

- `--surface-hover: rgba(255, 255, 255, 0.55);` : Éditeur de carte : système de design des cartes de Gabriel Fortin (~/Developer/MAP-DESIGN-SYSTEM.md), dialecte « gf- ». Base : statio-plateau. Couleur de marque : sarcelle (même famille que locataire). Mode clair / sombre : suit l Inter ../fonts/inter-latin-ext.woff2 woff2 Inter ../fonts/inter-latin.woff2 woff2 Poppins ../fonts/poppins-600-latin.woff2 woff2 Poppins ../fonts/poppins-700-latin.woff2 woff2 édition
- `.gf-info-btn {` : Bouton « i » + modale (patron canonique)
- `.gf-dialog {` : Dialogues natifs (Mes cartes, Réglages, Exporter, Rapport)
- `.dlg-foot {` : Pied de fenêtre collé en bas, visible même quand la liste des catégories est longue
- `.mode-bar {` : Fiche d Texte affiché dans la fenêtre du lieu aide (ajout / placement)
- `.gf-header-spacer { display: none; }` : Marqueurs de l affiche en notification
- `.ed-measure.leaflet-tooltip { font-variant-numeric: tabular-nums; poin` : Mesure pendant un tracé (aperçu en pointillé jusqu'au curseur)

## `index.html`

- `<script>window.goatcounter = {path: function(p) { return location.host` : Mesure d'audience anonyme, sans cookie (voir confidentialite.html)
- `<div class="mode-bar" id="mode-bar" role="status" hidden>` : Bandeau d'aide pendant un ajout ou un placement
- `<section class="panel" id="panel-welcome">` : Accueil : aucune carte ouverte
- `<div class="field attach-field" id="attach-field" hidden>` : Ligne ou zone : point auquel elle est rattachée (colonne parentId)
- `<div class="field" id="children-field" hidden>` : Point : lignes et zones qui lui sont rattachées
- `<form method="dialog" class="dlg-foot">` : Les réglages s'enregistrent à chaque modification : ce bouton ne fait que fermer.

## `js/app.js`

- `(function () {` : Éditeur de carte : interface. Dépend de Leaflet, CSV, Sanitize, Model, Store et ExportHtml (chargés avant).
- `var layers = new Map();` : uid → marqueur ou polyligne
- `var draft = null;` : polyligne en cours de tracé (segments déjà posés, trait plein)
- `var ghost = null;` : aperçu en pointillé jusqu'au curseur (comme l'outil Mesurer de Google Maps)
- `var ghostTip = null;` : longueur ou superficie si on cliquait au curseur
- `var featureGroup = L.layerGroup().addTo(map);` : Fond de carte : OpenFreeMap (Positron, ou Dark en mode sombre), posé par vendor/carte/carte.js
- `function mutate(fn, scope) {` : Applique une modification : historique, sauvegarde, rafraîchissement
- `var sf = byUid(scope.uid);` : Les lignes rattachées à ce point prennent sa couleur : on les redessine aussi
- `if (mode && mode.type === 'attach') {` : Rattacher une ligne : le clic sur un point le choisit
- `if (mode) { map.fire('click', { latlng: e.latlng }); return; }` : Pendant un ajout ou un tracé, un clic sur un lieu existant compte comme un clic sur la carte
- `function sidebarDocked() { return desktopMQ.matches && !document.body.` : Zone visible de la carte (hors bandeau et panneau)
- `function clearHandles() { handleGroup.clearLayers(); vertexHandles = [` : Poignées des sommets de la ligne sélectionnée
- `var lineLayer = function () { return layers.get(f.uid); };` : Le calque de la ligne peut être recréé pendant l'édition : toujours relire le courant
- `var ring = Array.isArray(pts[0]) ? pts[0] : pts;` : zone (polygone) : un anneau imbriqué
- `function fillAttach(f) {` : Ligne ou zone : lieu rattaché (choix sur la carte ou dans la liste). Point : ses tracés rattachés.
- `var fieldSnap = null, fieldDirty = false;` : Une seule entrée d'historique par session de saisie dans un champ
- `function setMode(m) {` : Modes : ajouter un point, tracer une ligne, placer, prolonger
- `function updateGhost() {` : Aperçu pendant un tracé : pointillé du dernier sommet jusqu'au curseur (et, pour une zone, du curseur jusqu'au premier sommet), avec la longueur ou la superficie qu'on obtiendrait.
- `var last = mode.path[mode.path.length - 1];` : Un double-clic envoie aussi deux clics : on ignore un sommet identique au précédent
- `if (text.indexOf('�') !== -1) {` : Fichier enregistré par Excel en Windows-1252 : caractères de remplacement en UTF-8
- `function openSettings(opts) {` : opts.creating : ouverte juste après « Nouvelle carte » (bouton « Créer la carte »)
- `$('#cat-section').hidden = !stats.size;` : carte vide : rien à régler pour l'instant
- `function iconLabel(id) {` : Icône d'une catégorie : bouton qui ouvre la grille des icônes (js/icons.js)
- `e.preventDefault(); e.stopPropagation();` : ne pas fermer la fenêtre Réglages
- `dlgSettings.addEventListener('close', function () {` : Fermeture après « Créer la carte » (bouton, ✕ ou Échap) : on invite à ajouter un premier lieu
- `ExportHtml.preload().catch(function () {` : l'erreur sera signalée au clic
- `var w = window.open('', '_blank');` : ouvert tout de suite, sinon bloqué comme fenêtre surgissante
- `function setSidebarOpenMobile(open) {` : Panneau latéral (MAP-DESIGN-SYSTEM.md)
- `document.addEventListener('dragover', function (e) { if (e.dataTransfe` : Glisser-déposer un fichier sur la page
- `var html = e.clipboardData && e.clipboardData.getData('text/html');` : Collage en texte simple : évite d'importer les styles d'une page Web ou de Word
- `b.addEventListener('mousedown', function (e) { e.preventDefault(); });` : garde la sélection du texte
- `var opts = $$('#cat-options option').map(function (o) { return o.value` : Choix dans la liste déroulante (datalist)
- `if ($('dialog[open]')) return;` : le dialogue natif gère Échap
- `if (project && $('#save-status').textContent === 'enregistrement…') { ` : Sauvegarde en attente (500 ms) : on la force

## `js/csv.js`

- `(function (root) {` : Lecture et écriture CSV (RFC 4180), sans bibliothèque. Gère les champs entre guillemets sur plusieurs lignes et les guillemets doublés (""), comme dans les exports Mapme où la description contient du HTML.
- `function detectDelimiter(text) {` : Séparateur le plus fréquent sur la première ligne, hors guillemets
- `rows = rows.filter(function (r) { return !(r.length === 1 && r[0] === ` : Lignes entièrement vides (fin de fichier, lignes blanches)
- `function quote(v, d) {` : Même style que les exports Mapme : tout champ non vide entre guillemets, champ vide nu.

## `js/export-html.js`

- `(function (root) {` : Export de la carte en une page HTML autonome. Tout est intégré dans le fichier (composant de carte et MapLibre, styles, code, données) : on peut le téléverser n'importe où ou l'afficher dans un <iframe>. Seul le fond OpenFreeMap vient du réseau. Le projet complet est intégré tel quel (#editeur-carte-projet) : la page exportée peut être rouverte dans l'éditeur pour la modifier.
- `return JSON.stringify(obj).replace(/</g, '\\u003c')` : U+2028 et U+2029 sont des fins de ligne pour les vieux moteurs JS : on les échappe aussi
- `var count = project.features.filter(function (f) { return root.Model.h` : Lieux comptés : une ligne rattachée à un point fait partie de ce lieu
- `function extractProject(html) {` : Relit le projet intégré dans une page exportée

## `js/icons.js`

- `(function (root) {` : Pictogrammes des catégories : sous-ensemble de Lucide 0.460.0 (licence ISC, vendor/lucide-0.460.0/LICENSE), copié tel quel depuis lucide-static. Seul le contenu de chaque <svg> est gardé ; Icons.svg() remet l'enveloppe (trait, 24 × 24). Partagé avec la carte exportée. Pour ajouter une icône : copier le contenu de https://unpkg.com/lucide-static@0.460.0/icons/<nom>.svg ici et dans LIST.
- `var LIST = [["map-pin", "Repère"],` : [identifiant Lucide, nom affiché dans le choix d'icône]
- `function svg(id, color) {` : SVG en trait blanc (ou `color`), à poser dans un disque de couleur

## `js/model.js`

- `(function (root) {` : Modèle d'un projet de carte. Principe : le projet EST la table du CSV d'origine. Chaque lieu garde sa ligne telle quelle (toutes les colonnes, valeurs en texte, même ordre). L'éditeur ne réécrit une valeur que si on la modifie (ex. latitude/longitude après un déplacement). L'export CSV redonne donc le fichier de départ, plus les modifications. Les lignes et les zones sont stockées en WKT dans une colonne « geometry » (LINESTRING, POLYGON).
- `var ROLE_ALIASES = {` : Colonnes reconnues automatiquement (comparaison sans accents, espaces ni casse)
- `var DEFAULT_COLUMNS = ['id', 'name', 'description', 'categories', 'add` : Colonnes d'une carte créée de zéro : celles de Mapme, pour rester compatible
- `var C = {` : Style proposé d'office à une catégorie selon son nom (icône de js/icons.js + couleur), dans l'esprit des cartes Mapme. Testé dans l'ordre, sur le nom sans accents ni casse. Ce n'est qu'un point de départ : chaque catégorie se change dans « Réglages ». Une catégorie sans règle reçoit le repère et une couleur de PALETTE.
- `function get(p, f, role) {` : Accès aux champs selon leur rôle
- `function set(p, f, role, value) {` : Écrit une valeur ; crée la colonne au besoin (en fin de tableau, pour ne rien décaler)
- `function wktPoints(body) {` : Colonne geometry, en WKT : LINESTRING pour une ligne, POLYGON (un seul anneau, sans trou) pour une zone. GeoJSON LineString / Polygon accepté à l'import. En mémoire, le contour d'une zone est gardé SANS répéter le premier sommet à la fin (Leaflet le ferme lui-même) ; le WKT, lui, le répète comme l'exige le format.
- `function parseGeometry(s) {` : → { type: 'line' | 'area', path: [[lat, lng], …] } ou null
- `m = /^POLYGON\s*\(\s*\(([^()]*)\)/i.exec(s);` : anneau extérieur ; les trous éventuels sont ignorés
- `function parseWkt(s) { var g = parseGeometry(s); return g ? g.path : n` : Compatibilité : chemin seul (ligne ou contour de zone)
- `function kind(p, f) {` : 'point', 'line' ou 'area' (zone)
- `function isShape(p, f) { return kind(p, f) !== 'point'; }` : Ligne ou zone : a un tracé dans geometry
- `function areaM2(path) {` : Superficie approximative d'une zone, en m² (projection locale, suffisant à l'échelle d'une ville)
- `function setPath(p, f, path, type) { set(p, f, 'geometry', toWkt(path,` : Garde le type existant (ligne ou zone) sauf si `type` est donné
- `var COORDS_RE = /^\s*-?\d{1,3}\.\d+\s*,\s*-?\d{1,3}\.\d+\s*$/;` : Adresse à afficher : Mapme met parfois des coordonnées (« -73.5737,45.50951 ») dans la colonne address pour les points placés à la main. On ne les affiche pas ; la donnée reste.
- `function idOf(p, f) { return get(p, f, 'id').trim(); }` : Ligne ou zone rattachée à un point Une ligne ou une zone peut appartenir à un point existant (ex. le tracé d'un projet dont le point porte la fiche). Lien stocké dans la colonne « parentId » de la ligne (créée en fin de tableau au premier rattachement) : l'identifiant du point (colonne id, ex. mapmeId de Mapme). La ligne garde sa propre rangée ; elle prend la couleur et l'icône du point, et sur la carte publiée elle ouvre la fiche du point.
- `function getParent(p, f) {` : Point auquel la ligne est rattachée, ou null (pas de lien, ou point supprimé)
- `function setParent(p, f, g) {` : Rattache la ligne f au point g (ou détache si g est null). Un point sans identifiant en reçoit un (UUID), sinon le lien serait impossible ; c'est la seule écriture sur le point.
- `function categoryStats(p) {` : Catégories dans l'ordre de première apparition, avec leur nombre de lieux
- `function assignColors(p) {` : Donne une couleur et une icône aux catégories qui n'en ont pas encore (règles de STYLE_RULES, sinon PALETTE et le repère). Ne remplace jamais un choix existant.
- `function iconOf(p, f) {` : Icône d'un lieu : celle de sa première catégorie
- `f = getParent(p, f) || f;` : une ligne rattachée prend la couleur de son point
- `function median(a) {` : Lieux à vérifier : sans position, ou très loin des autres (géocodage raté)
- `var issues = new Map();` : uid → 'sans-position' | 'loin' | 'sans-nom'
- `function revive(obj) {` : Vérifie et complète un projet relu (fichier .json, page exportée, IndexedDB)

## `js/sanitize.js`

- `(function (root) {` : Nettoyage du HTML des descriptions avant affichage. Les descriptions viennent de fichiers importés (ex. Mapme) : elles peuvent contenir n'importe quoi. On garde la mise en forme simple (gras, listes, liens), on retire le reste (styles en ligne, <font>, scripts, images de tiers). La donnée d'origine n'est jamais modifiée : ce nettoyage ne sert qu'à l'affichage. Partagé par l'éditeur et la carte exportée.
- `var BLOCK = { DIV: 1, ARTICLE: 1, SECTION: 1, MAIN: 1, TABLE: 1, TBODY` : Conteneurs de bloc : deviennent <p> s'ils ne contiennent que du texte, sinon sont déballés
- `var DROP = { SCRIPT: 1, STYLE: 1, IFRAME: 1, OBJECT: 1, EMBED: 1, NOSC` : Retirés avec leur contenu
- `function tidy(root) {` : Retire les <br>, paragraphes vides et espaces en début et en fin, et les vides entre blocs
- `root.querySelectorAll('br + br + br').forEach(function (br) { br.remov` : Plus de deux <br> de suite → deux
- `var tpl = document.createElement('template');` : inerte : rien ne s'exécute ni ne se charge

## `js/store.js`

- `(function (root) {` : Sauvegarde des cartes dans le navigateur (IndexedDB). Rien ne quitte l'appareil. IndexedDB plutôt que localStorage : un projet avec ses descriptions HTML dépasse vite les ~5 Mo de localStorage.
- `function list() {` : Résumé de chaque carte (sans charger les lieux dans l'interface)

## `viewer/viewer.js`

- `(function () {` : Carte publiée : lit le projet intégré à la page (#editeur-carte-projet) et l'affiche. Dépend de Leaflet, Sanitize et Model, intégrés dans la même page à l'export.
- `var feats = project.features.filter(function (f) { return M.hasPositio` : Lieux affichables : ceux qui ont une position
- `var parentOf = new Map(), linesOf = new Map();` : Lignes et zones rattachées à un point (colonne parentId) : elles font partie de ce lieu. Elles ouvrent sa fiche, suivent ses filtres et ne sont pas listées à part.
- `var renderer = L.svg({ padding: 0.5 });` : Fond de carte : OpenFreeMap (Positron, ou Dark en mode sombre), posé par le composant de carte
- `var order = { area: 0, line: 1, point: 2 };` : Zones dessinées en premier : elles restent sous les lignes (les points sont dans leur propre couche)
- `var layer = k === 'area'` : Zone : polygone semi-transparent. Ligne : trait. Point : disque de la couleur de la catégorie avec son icône blanche (js/icons.js).
- `var shown = shownAll.filter(function (f) { return !parentOf.has(f.uid)` : liste : un lieu = une entrée
- `function emphasize(uid, on) {` : Lignes et zones du lieu sélectionné : mises en évidence
- `setTimeout(open, 1200);` : au cas où l'animation est interrompue (onglet en arrière-plan)

## Repris tels quels

Commentaires qui décrivent une structure de données, schémas en texte et code mis en commentaire : retirés des fichiers publiés, repris ici mot pour mot.

`js/app.js`, avant `var mode = null;` :

```
{ type: 'add-point' | 'add-line' | 'add-area' | 'place' | 'extend' | 'attach', uid?, path? }
```

`js/sanitize.js`, avant `walk(node, dest, inLink);` :

```
<span>, <font>, conteneurs : déballés
```

`viewer/viewer.css`, avant `.leaflet-control-zoom { border: 1px solid var(--glass-border` :

```
Carte publiée par l                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              Inter                                       Segoe UI                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           Poppins    Inter                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             Poppins    Inter                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 Poppins    Inter', sans-serif; font-size: 1rem; line-height: 1.3; }
.pop-addr { margin: 0 0 8px; font-size: .74rem; color: var(--ink-500); }
.pop-desc { color: var(--ink-700); overflow-wrap: anywhere; }
.pop-desc p { margin: 0 0 8px; }
.pop-desc ul, .pop-desc ol { margin: 0 0 8px; padding-left: 18px; }
.pop-desc h2, .pop-desc h3, .pop-desc h4 { font-size: .86rem; margin: 10px 0 4px; }
.pop-desc a, .pop a { color: var(--brand-ink); }
.pop-btn {
  display: inline-flex; margin-top: 10px; padding: 7px 14px; border-radius: 999px; text-decoration: none;
  background: linear-gradient(140deg, var(--brand-light), var(--brand-dark)); color: #fff !important; font-weight: 600; font-size: .78rem;
}

/* Contrôles Leaflet en verre
```

# Scripts, tests et automatisation

Ancien texte d'en-tête de chaque fichier, puis les repères rattachés à une fonction
ou à une ligne de code.

## `.gitignore`

- `sources/*` : Exports bruts et essais : jamais commités, tout le dépôt est publié par GitHub Pages.

## `tests/charger-exemple.html`

- `fetch('exemple-mapme.csv').then(r => r.text()).then(text => {` : Enregistre exemple-mapme.csv comme carte dans ce navigateur, puis ouvre l'éditeur.
- `fetch('exemple-mapme.csv').then(r => r.text()).then(text => {` : Utile pour essayer l'outil et pour les captures d'écran de vérification.

## `tests/tests.html`

- `window.__base = '../';` : export-html.js charge ses morceaux en chemins relatifs à la racine : on le fait depuis /tests/
- `const pt = p.features[0];` : Ligne rattachée à un point (colonne parentId)
- `const frame = document.getElementById('viewer');` : Carte exportée dans un iframe
- `await new Promise(r => { const t0 = Date.now(); (function attendre() {` : Carte du composant commun (MapLibre) : attendre que le fond soit chargé
- `check('carte exportée : 6 lieux listés (ligne et zone rattachées compr` : 10 lieux dont 2 sans position → 8 affichés (6 points + 1 ligne + 1 zone, toutes deux rattachées au 1er point, non listées à part)
- `carte.fitBounds(zoneCarte.getBounds(), { animate: false });` : Clic sur la zone : les tracés sont dessinés dans le canevas de la carte, on clique au centre de la zone
- `const Souris = frame.contentWindow.MouseEvent;` : événement de la fenêtre de l'iframe : MapLibre l'exige
