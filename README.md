# TP : Créer un Pokédex en PHP

## Objectif

Réaliser un Pokédex web en PHP procédural qui consomme l'API [Tyradex](https://tyradex.app/docs) (API Pokémon en français) via [cURL](https://www.php.net/manual/fr/book.curl.php). Le site comportera trois pages : une liste de Pokémon avec recherche, une fiche détaillée et une page de comparaison. Le style sera géré par [PicoCSS](https://picocss.com/docs).

## Structure attendue

```
pokedex/
├── functions.php   -- Fonctions partagées
├── header.php      -- En-tête HTML commun
├── footer.php      -- Pied de page HTML commun
├── index.php       -- Liste des Pokémon + recherche
├── detail.php      -- Fiche d'un Pokémon
└── compare.php     -- Comparaison de deux Pokémon
```

## Étapes de réalisation

### Étape 1 : Le layout commun (`header.php` et `footer.php`)

Créer deux fichiers qui seront inclus dans chaque page via [`require_once`](https://www.php.net/manual/fr/function.require-once.php).

**`header.php`** doit contenir :

- Le doctype HTML, la balise `<html lang="fr">`, le `<head>` avec le charset UTF-8 et le viewport
- L'inclusion du CSS PicoCSS via le CDN : `https://cdn.jsdelivr.net/npm/@picocss/pico@2/css/pico.min.css`
- Un titre dynamique utilisant une variable `$titre_page` définie avant l'inclusion (utiliser [la syntaxe courte `<?= ?>`](https://www.php.net/manual/fr/language.basic-syntax.phptags.php) et [`htmlspecialchars`](https://www.php.net/manual/fr/function.htmlspecialchars.php) pour l'échappement)
- Une balise `<style>` pour le CSS personnalisé (grille de cartes, badges de types, barres de stats, etc.)
- Une barre de navigation `<nav>` avec des liens vers `index.php` et `compare.php`
- L'ouverture de `<main class="container">`

**`footer.php`** doit contenir :

- La fermeture de `</main>`
- Un `<footer>` avec les crédits Tyradex
- La fermeture de `</body>` et `</html>`

**Point d'attention CSS** : si vous ciblez les images à l'intérieur d'une carte (par ex. `.compare-card img`), utilisez le [sélecteur enfant direct `>`](https://developer.mozilla.org/fr/docs/Web/CSS/Child_combinator) (`.compare-card > img`) pour ne pas écraser le style des petites images de types contenues dans les badges.

### Étape 2 : Les fonctions partagées (`functions.php`)

Créer un fichier contenant les fonctions réutilisables. Ce fichier sera inclus dans chaque page.

#### 2.1 — Fonction `appeler_api`

Créer une fonction qui prend une URL en paramètre et retourne les données JSON décodées en tableau associatif, ou `null` en cas d'erreur.

Étapes :
1. Initialiser une session cURL avec [`curl_init`](https://www.php.net/manual/fr/function.curl-init.php)
2. Configurer les options avec [`curl_setopt`](https://www.php.net/manual/fr/function.curl-setopt.php) :
   - `CURLOPT_URL` : l'URL à appeler
   - `CURLOPT_RETURNTRANSFER` : `true` pour récupérer la réponse sous forme de chaîne
   - `CURLOPT_HTTPHEADER` : un tableau avec les en-têtes `User-Agent` et `Content-type: application/json` (voir la [politique d'utilisation de Tyradex](https://tyradex.app/docs))
3. Exécuter la requête avec [`curl_exec`](https://www.php.net/manual/fr/function.curl-exec.php)
4. Récupérer le code HTTP avec [`curl_getinfo`](https://www.php.net/manual/fr/function.curl-getinfo.php) et `CURLINFO_HTTP_CODE`
5. Fermer la session avec [`curl_close`](https://www.php.net/manual/fr/function.curl-close.php)
6. Si le code HTTP n'est pas `200` ou que la réponse est `false`, retourner `null`
7. Sinon, décoder le JSON avec [`json_decode`](https://www.php.net/manual/fr/function.json-decode.php) en passant `true` comme second argument (pour obtenir un tableau associatif)

#### 2.2 — Fonction `recuperer_tous_les_pokemon`

Appeler `appeler_api` avec l'URL `https://tyradex.app/api/v1/pokemon` ([doc](https://tyradex.app/docs/pokemon/pokedex)).

L'API retourne un tableau dont le premier élément est souvent vide. Utiliser [`array_filter`](https://www.php.net/manual/fr/function.array-filter.php) pour ne garder que les entrées qui ont un `pokedex_id` supérieur à 0. Vérifier l'existence de la clé avec [`isset`](https://www.php.net/manual/fr/function.isset.php).

#### 2.3 — Fonction `recuperer_pokemon`

Prend un identifiant (ID numérique ou nom) et appelle l'URL `https://tyradex.app/api/v1/pokemon/{identifiant}` ([doc](https://tyradex.app/docs/pokemon/fiche)).

Penser à encoder l'identifiant avec [`urlencode`](https://www.php.net/manual/fr/function.urlencode.php) pour gérer les caractères spéciaux.

#### 2.4 — Fonction `rechercher_pokemon`

Prend un terme de recherche et la liste complète des Pokémon. Filtre la liste avec `array_filter` en comparant le nom français en minuscules.

Utiliser :
- [`mb_strtolower`](https://www.php.net/manual/fr/function.mb-strtolower.php) pour passer en minuscules (supporte les accents)
- [`str_contains`](https://www.php.net/manual/fr/function.str-contains.php) pour vérifier si le nom contient le terme recherché
- Le mot-clé [`use`](https://www.php.net/manual/fr/functions.anonymous.php) dans la [fonction anonyme](https://www.php.net/manual/fr/functions.anonymous.php) pour accéder à la variable de recherche depuis le scope parent
- L'opérateur [`??`](https://www.php.net/manual/fr/language.operators.comparison.php#language.operators.comparison.coalesce) (coalescence nulle) pour fournir une valeur par défaut si la clé n'existe pas

#### 2.5 — Fonction `afficher_types`

Prend le tableau des types d'un Pokémon et retourne une chaîne HTML. Chaque type est affiché dans un `<span class="type-badge">` avec son image (petite icône) et son nom. Parcourir le tableau avec [`foreach`](https://www.php.net/manual/fr/control-structures.foreach.php). Échapper les valeurs avec `htmlspecialchars`.

#### 2.6 — Fonction `afficher_barre_stat`

Prend un nom de statistique et sa valeur. Retourne le HTML d'une barre de progression avec la balise [`<progress>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/progress). La valeur maximale d'une stat Pokémon est 255.

### Étape 3 : La page d'accueil (`index.php`)

Cette page affiche la liste de tous les Pokémon dans une grille, avec un formulaire de recherche.

1. Inclure `functions.php`
2. Récupérer le paramètre de recherche depuis [`$_GET`](https://www.php.net/manual/fr/reserved.variables.get.php) avec la clé `q`. Utiliser `??` pour fournir une chaîne vide par défaut
3. Appeler `recuperer_tous_les_pokemon()`
4. Si une recherche est saisie, filtrer les résultats avec `rechercher_pokemon()`
5. Définir `$titre_page` puis inclure `header.php`
6. Afficher un formulaire HTML en méthode GET pointant vers `index.php`, avec un champ `<input type="search" name="q">` et un bouton de soumission. Préremplir la valeur du champ avec la recherche en cours (échappée avec `htmlspecialchars`). Si une recherche est active, ajouter un lien "Effacer" vers `index.php`
7. Afficher le nombre de résultats si une recherche est active, avec [`count`](https://www.php.net/manual/fr/function.count.php)
8. Si la liste est vide ([`empty`](https://www.php.net/manual/fr/function.empty.php)), afficher un message. Sinon, parcourir les Pokémon avec `foreach` et afficher pour chacun :
   - Un lien vers `detail.php?id={pokedex_id}`
   - Le numéro formaté sur 3 chiffres avec [`str_pad`](https://www.php.net/manual/fr/function.str-pad.php) et `STR_PAD_LEFT`
   - L'image (sprite regular) avec l'attribut `loading="lazy"` pour le [chargement différé](https://developer.mozilla.org/fr/docs/Web/HTML/Element/img#lazy)
   - Le nom français
   - Les types via `afficher_types()`
9. Inclure `footer.php`

Utiliser la [syntaxe alternative](https://www.php.net/manual/fr/control-structures.alternative-syntax.php) `if/endif`, `foreach/endforeach` pour une meilleure lisibilité dans le HTML.

### Étape 4 : La page de détail (`detail.php`)

Cette page affiche les informations complètes d'un seul Pokémon.

1. Inclure `functions.php`
2. Récupérer le paramètre `id` depuis `$_GET`
3. Si aucun ID n'est fourni, rediriger vers `index.php` avec [`header('Location: ...')`](https://www.php.net/manual/fr/function.header.php) suivi de [`exit`](https://www.php.net/manual/fr/function.exit.php)
4. Appeler `recuperer_pokemon($id)`
5. Si le Pokémon n'est pas trouvé (retour `null` ou statut 404), afficher un message d'erreur avec un lien retour, puis `exit`
6. Sinon, afficher :
   - Le nom (FR, EN, JP) et la catégorie
   - L'image principale, et l'image shiny dans une balise [`<details>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/details) / `<summary>` (repliable)
   - Les types via `afficher_types()`
   - Un tableau des caractéristiques : taille, poids, taux de capture, groupes d'oeufs (joindre le tableau avec [`implode`](https://www.php.net/manual/fr/function.implode.php)), et la répartition des sexes
   - La liste des talents dans un `<ul>`, en indiquant le talent caché si `tc` est `true`
   - Les 6 statistiques (hp, atk, def, spe_atk, spe_def, vit) via `afficher_barre_stat()`
   - Les évolutions (pré-évolutions et évolutions suivantes) avec des liens vers leur fiche
   - Les résistances dans un `<details>` repliable, avec un tableau indiquant le multiplicateur et un texte descriptif (immunisé / résistant / faible / neutre)
7. Inclure `footer.php`

### Étape 5 : La page de comparaison (`compare.php`)

Cette page permet de comparer deux Pokémon côte à côte.

1. Inclure `functions.php`
2. Récupérer les paramètres `id1` et `id2` depuis `$_GET`
3. Si un ID est fourni, appeler `recuperer_pokemon()` pour chacun
4. Inclure `header.php`
5. Afficher un formulaire avec deux champs texte (`name="id1"` et `name="id2"`) dans une `<div class="grid">` (PicoCSS gère la disposition en colonnes automatiquement avec cette classe)
6. Si les deux Pokémon sont trouvés, afficher :
   - Une grille de deux cartes avec l'image, les types et la catégorie de chaque Pokémon (avec des liens vers leur fiche détail)
   - Un tableau comparatif des caractéristiques (taille, poids, taux de capture)
   - Un tableau comparatif des statistiques : pour chaque stat, afficher les deux valeurs et la différence. Mettre en vert (et gras) la valeur la plus haute. Afficher la différence en vert si positive, en rouge si négative. Calculer et afficher le total des stats avec un accumulateur
7. Si un des deux Pokémon n'est pas trouvé, afficher un message d'erreur
8. Inclure `footer.php`

Pour le tableau de stats, créer un tableau associatif PHP qui fait correspondre les clés de l'API (`hp`, `atk`, `def`, `spe_atk`, `spe_def`, `vit`) à leurs noms d'affichage. Parcourir ce tableau pour générer les lignes du tableau HTML.

## Lancer le projet

```bash
php -S localhost:8000
```

## Ressources

| Ressource | Lien |
|-----------|------|
| Documentation API Tyradex | https://tyradex.app/docs |
| cURL en PHP | https://www.php.net/manual/fr/book.curl.php |
| json_decode | https://www.php.net/manual/fr/function.json-decode.php |
| PicoCSS | https://picocss.com/docs |
| $_GET | https://www.php.net/manual/fr/reserved.variables.get.php |
| array_filter | https://www.php.net/manual/fr/function.array-filter.php |
| Fonctions anonymes et use | https://www.php.net/manual/fr/functions.anonymous.php |
| htmlspecialchars | https://www.php.net/manual/fr/function.htmlspecialchars.php |
| Opérateur ?? | https://www.php.net/manual/fr/language.operators.comparison.php#language.operators.comparison.coalesce |
| Syntaxe alternative if/foreach | https://www.php.net/manual/fr/control-structures.alternative-syntax.php |
