# Reprise — état au 09/12/2026 (v0.30.0)

*Relue le 24/12/2026 : informations personnelles retirées, points périmés corrigés. « Maxitriangle » désigne le propriétaire du projet.*

**Où on s'est arrêté (09/12/2026 ; Maxitriangle : « on arrête là pour aujourd'hui »)** :
- **v0.30.0 publiée et installée** : tempo retiré, page légale complétée, dons. **Les dons sont actifs.** Maxitriangle a créé https://ko-fi.com/everygenre, saisi l'adresse dans Genres → Settings et fait un don de test qui a fonctionné ; `/support/` est en ligne. Le montant mensuel n'est pas saisi : la page montre les objectifs sans jauge. Bio Ko-fi rédigée en anglais pour lui (projet personnel, une personne, gratuit et sans pub, curation des genres vides ; objectif affiché : 30 € par mois pour l'hébergement).
- **Reste côté Maxitriangle** : saisir le montant reçu par mois quand il y aura de vrais donateurs (le don de test ne compte pas) ; s'inscrire gratuitement chez MetaBrainz (offre « non-profit »).
- **Ensuite** : faire le point vers début janvier 2027 sur les comptes, les suggestions et les dons (objectif proposé : 1 à 2 % des visiteurs créent un compte, soit 6 à 12 par mois sur environ 600 visiteurs uniques). Rien d'autre n'est en cours.
- **Décisions à respecter** :
  - plus d'import de masse via Deezer ou YouTube (Maxitriangle) ; donc pas de remplacement de l'API Deezer ni de la recherche YouTube pour l'instant ;
  - pour rester dans les conditions de YouTube, Deezer et MusicBrainz avec les dons : pas de publicité ni de sponsoring, rien de réservé aux donateurs, site gratuit et identique pour tous ;
  - si le site devient très gros : remplacer les liens Deezer par des liens de recherche, et revoir MusicBrainz (offre payante dès un usage commercial).
- **Outils, pour la session suivante** : le serveur GitHub MCP n'est plus disponible dans ces sessions ; passer par `gh api` (REST) pour les PR, par exemple `gh api repos/Maxitriangle/genre-atlas/pulls -f title=… -f head=… -f base=main -f body=…`.

**Publié** :
- v0.25.0 (14/11/2026) : les artistes élargis couvrent les 15 familles et tuiles (24 160 artistes, 352 genres encore sans artiste). Étapes : v0.22.0 à v0.25.0.
- v0.26.0 : un seul bouton ▶ LISTEN, GENRE PAGE au lieu de « dossier », plus de lecture au survol ni à l'appui long.
- v0.27.0 : page d'un genre avec LISTEN · SAVE · SUGGEST en tête, une seule section ARTISTS, invitation à créer un compte.
- v0.28.0 : menu et page ABOUT.
- v0.29.0 : My atlas (familles dépliables, DISCOVER, réglages repliés), installée.
- v0.30.0 (PR #45), installée : tempo retiré partout ; page légale complétée (YouTube, licence MusicBrainz) ; **dons par Ko-fi, actifs** depuis le 09/12/2026 (https://ko-fi.com/everygenre). Voir « Dons et licences » et « Dons : la mise en place ».
- Détails dans la dernière section, « Améliorations UX ».

**Mis de côté par Maxitriangle, à ne pas relancer sans sa demande** : Genre City (le mini-jeu) ; la connexion Google et Facebook (prête, mais pas de clés, donc aucun bouton ; `docs/connexion-google-facebook.md`) ; rendre la page ABOUT éditable dans WordPress (« on verra plus tard », idée notée dans la section v0.28.0) ; remplacer le logo « GENRE » par « EVERY GENRE » (proposé, pas tranché).

**Direction depuis le 28/10/2026** : faire entendre la musique et bâtir une communauté, avant de faire venir du monde. Voir « Recul sur le projet » plus bas : la critique, les propositions A à G et les priorités de Maxitriangle (**A** écoute, **D** ma carte, **E** débats, **F** raisons de revenir). **Le point A, l'expérience mobile et les comptes (v0.21.0) sont faits.** Écoute en entier par la plateforme de chacun : Deezer fermé, Spotify limité à 5 comptes, YouTube Music rien ; Apple Music possible pour ses abonnés (99 $ par an), Tidal à vérifier (section « Titres entiers sur YouTube »).

**Pour reprendre** : lire « Où on en est » et « Ce qui attend », puis les dernières sections, à partir de « Recul sur le projet ».

## Lire d'abord
Ce fichier est chronologique : les sections les plus récentes sont **en bas**, et elles annulent parfois une décision plus haut. Pour le site actuel, lire à partir de « La fiche genre dans l'extension (v0.8.0) » jusqu'à la fin.

## Où on en est
- **2 098 genres, 15 tuiles, 13 familles.** 292 genres ont été rattachés à la main (`data/genre-attach.csv`). 1 327 portent un groupe éditorial, et aucun nœud n'a plus de 8 voisins autour du centre.
- **Fiche genre** à sa propre adresse `/about/`. Elle comporte :
  - le texte (introduction Wikipedia pour 1 308 genres, créditée CC BY-SA 4.0 ; un texte écrit à la main n'est jamais remplacé) ;
  - la lignée ;
  - une seule section ARTISTS (type `ga_artist`, 24 160 artistes depuis v0.25.0, jusqu'à 100 par genre : 8 essentiels en cartes, les autres derrière SHOW ALL ; 4 036 photos tramées livrées dans `genre-atlas/assets/masks/`, pour les essentiels choisis à la main) ;
  - l'écoute : ▶ LISTEN en tête de page, et une chanson par artiste quand elle existe, plus un **exemple d'écoute** YouTube pour les genres sans artiste qui chante, une fois validé par Maxitriangle ;
  - les sources.
- **Le son** (v0.18 à v0.26). Une **barre de lecture** hors de la page continue de jouer pendant la navigation :
  - **titre entier sur YouTube, toujours** (v0.22.0). La vidéo reste visible (200 × 200, ou dans la barre sur téléphone), et la barre la pilote. Les extraits Deezer de 30 s n'existent plus ;
  - **un seul bouton ▶ LISTEN** (v0.26.0) : le genre, puis ses sous-genres mélangés. HEAR, RADIO, la lecture au survol et l'appui long n'existent plus ;
  - la page légale déclare les cookies et pubs de YouTube.
- **Carte pivotée sur téléphone** (v0.19.0) : lignée en haut, genre au centre, sous-genres en éventail (8 au plus) ; MAP / LIST.
- **Page RANDOM** (`/genre/random/`, v0.11.0) : un genre tiré au hasard, avec un filtre par branche.
- **Propositions de la communauté** (v0.13.0, refaites en v0.22.0 et v0.27.0) : + SUGGEST AN ARTIST sur chaque fiche. N'importe qui propose un artiste ; rien n'apparaît avant validation dans le menu Suggestions, puis l'artiste rejoint la section ARTISTS. Depuis la v0.14.0, les liens validés sont vérifiés chaque semaine et un lien mort est signalé dans Suggestions, sans être retiré de la fiche.
- **Contact** (`/contact/`, v0.12.0) : formulaire, entrée CONTACT au menu, bloc SUGGEST A CORRECTION au pied de chaque fiche. Les messages partent vers l'adresse réglée dans Genres → Settings et sont gardés dans Messages.
- **Comptes** (v0.21.0) et **My atlas** (`/my-atlas/`, refait en v0.29.0) : inscription par e-mail, favoris, genres écoutés, profil public au choix.
- **Page ABOUT** (`/about/`, v0.28.0) et **dons** par Ko-fi (`/support/`, v0.30.0).
- **Maxitriangle peut tout éditer dans WordPress.** Le texte se modifie dans l'éditeur du genre. Les artistes se gèrent par la boîte « Key artists » et par Genres → Artists. Une liste ou un artiste modifié à la main survit aux réimports.
- **Chaîne de données** (voir `data/README.md`) :
  - genres : `wikidata-build.py` → `build-groups.py` → `wikidata-build.py` ;
  - textes : `wikipedia-fetch.py` ;
  - artistes : `artists-verify.py` → `artists-photos.py` → `artists-build.py` ;
  - chansons : `listen-ids.py` → `listen-tracks.py` → `artists-build.py` ;
  - genres muets : `artists-mb.py` (MusicBrainz) → `artists-build.py` → `genre-examples.py` (vidéos à valider) → `wikidata-build.py`.
  Ce qui interroge Wikimedia tourne sur **GitHub Actions** (« Verify artists », « Artist photos », « Wikipedia leads », « Listen IDs »), parce que Wikidata bloque l'adresse des sessions Claude.
- **Banc de test** : `tools/test-local.sh`, 109 vérifications au navigateur (à la v0.29.0), une sur les exemples d'écoute après réimport et 2 sur les courriels, à faire passer avant toute version. Sont simulés : les plateformes d'écoute, l'API Deezer (en refusant l'agent « WordPress », comme le vrai) et Matomo par des mu-plugins ; YouTube par un faux `iframe_api` (`FAKE_YT` dans `smoke.mjs`).
- **Visibilité** :
  - Google Search Console est validée pour le domaine `every-genre.com` (Bing Webmaster Tools l'a importée le 25/10/2026), par un enregistrement TXT dans la zone DNS o2switch, **à ne jamais supprimer**. Le plan du site a été envoyé le 22/10/2026 ;
  - depuis la v0.15, chaque page est lisible sans script : titre, résumé, canonique vers la fiche `/about/`, aperçu de partage dessiné par genre, données structurées, favicon (section « Visibilité ») ;
  - les premiers chiffres d'indexation sont attendus dans Search Console → Indexation → Pages.
- **Page légale** `/legal/` (v0.16) : mentions légales anonymes (hébergeur o2switch), données gardées, cookies, droits, crédits. Le lien est au pied de chaque page.
- **Matomo** (extension « Matomo Analytics », hébergée sur le site, sans cookie) : IP anonymisées et conservation de 25 mois au plus, vérifiées par Maxitriangle le 23/10/2026. Bouton de refus sur la page légale. L'atlas compte chaque page vue, pas seulement la page d'arrivée.

## Ce qui attend, par ordre de maturité
1. **Relecture d'équipe** (décidée par Maxitriangle pour la fin du projet), avec quatre sources à relire :
   - les artistes choisis (`data/artists-picks.csv`) ;
   - les 453 écartés (`data/artists-rejected.csv`, avec les candidats Wikidata de chacun) ;
   - quelques « photos » qui sont une pochette ou un logo (Blumfeld, Kraftwerk) ;
   - les 45 photos écartées faute de crédit.
2. **Écoute (Listen)** : publiée en v0.10.0 (voir la dernière section). À relire en équipe : les 193 artistes trouvés parmi des homonymes (`match = name-ambiguous` dans `data/artist-songs.csv`), et les artistes très actifs dont le titre retenu est un succès récent.
3. ~~BPM~~ : abandonné, le tempo a été retiré du site en v0.30.0.
4. **Genres sans texte** : 790 (pas d'article anglais, ou seulement une section d'article). À écrire à la main ou à laisser vides.
5. **Crédit Wikipedia sur un texte réécrit** : il reste affiché tant que le champ `ga_text_source` existe. Prévoir une case dans l'écran du genre si Maxitriangle réécrit souvent.
6. **Défaut cosmétique ancien** : le titre du panneau coupe au milieu d'un mot sur les noms longs.
7. **Propositions de la communauté, suites possibles** (proposées, pas décidées ; la vérification des liens est faite en v0.14.0) :
   - remplir le nom tout seul à partir du lien collé ;
   - transformer un artiste proposé en artiste clé en un clic.
8. **Visibilité, suite du plan proposé à Maxitriangle le 22/10/2026** (dans cet ordre) :
   - ~~page LEGAL~~ : faite (v0.16.0 et v0.16.1), et les extensions CookieAdmin et FormLayer sont retirées ;
   - ~~Bing Webmaster Tools~~ : fait le 25/10/2026, importé depuis Search Console. Bing alimente aussi DuckDuckGo, Yahoo, et la recherche de ChatGPT et de Copilot ;
   - dans quelques jours, regarder avec Maxitriangle les premiers chiffres de Search Console et de Matomo (genres les plus consultés) ;
   - faire connaître le site : Reddit (r/InternetIsBeautiful, r/LetsTalkMusic, forums de scènes), Show HN, Product Hunt, newsletters musique ou design. L'angle : Every Noise at Once a fermé fin 2023 ;
   - ~~page ABOUT~~ : faite (v0.28.0), texte à relire par Maxitriangle ;
   - plus tard : les 790 genres sans texte.
9. **Contact, facultatif** : répondre depuis Gmail sous le nom `contact@every-genre.com` (Gmail → « Envoyer des e-mails en tant que », avec le serveur SMTP d'o2switch).
10. **Genre City, le mini-jeu : en pause** (décision de Maxitriangle, 27/10/2026). Trois prototypes faits les 25 et 26/10, sources dans `prototypes/genre-city/` (hors extension), détail dans la dernière section. Ce que Maxitriangle a retenu, si on y revient :
   - **à garder** : la rue d'Electronic City du croquis (pixel art de nuit, néons, pluie), les tours à ascenseur, la taille actuelle des personnages, les kiosques qu'on lit sans entrer ;
   - **refusé** : la grande place en hub, les personnages « adultes » ou en silhouettes, les arches vers des quartiers en plein air, trop de personnages et d'objets ;
   - **pas convaincu** : l'ensemble (« trop ambitieux », « le résultat ne me convient pas ») ; la navigation restait plus proche d'un couloir que d'une ville, malgré les quartiers en étoile ;
   - **idée à garder** : la musique réelle via les extraits Deezer, en fondu selon la proximité ; le son généré n'a pas été jugé ;
   - **avant de reprendre** : repartir du besoin (faire découvrir des genres de façon ludique) plutôt que du jeu, et envisager plus petit, par exemple une seule rue explorable ou un mode promenade dans une branche.

11. ~~Comptes utilisateurs~~ : faits (v0.21.0, My atlas en v0.29.0). Reste possible : Apple Music pour écouter en entier avec son abonnement, si Maxitriangle le veut.
12. **Exemples d'écoute à valider** : 488 genres attendent une décision dans Genres → Listening examples (v0.17.0), au rythme de Maxitriangle. 90 genres n'ont aucune proposition.
13. **Améliorations d'UX du lecteur** : Maxitriangle en a en tête, « plus tard ». Les lui demander. Pistes de mon côté :
   - un bouton LISTEN sur les tuiles de l'accueil ;
   - surligner sur la carte le genre en cours ;
   - une étiquette « AD » pendant les pubs YouTube, que l'API ne signale pas de façon fiable.
14. **Photos des 451 artistes venus de MusicBrainz** : aucune. `artists-photos.py` ne lit que `artists.csv`, et il faudrait l'étendre à `artists-mb.csv` (GitHub Actions, Commons).
15. **Banc** : la vérification « pas d'éclair » (version sans script) échoue parfois par lenteur. À surveiller.
16. **E-mails** : ticket ouvert chez o2switch le 03/11/2026 (section « Comptes utilisateurs »), réponse à noter ici.

## Pour publier une nouvelle version (rappel)
1. Banc vert.
2. Monter la version (`genre-atlas.php` aux deux endroits, et `readme.txt`).
3. Ouvrir une PR depuis la branche de session. Maxitriangle la fusionne, puis lance Actions → Release → Run workflow.
4. Il met à jour dans Extensions, puis réimporte `genre-import.csv` et `artist-import.csv` (Genres → Import CSV), dans cet ordre, si les données ont changé.

## Ce qu'il ne faut pas réapprendre
- **Inventorier ce qu'une page charge** : ne pas se fier aux chemins `wp-content/plugins/…`. Un extrait peut les écrire échappés (`matomo\/matomo.js`), et Matomo est passé inaperçu ainsi. Chercher aussi `_paq`, `gtag`, `fbq`, les scripts en ligne, et les `Set-Cookie`.
- **Après la fusion d'une PR**, repartir de `main` sur la branche de session (`git checkout -B <branche> origin/main`). La branche distante étant déjà contenue dans `main`, un `git push` normal suffit ; le push forcé est refusé dans ces sessions.
- **Ne jamais arrêter un serveur avec `pkill -f "php -S …"`** : la commande tue le shell qui la lance. Garder le PID (`php -S … & SP=$!`), puis `kill $SP`.
- **Matomo** : un refus (`optUserOut`) pose le cookie `mtm_consent_removed` même en mode sans cookie. C'est admis, puisqu'il n'est posé qu'à la demande du visiteur, et la page légale le cite.
- **Wikimedia bloque les sessions Claude** (429 et 403 « robot policy » sur Wikidata ; Wikipedia répond). Tout ce qui interroge Wikidata ou Commons passe par un workflow GitHub Actions qui commite son résultat sur la branche.
- **`wp_localize_script` transmet tout en chaîne**, et `"0"` est vrai en JavaScript : comparer avec `Number(x) === 1`.
- Pour attendre un processus, `pgrep -f "[a]rtists-verify"` : sans les crochets, le motif se trouve lui-même et tue ou bloque le shell.
- Toute liste d'identifiants Wikidata écrite de mémoire doit être vérifiée contre ses libellés avant usage.
- Le dépôt est **public** (constaté le 24/12/2026 ; il était privé au début), et l'extension y lit ses mises à jour sans se connecter : le repasser en privé les arrêterait. **Ne rien y écrire de personnel** : ni nom, ni adresse e-mail privée ou professionnelle, ni identifiant d'hébergement. La page légale repose sur l'anonymat de l'éditeur.
- Après une modification des groupes, **deux étapes chez lui** : mettre à jour l'extension *et* réimporter le CSV. La première seule ne change rien, les libellés vivent dans les données.
- Le dossier de captures du banc de test est **reconstruit à chaque exécution** : une capture ad hoc est perdue au passage suivant.
- Un serveur PHP lancé dans un appel Bash **ne survit pas** à la fin de cet appel, et un serveur lancé en tâche de fond n'est pas joignable par le navigateur Playwright (contexte réseau séparé). Serveur et navigateur doivent tourner dans le même appel, comme le fait `test-local.sh`.
- `pkill -f "php -S …"` **tue le shell appelant**, dont la ligne de commande contient le motif.
- **Un import ne touche qu'aux lignes présentes dans le fichier.** Un genre supprimé d'une version du CSV reste sur le site avec son ancien parent et ses anciennes métadonnées, et aucun réimport ne le rattrape. En cas de comportement inexplicable, comparer les identifiants Wikidata du site avec ceux du CSV courant.
- **Un compteur sans les noms ne sert à rien.** Le premier avertissement disait « 3 genres have no group » sans les nommer : un aller-retour perdu. Tout diagnostic destiné à Maxitriangle doit nommer les objets en cause et donner un lien vers chacun.

## Ce qui a été fait
- Le dépôt a été remis à plat : le dépôt manuel depuis le Finder avait tout placé dans `genre-atlas-depot-complet_1/`, où la fabrication du zip ne trouvait pas `genre-atlas/`.
- `.github/workflows/release.yml` est en place. Le droit « workflows » ne manquait pas.
- Le workflow se lance aussi à la main (onglet Actions → Release → « Run workflow ») : depuis une session Claude, le push d'un tag est refusé par GitHub (403), seules les branches passent. Lancé à la main, le workflow lit la version du plugin, crée le tag et publie.
- v0.2.0 publiée, puis v0.2.1, v0.2.2 et v0.2.3.

## Deux pièges rencontrés, à ne pas réapprendre
1. **Installer le bon fichier.** Sur la page d'une release, `genre-atlas.zip` (section « Assets ») est le bon ; « Source code (zip) » ne s'installe pas. Surtout : un ancien `genre-atlas.zip` traînant dans le dossier Téléchargements se réinstalle sans erreur et sans rien changer — WordPress affiche un succès, la version ne bouge pas. Faire le ménage avant, ou donner à Maxitriangle le lien de téléchargement direct.
2. **Bug corrigé en 0.2.2.** Le bouton « Vérifier à nouveau » restait sans effet : le cache de 6 h était vidé *après* que WordPress avait déjà lu la réponse. Core accroche `wp_update_plugins()` sur `load-update-core.php` en priorité 10 depuis `wp-includes/update.php`, chargé bien avant les extensions. La suppression du cache est passée en priorité 1.

## Banc de test local
`tools/test-local.sh` existe maintenant et **doit tourner avant chaque publication**. Il monte un WordPress jetable hors du dépôt, installe l'extension, importe les 406 genres et parcourt les six écrans au navigateur. La v0.2.3 y passe les 9 vérifications sans une erreur PHP.

Le contournement qui rend ça possible : `wordpress.org` est bloqué depuis les sessions Claude, mais `git clone` de `WordPress/WordPress` et de `WordPress/sqlite-database-integration` passe. WP-CLI n'est pas installable (l'API GitHub est limitée aux dépôts attachés), donc le script appelle `Genre_Atlas_Importer::import()` directement plutôt que `wp genre-atlas import` — cette commande WP-CLI reste donc non testée.

Deux détails à ne pas réapprendre : les règles de réécriture doivent être reconstruites dans une requête PHP séparée de celle qui change la structure des permaliens, sinon `/genre/` renvoie 404 ; et le serveur PHP intégré n'a pas de réécriture d'URL, d'où `router.php`.

## Regroupement des branches larges (v0.3.0)
Fait. Au-delà de 40 sous-genres la carte montre des groupes, pas des genres : le label `ga_group` du genre s'il est renseigné, sa décennie sinon. Le repli par décennie rend la branche lisible avant tout travail éditorial. Écran de saisie : Genres → Groups.

Les groupes sont une couche d'affichage, pas de la taxonomie : chaque nœud garde un parent réel (pour son permalien) et un parent d'affichage (pour la lignée), donc un genre atteint par un groupe garde son adresse. Ils sont exclus de la recherche et du compte de genres.

## Suite
Reste au cadrage (`docs/cadrage-mvp.md`, « Reste à faire ») : saisie des BPM et des descriptions, autres familles, réglages de forme et couleur par famille.

Les deux blocages qui tenaient les autres familles sont levés : la chaîne Wikidata est rejouable, et la question Metal / Punk est tranchée. Les 13 familles sont en place en v0.4.0 (voir ci-dessous).

## Chaîne Wikidata rejouable (21/09/2026)
Les cinq extraits SPARQL que lit `wikidata-build-electronic.py` sont maintenant dans `data/` (`a_labels`, `b_parents`, `c_inception`, `d_country`, `e_mb`, 1,4 Mo), avec `data/wikidata-fetch.sh` qui les régénère. Rejouée de bout en bout, la chaîne ressort un `genre-electronic-import.csv` **identique octet pour octet** au fichier versionné : 406 lignes, 368 parents uniques, 35 arbitrages automatiques, 2 corrigés.

L'accès réseau : `query.wikidata.org` n'est pas dans la politique par défaut des sessions Claude. Maxitriangle l'ouvre dans les réglages de l'environnement → Network access « Custom » → `query.wikidata.org` dans « Allowed domains », **en cochant « Also include default list of common package managers »** sans quoi npm tombe et le banc de test ne s'installe plus.

Trois pièges de l'endpoint Wikidata, tous traités par le script :
1. **Une requête qui dépasse le délai renvoie quand même 200.** Le serveur streame les lignes déjà calculées, puis colle une trace Java Blazegraph à la fin du même corps. Le fichier a l'air valide et la construction casse plus loin sur une ligne à un seul champ. Le script n'accepte donc une réponse qu'après l'avoir relue en CSV avec le bon nombre de colonnes.
2. **502 et 429 sont fréquents** aux heures chargées, `a_labels` en particulier. Cinq tentatives avec des pauses qui doublent.
3. **`wikipedia_links` compte tous les liens Wikimedia**, pas seulement Wikipédia (`wikibase:sitelinks`, pas un `COUNT` sur `wikiGroup "wikipedia"`). Compter Wikipédia seul donne des valeurs plus basses sur 44 genres et ne reproduit plus le fichier d'origine. Cette colonne ne sert que d'ultime critère entre deux parents candidats.

Le script de construction a aussi été rendu déterministe : ses arbitrages passaient par l'itération d'ensembles Python, dont l'ordre change à chaque exécution, donc deux exécutions pouvaient se départager différemment. Départage final sur l'identifiant Wikidata ; vérifié sur trois graines de hachage. Il lit ses extraits à côté de lui et non dans le dossier courant, et écrit son résultat dans `data/` (il visait `/mnt/user-data/outputs/`, un reliquat de l'ancienne session).

## Les 13 familles et les territoires (v0.4.0, 21/09/2026)
L'atlas est passé d'une famille à treize, et de 406 à **1 630 genres**. Fichier d'import : `data/genre-import.csv`, construit par `data/wikidata-build.py`. Le banc de test passe ses 15 vérifications, sans erreur PHP.

**La décision de fond.** Metal et Punk restent des enfants de Rock dans l'arbre et ont quand même leur tuile sur l'accueil. Le code confondait les deux : une famille, c'était un genre sans parent, un point c'est tout. C'est pour ça que la question paraissait insoluble. Elle est désormais séparée en deux, comme l'avaient été le parent réel et le parent d'affichage pour les groupes éditoriaux.

Concrètement : un champ `ga_featured` porte le rang de la tuile, et la forme comme la couleur d'une branche remontent jusqu'à la tuile plutôt que jusqu'à la racine. Metal porte donc ses propres couleurs sans cesser d'être sous Rock, et sa tuile affiche « IN ROCK MUSIC » plutôt que de se déclarer famille. *(Ce dernier point est revenu en v0.5.0 : la tuile affiche « FAMILY » — voir plus bas.)* Le banc de test tient ce point : il trouve un territoire dans les données, vérifie que ses sous-genres affichent toujours la famille dont ils descendent, et que sa couleur diffère de celle de sa racine.

**La construction est globale, et c'est ce qui change le plus.** L'ancien script partait d'une racine et ramassait tout autour ; il ne connaissait qu'une famille, donc des genres limites étaient aspirés dans Electronic faute de mieux. Le nouveau construit l'arbre entier d'un coup puis le découpe, donc chaque genre n'a qu'une seule maison. Conséquence : **Electronic passe de 405 à 363 genres**, 42 partent ailleurs (Italo disco et Hi-NRG vers Pop, brega funk et digital cumbia vers Latin). Ce n'est pas un progrès garanti genre par genre, c'est la même heuristique appliquée à un choix plus large. Le moment était le bon : rien n'était encore curé, donc aucun travail éditorial n'a été perdu.

**Deux pièges rencontrés, à ne pas réapprendre.**
1. `art music` est l'ombrelle (classique occidental, indien, japonais, d'Asie du Sud-Est) et `classical music` est sa branche occidentale, avec 46 sous-genres. Renommer l'ombrelle « Classical music » crée deux genres du même nom, l'un dans l'autre, et WordPress fabrique une adresse en `classical-music-2`. Le libellé Wikidata est gardé.
2. La tuile affichait le nombre de groupes au lieu du nombre de sous-genres pour les familles larges (Rock annonçait 7 au lieu de 50). `parent.grouped` garde le vrai compte avant regroupement.

**Ce qui reste dehors : 481 genres reconnus (23 %)**, faute d'un parent que Wikidata leur donne — 248 isolés, 233 sous 54 racines. Parmi eux funk, ska, gospel, reggaeton, ambient, K-pop, J-pop, Afrobeat, klezmer, raï. `wikidata-build.py` les liste à chaque exécution. C'est la prochaine décision : les déclarer familles, ou leur écrire une table de rattachement sur le modèle de la table des inversions connues.

## Lisibilité de l'anneau et tuiles autonomes (v0.5.0, 22/09/2026)
Deux réglages d'affichage demandés par Maxitriangle, sans changement de données.

**L'anneau passe de 12 à 8 places** (6 à 7 aux niveaux inférieurs, où l'axe horizontal reste pris par la lignée). À 12, deux noms longs côte à côte se chevauchaient. Le cadran tourne donc plus souvent : c'est le prix assumé.

**Une tuile ferme la lignée affichée.** Metal et Punk se présentaient comme « IN ROCK MUSIC » ; ils affichent maintenant « FAMILY ». La décision de la v0.4.0 (tuile et racine sont deux choses distinctes) n'est pas défaite, elle est menée au bout : une tuile quitte aussi l'anneau de son parent. Sans ça on pouvait descendre de Rock vers Metal et voir le fil d'Ariane se réinitialiser à l'arrivée — plus déroutant que le point de départ.

Le parent réel n'est jamais touché : les adresses restent en `/genre/rock-music/metal-music/…`. Les permaliens sont hiérarchiques (`hierarchical => true`, et `url()` les construit sur `realPath`), donc un détachement réel aurait changé l'adresse de Metal, de Punk et de leurs 143 sous-genres. C'est la raison de faire la coupure à l'affichage seulement.

Effet de bord traité : les comptes des tuiles se recouvraient (Rock annonçait 291 genres dont les 61 de Metal et les 80 de Punk). Une tuile sortant de l'anneau de son parent, `count()` ne la compte plus deux fois : Rock affiche 148.

Trois points d'accroche qui se testaient sur « avoir un parent réel » et devaient passer à « être une tuile » : le centrage (`select()`, sinon le permalien d'une tuile ouvrait l'index au lieu de sa carte), le libellé FAMILY du mobile, et la capacité de l'anneau.

Une vérification du banc a dû être assouplie : regrouper et faire tourner le cadran ne s'excluent plus. Classical Music se coupe en 9 groupes alors que l'anneau en tient 7, donc la branche est regroupée *et* au cadran. Ce que le banc tient désormais, c'est que l'anneau ne dépasse jamais 8.

## Suite immédiate
Étape 3 demandée par Maxitriangle : remplacer le tri par époque par un regroupement par genre, avec un maximum de 8 sous-genres à chaque niveau. Mesuré sur les données : **36 nœuds sur 327 dépassent 8 enfants**, et les ramener à 8 demande **149 groupes intermédiaires à nommer**. Le travail est éditorial plus que technique. Le repli quand un groupe n'est pas encore nommé reste à trancher (les décennies sont écartées). `data/wikidata-build.py:199` porte encore les anciens seuils dans sa colonne `display_rule`, non lue par l'extension : à reprendre à ce moment-là, avec une reconstruction du CSV.

## Les décennies remplacées par des groupes éditoriaux (v0.6.0, 22/09/2026)
Les branches larges ne se coupent plus par décennie mais par scène, style ou région. 593 genres répartis sur les **huit** nœuds concernés.

**Le périmètre est plus petit qu'il n'y paraît.** Le regroupement ne se déclenche qu'au-delà de 40 enfants directs : seuls folk (170), Latin (91), electronic dance music (74), pop (62), hip-hop (54), rock (48), house (48) et classical (46) affichaient des décennies. Les 28 autres nœuds larges montrent déjà leurs genres avec le cadran.

**Une hypothèse testée puis abandonnée.** On a d'abord cherché si Wikidata offrait un parent plus précis que « rock music » pour ses 48 enfants, ce qui aurait approfondi l'arbre sans rien inventer. Non : 32 des 48 n'ont qu'un seul parent, et aucun n'a d'alternative située plus bas dans Rock. La platitude vient de Wikidata.

**Aucune source ne donne de taxonomie stylistique.** La « List of rock genres » de Wikipédia est alphabétique, et son propre bandeau de navigation retombe sur les décennies — exactement notre problème. Le découpage stylistique de `build-groups.py` est donc éditorial, et assumé comme tel.

**Ce qui vient des données, en revanche.** 99 à 100 % des enfants de folk et de Latin portent un second parent Wikidata qui nomme une culture ou un lieu (« Polish folk music », « music of Cuba »). Ces deux branches, les plus grosses, sont donc regroupées automatiquement par remontée de ces libellés vers des régions, pas à la main. C'est ce qui rend les 170 genres de folk traitables.

**Trois manières de revenir en arrière**, par ordre de portée :
1. Genres → Settings, décocher « Use the editorial group names » : toute branche large repasse aux décennies, sans rien réimporter et sans perdre les libellés stockés.
2. Genres → Groups : renommer ou vider un groupe à la main, genre par genre.
3. `data/genre-groups.csv` et `build-groups.py` sont versionnés à part ; la chaîne entière tourne sans eux et retombe alors sur les décennies.

**Un défaut latent corrigé au passage.** La reconstruction du CSV n'était pas reproductible : deux genres distincts s'appellent « bolero » sous Latin music et n'ont pas d'année, donc la clé de tri `(année, libellé)` les laissait à égalité et leur ordre retombait sur l'itération d'un ensemble Python. Quatre lignes bougeaient d'une exécution à l'autre. Départage final ajouté sur l'identifiant Wikidata, vérifié identique sur trois graines de hachage.

**Le second niveau a été envisagé puis écarté, au profit d'un premier niveau plus fin.** Les plus gros groupes comptaient 17 genres (Hispanic America sous folk) et 18 (Brazil, Cuba sous Latin). Mesure faite, le signal régional est épuisé à ce stade : « music of Cuba » est l'unique libellé des 18 genres cubains, et « music of Brazil » couvre 17 des 18 brésiliens. Rien ne peut donc être déduit en dessous.

En revanche ces groupes se coupent très bien par famille musicale — Cuba en son / rumba / danzón, Brazil en samba-bossa / Nordeste / pop moderne — et cette coupe tient **au même niveau**. Même lisibilité, un clic de moins, et aucun code nouveau. Folk passe à 24 groupes (le plus gros : 13, contre 17), Latin à 14 (le plus gros : 10, contre 18). Table `OVERRIDES` dans `build-groups.py`, appliquée après la remontée régionale.

Deux corrections au passage : `Philippine rondalla` était rangé dans Hispanic America par la remontée et part en Asie du Sud-Est ; `murga` et `New Mexico music` formaient chacun un groupe d'un seul membre et rejoignent Dance & Carnival et Mexico & Central America.

Le regroupement imbriqué reste possible si le besoin revient. Il demanderait de faire récurser `regroup()` dans `atlas.js` — par exemple sur un séparateur dans `ga_group` (« CUBA > SON ») — et du travail éditorial pour inventer le niveau que les données ne donnent pas.

## Le cadran supprimé (v0.7.0, 22/09/2026)
Maxitriangle signalait encore « la navigation par décennie avec des flèches » sur Rock et sur Electronic Music. Deux causes différentes :
- **Rock** : ses 9 groupes dépassaient les 8 places de l'anneau, donc le cadran revenait par-dessus le regroupement.
- **Electronic Music** : 23 enfants, sous l'ancien seuil de 40, donc aucun groupe — la carte paginait les genres triés par époque, et la légende du cadran affichait les années. D'où la lecture « par décennie ».

**La solution tient en deux changements.** Le seuil de regroupement passe de 40 à **8**, et le libellé de groupe devient un **chemin** (`EUROPE > IBERIA`) que `cut()` coupe segment par segment, récursivement. Une branche aussi large que folk se réduit donc à 6 continents, puis à des régions, sans jamais dépasser 8 nœuds.

**Le périmètre.** 36 nœuds dépassent 8 enfants. 8 étaient déjà traités en 0.6.0 ; les 28 autres représentaient 395 genres. Total : **1 020 genres portent un groupe**, contre 593 en 0.6.0.

**Le signal automatique n'existait pas pour ces 28.** Contrairement à folk et Latin (99 % de seconds parents Wikidata exploitables), leur valeur dominante est « aucun second parent ». Ces découpages — metal, jazz, blues, techno, punk, soul… — sont donc entièrement éditoriaux. Ce sont des familles qu'un connaisseur reconnaîtra, mais aucune source ne les valide.

**La capacité en profondeur passe de 7 à 8.** Elle avait été fixée à 7 par prudence en 0.5.0. Quatre nœuds ont exactement 8 enfants (metalcore, Hindustani classical music, maqāmic music, Gamelan Bali) : sous le seuil de regroupement, mais un de trop pour 7 places. Le code répartit déjà les nœuds sur deux arcs de 130° et les décale en rayon au-delà de six, donc 8 tient sans chevauchement.

**`tools/check-widths.py` est la vraie preuve.** Il rejoue l'algorithme de `cut()` sur l'arbre entier et liste tout nœud que la carte devrait encore mettre au cadran. Le banc de test l'exécute avant d'ouvrir le navigateur, qui ne parcourt qu'une poignée d'écrans. Il sort aujourd'hui « aucun nœud au-dessus de la capacité de l'anneau ».

**Réserve assumée.** Regrouper un nœud de 9 enfants en 2 groupes de 4 ou 5 ajoute un clic et un libellé inventé pour peu de gain. C'était le prix à payer pour supprimer les flèches partout, ce que Maxitriangle a demandé deux fois. Le seuil `GROUP_LIMIT` dans `atlas.js` se remonte en une ligne si l'usage donne tort.

## Plus aucune date, nulle part (v0.7.1, 22/09/2026)
Maxitriangle tombe sur « THE ISLANDS » découpé en « 1850S » et « UNDATED ». Le repli par décennie était toujours là, et il se déclenchait partout où un groupe dépassait 8 membres sans troisième segment de chemin.

**Trois corrections, dans cet ordre d'importance.**

1. **Le repli n'est plus la décennie mais l'ordre alphabétique** (`alphaBuckets` dans `atlas.js`). C'est le garde-fou : même si un chemin éditorial manque à l'avenir, une date ne peut plus réapparaître. `decade()` est supprimée du code.
2. **18 groupes ont reçu un troisième segment** (table `DEEP` dans `build-groups.py`), pour que le repli ne serve jamais. `THE ISLANDS` se coupe en Haïti / Porto Rico et Hispaniola, `KEYBOARD FORMS` en contrepoint / pièces de caractère, etc.
3. **Le tri par époque est remplacé par l'ordre alphabétique** (`byName`), et le libellé « SUBGENRES — BY EPOCH » devient « SUBGENRES — A TO Z ». C'était une demande de la première conversation, restée non traitée : trier par année est encore une classification par date. L'année reste affichée comme métadonnée sous un nœud, ce qui est autre chose.

**Un trou dans la vérification, corrigé.** `tools/check-widths.py` annonçait « aucun cadran » alors que trois groupes (SOUTH ASIA, SOUTHEAST ASIA, KEYBOARD FORMS) montraient bien 10 nœuds. Il ne contrôlait que la largeur, ignorait la valeur de retour de ses appels récursifs, et ne disait rien quand le repli ne produisait qu'un seul groupe. Il signale désormais les deux choses : un nœud trop large, et un nœud que le chemin éditorial ne sait pas couper. Il sort en erreur, donc le banc de test s'arrête.

## L'extension à jour avec un CSV périmé (v0.7.2, 22/09/2026)
Maxitriangle voit des groupes nommés « S–W » sous Electronic Music. Diagnostic : **extension en 0.7.1, fichier de données en 0.6.0**. Les libellés de groupe vivent dans les données ; sans eux le front retombe sur le repli alphabétique ajouté la veille. Rejoué sur le CSV de la 0.6.0, l'algorithme produit 46 nœuds coupés alphabétiquement, dont Electronic Music en `A–E | E–M | M–W`.

Le vrai défaut n'est pas là : **rien ne signalait cet état**. L'atlas se dégradait silencieusement.

**Ce que la 0.7.2 ajoute.** Un avertissement sur les écrans Genres dès qu'un genre situé sous une branche de plus de 8 sous-genres n'a pas de groupe, avec la marche à suivre. Vérifié dans les deux sens sur le site de test : 0 avec les données complètes, 23 après avoir vidé les groupes d'Electronic Music.

**Trois seuils restés à 40 côté admin, corrigés au passage.** L'écran Genres → Groups ne listait que les branches de plus de 40 sous-genres : Maxitriangle ne pouvait donc éditer que 8 des 36 branches concernées. La colonne de la liste affichait encore « (dial) » de 9 à 40. Et le compteur de groupes suivait l'ancien repli par décennie plutôt que le premier segment du chemin.

**Un piège de comptage à ne pas réapprendre.** Une tuile quitte l'anneau de son parent, donc elle n'a pas besoin de groupe : Metal et Punk n'en ont pas. Le premier jet de l'avertissement les comptait et criait au loup sur des données parfaites. Les trois requêtes partagent désormais `genre_atlas_on_ring_sql()`, qui exclut les tuiles. La règle : **tout comptage d'enfants côté admin doit exclure les tuiles**, comme le fait la carte.

L'écran Groups triait encore par époque et listait les tuiles ; il est passé à l'ordre alphabétique, sur les seuls enfants de l'anneau.

## Trois résidus d'un ancien import cassaient toute une branche (v0.7.3, 22/09/2026)
Maxitriangle réimporte le CSV et voit encore des libellés alphabétiques, avec l'avertissement « 3 genres have no group ».

**Les trois genres.** `space ambient`, `tribal ambient` et `maloya électronique`, enfants directs d'Electronic Music. Ils viennent du fichier `genre-electronic-import.csv` de la v0.3.0 et **ne sont plus dans le fichier actuel** : six genres de cet ancien fichier ont disparu quand la chaîne est passée en construction globale (v0.4.0), parce que leur parent choisi est sorti de l'atlas — `ambient music` fait partie des 481 laissés dehors. Un import ne peut donc pas les atteindre : l'importeur ne touche qu'aux lignes présentes dans le fichier.

Les trois autres (`mega funk`, `J-euro`, `dungeon chip`) sont sous des parents étroits et ne déclenchaient rien.

**Le vrai défaut était dans `cut()`.** Il exigeait que *tous* les enfants aient un segment de chemin, sinon toute la branche basculait en alphabétique. Trois résidus suffisaient donc à annuler le regroupement des 23 autres. Désormais un genre sans groupe **reste à côté des groupes** : Electronic Music affiche 4 groupes + 3 genres isolés = 7 nœuds. Le repli alphabétique ne sert que si le total dépasse encore l'anneau. Vérifié sur un CSV reconstituant exactement cette situation.

**L'avertissement nomme maintenant les genres**, avec un lien d'édition et leur parent. Un compteur seul ne permettait pas d'agir — c'est ce qui a fait perdre un aller-retour.

**À retenir.** Un site qui a connu plusieurs versions du fichier d'import peut contenir des genres qu'aucun import ne met plus à jour. Ils restent avec leur ancien parent et leurs anciennes métadonnées. Si un comportement inexplicable apparaît, comparer les identifiants Wikidata du site avec ceux du CSV courant.

## Rock et Latin regroupés autrement (23/09/2026, données seules)
Premières contestations de Maxitriangle, toutes deux dans `build-groups.py`. Aucune nouvelle version de l'extension : il suffit de réimporter `genre-import.csv`.

**Rock.** « POP, NEW WAVE & ALTERNATIVE » est coupé en « POP ROCK » (pop rock, comedy rock, Christian rock) et « NEW WAVE & ALTERNATIVE » (new wave, alternative rock). Pour rester à 8 groupes, « PSYCHEDELIC & EXPERIMENTAL » (ex-« PSYCHEDELIC & ART ROCK ») et « PROGRESSIVE & THEATRICAL » passent sous un même premier niveau, « ART & PROGRESSIVE ROCK ».

**Latin.** « ACROSS LATIN AMERICA » disparaît : chacun de ses 7 genres rejoint son pays. Dembow → Puerto Rico, Hispaniola & the Coast ; bolero (cubain) → Danzón & Ballroom ; guarania et avanzada → Southern Cone (Paraguay) ; onda nueva → « COLOMBIA & VENEZUELA » (ex-« COLOMBIA ») ; tamborera (Panama) et tropicanibalismo (Mexique, pays de rattachement à confirmer) → Mexico & Central America. Ce dernier montant à 9, il reçoit un troisième segment : MEXICO / CENTRAL AMERICA.

**Piège : deux genres s'appellent « bolero » sous Latin** (cubain Q15830404, espagnol Q489913). Les listes d'`OVERRIDES` acceptent désormais un identifiant Wikidata à la place d'un nom, pour viser l'un sans l'autre.

**Tranché ensuite.** « ROCK AND ROLL ERA » portait un libellé d'époque : renommé « ROCK AND ROLL & GARAGE » avec l'accord de Maxitriangle.

Le banc de test passe ses 16 vérifications, `check-widths.py` ne signale rien.

## Les 481 genres dehors rattachés à la main (23/09/2026, données seules)
Décision de Maxitriangle : pas de nouvelle famille, un parent existant pour chacun. L'atlas passe de **1 630 à 2 098 genres**, et 1 327 portent un groupe (40 branches larges).

**Le tableau.** `data/genre-attach.csv`, une ligne par genre, 330 lignes : 292 `attach`, 25 `regroup` (des genres déjà présents qui changent de groupe pour faire de la place), 13 `leave out`. La colonne `reason` est en français, pour la relecture. Rattacher une racine fait entrer sa descendance, donc 302 racines suffisent pour 468 genres. `wikidata-build.py` lit le parent, `build-groups.py` lit le groupe, et le groupe du tableau l'emporte sur tout le reste. Chaîne : `wikidata-build.py`, `build-groups.py`, puis `wikidata-build.py` à nouveau.

**Où c'est allé, en gros.**
- Pop : un 8ᵉ groupe « AFRICAN POP » (Afrique de l'Ouest, centrale, de l'Est, australe, océan Indien, découpés par pays). « POP AROUND THE WORLD » est refait : Moyen-Orient et Maghreb, Asie du Sud, Asie du Sud-Est, Russie et Asie centrale. « EAST ASIAN POP » se coupe en Japon, Corée, pop sinophone.
- Folk : genres traditionnels ; nouveaux sous-groupes NORDIC COUNTRIES, CENTRAL ASIA & THE CAUCASUS, THE MALAY WORLD, LOUISIANA, EAST AFRICA & THE HORN, et Océanie en trois.
- Art music : trois nouveaux groupes, SACRED TRADITIONS (chrétienne, juive, islamique et soufie, hindoue-bouddhiste-taoïste), STAGE & CABARET, BANDS & MARCHES.
- Latin : les Caraïbes non hispaniques (zouk, soca, calypso, Suriname…) sous « THE WIDER CARIBBEAN » (ex-« THE ISLANDS »), reggaeton avec Porto Rico, funk brésilien sous Brazil.
- Reggae (ska, rocksteady, mento, dub), R&B (funk, gospel), électronique (ambient, vaporwave), jazz (ragtime, easy listening, acid jazz).

**Choix discutables, signalés à Maxitriangle.** Les Caraïbes anglophones et francophones rangées sous Latin ; le théâtre musical et les fanfares sous Art music ; les regroupements du funk brésilien (connaissance limitée) ; `puxa` sans pays chez Wikidata.

**Un piège de script.** `wikidata-build.py` écrit dans `sys.argv[1]` s'il existe. Exécuté par `runpy` depuis un autre script, il écrase le premier argument de ce script. Remettre `sys.argv = ['x']` avant.

Le banc de test passe ses 16 vérifications, `check-widths.py` ne signale rien.

## Fiches genre : maquette validée et artistes choisis (23/09/2026)
Maquette validée par Maxitriangle : https://claude.ai/artifact/3dzMxxCMFJxLS3zxYeVxAX (décisions dans `docs/cadrage-mvp.md`, section « Fiche genre »). Rien n'est encore codé dans l'extension.

**Artistes.** Maxitriangle a demandé tous les genres d'un coup ; la relecture se fera en équipe à la fin du projet. `data/artists-picks.csv` : 1 462 genres sur 2 098 ont 1 à 8 artistes (456 en ont 8), 6 000 noms distincts, 636 genres vides. Choisis par dix sous-agents Claude en parallèle, de mémoire, avec consigne de laisser vide plutôt que deviner. La sélection de l'alternative rock est celle de la maquette.

**Pourquoi de mémoire et pas depuis Wikidata.** Le jour même, Wikidata limitait à une requête par minute (« rule created during active wdqs outage ») : `artists-fetch.py` aurait pris ~35 h. Wikimedia refuse aussi par intermittence l'API et Commons avec des 429 (« robot policy »). Ne jamais compter sur un accès Wikimedia soutenu depuis ces sessions : cache, reprise, lenteur.

**Reste à faire, dans l'ordre.**
1. Finir `artists-verify.py`. Il écarte tout nom qui n'est pas une personne musicienne ou un groupe sur Wikidata et liste les rejets dans `artists-rejected.csv`. **Il tourne sur GitHub Actions** (`.github/workflows/artists.yml`, « Verify artists ») : depuis une session Claude, Wikimedia a fini par répondre 403 « robot policy » à toutes les requêtes. Le cache passe d'une exécution à l'autre (actions/cache) ; une exécution coupée se relance (onglet Actions → Verify artists → Re-run, ou « Run workflow » depuis `main`) et reprend. Le workflow commite lui-même `artists.csv`, `genre-artists.csv` et `artists-rejected.csv` quand il a fini.
2. Photos : vignettes Commons en 330 px, tramées en masque 1 bit (voir la maquette), crédits via l'API Commons `extmetadata` par lots de 50.
3. Descriptions : premier paragraphe Wikipédia (REST `page/summary`), avec User-Agent identifié.
4. L'extension : CPT `artist`, champs de fiche, vue plein écran avec adresse propre, bouton OPEN DOSSIER.

**Piège rencontré.** `pkill -f artists-verify.py` a encore tué le shell appelant, comme noté plus haut pour `php -S` — et `pgrep -f` dans une boucle `kill` aussi, pour la même raison. Mettre une classe de caractères dans le motif pour qu'il ne se reconnaisse pas lui-même : `pgrep -f "[a]rtists-verify"`.

## La fiche genre dans l'extension (v0.8.0, 23/09/2026)
Publiée sans artistes ni descriptions, à la demande de Maxitriangle, pour voir la mise en page sur le vrai site. Ce qu'elle montre déjà : glyphe, nom, famille et niveau, origine, époque, tempo, nombre de sous-genres et de descendants, lignée (avec le groupe éditorial en pointillé), sous-genres réels A→Z, liens Wikidata et MusicBrainz. Une section sans données n'est pas affichée : Overview et Key Artists apparaîtront seules quand les données arriveront.

**Adresse.** `/genre/…/alternative-rock/about/`, par une règle de réécriture placée avant celle du type de contenu (sinon « about » est lu comme un sous-genre). Les règles sont reconstruites une fois par version (`genre_atlas_rules`), parce qu'une mise à jour depuis Extensions n'est pas une activation.

**Données.** Rien de plus dans l'arbre que tout visiteur télécharge : la fiche appelle `/wp-json/genre-atlas/v1/genre/<id>` (description découpée en paragraphes, identifiants, `artists` vide pour l'instant). Le premier paragraphe sert de chapeau, les suivants d'Overview.

**Navigation.** OPEN DOSSIER en plein au-dessus de CENTRE ON (passé en contour) dans le panneau, et sur mobile. Retour : bouton MAP, touche Échap, ou le bouton retour du navigateur ; quand la fiche a été ouverte depuis la carte, fermer revient en arrière dans l'historique et la carte réapparaît telle quelle. Les groupes éditoriaux n'ont pas de fiche.

**Piège.** `wp_localize_script` transmet toutes les valeurs en chaînes : `"0"` est vrai en JavaScript, et toutes les pages de genre s'ouvraient sur la fiche. Toujours convertir (`Number(CFG.about) === 1`).

Le banc passe 23 vérifications, dont 7 sur la fiche (ordre des boutons, adresse, sous-genres, Échap, accès direct, groupe sans fiche, largeur mobile).

## Artistes vérifiés (23/09/2026, soir)
Le workflow « Verify artists » a fini (deux exécutions : la première a rempli le cache, la seconde l'a terminé et a commité). Sur 6 000 noms : **5 529 confirmés** (3 134 personnes, 2 395 groupes), **451 écartés** (`data/artists-rejected.csv`), **4 074 avec une photo Commons** (74 %). 1 432 genres gardent au moins un artiste ; 30 genres ont perdu tous les leurs.

Contrôle : les artistes connus pointent vers la bonne fiche (Nirvana Q11649, U2 Q396, Queen Q15862, Khaled, BTS…) et un tirage au hasard est cohérent.

**Les rejets ne sont pas tous des erreurs de sélection.** Une partie sont des noms ambigus que la recherche ne départage pas (« ABC », « AZ », « 67 », « Arena »). Mais on y trouve aussi de vrais groupes (Agnostic Front, American Football, Arashi, Anti Cimex) : `kind()` est trop strict sur le type Wikidata, ou la recherche ne les a pas classés dans ses 7 premiers résultats. Seconde passe à prévoir, plus tolérante, sur les seuls rejets.

L'année affichée pour une personne est le début d'activité (P2031) ou, à défaut, la naissance (P569) ; le pays, P495 puis la nationalité P27 — parfois anachronique (un musicien de 1898 « People's Republic of China »).

## Vérification des artistes, reprise en sept passes (24/09/2026)
La première passe acceptait des erreurs. Corrigées une à une dans `artists-verify.py`, chaque passe relancée sur GitHub Actions (quelques minutes grâce au cache) :
1. **Types « groupe » faux.** La liste écrite de mémoire contenait « record label », « musical work/composition », un orchestre, un pèlerinage et une rivière : labels et albums passaient pour des groupes. Liste vérifiée contre les libellés Wikidata, commentée ID par ID. Idem pour les métiers (peintre, graveur, danseur, dirigeant retirés).
2. **Sous-classes de groupe** (« hardcore punk band », « idol group ») : lues via P279.
3. **Description de recherche** (« Japanese idol group », « Cuban singer ») : acceptée, mais une fiche reconnue par ses déclarations passe toujours avant.
4. **Genre P136** : ne compte que s'il est un des genres de l'atlas (les peintres ont un genre : Picasso via le cubisme).
5. **Nom exact** : la recherche renvoie aussi les noms qui commencent pareil (« Jesu » → Jésus-Christ, puis Jesús Franco). Seule une égalité avec un libellé ou un alias compte, sans accents, ponctuation, apostrophes ni « The ».
6. Le texte « matched » de la recherche n'est pas fiable : on compare aussi le libellé affiché et, pour les candidats musiciens, **tous les libellés et alias dans toutes les langues** (« Mario Bauzá » est un alias de Mario Bauzá Cárdenas).

**Résultat final.** 5 529 artistes confirmés (3 115 personnes, 2 414 groupes), 453 écartés, 4 081 avec photo, 1 437 genres avec au moins un artiste (348 en ont 8). Par rapport à la première passe : même total, mais **79 fiches fausses remplacées par 79 justes** (sortis : George W. Bush, Jésus-Christ, Picasso, Warner Music Group, des chansons et albums, des acteurs ; entrés : Agnostic Front, Arashi, Boyz II Men, Bad Religion sur la bonne fiche…).

**Ce qui reste écarté** (`artists-rejected.csv`, chaque ligne liste ce que Wikidata proposait) : noms absents de Wikidata, noms trop ambigus (ABC, AZ, Arena), et quelques translittérations (« Ahmed Adaweya » pour Ahmad Adaweyyah). À traiter à la relecture d'équipe, pas par un assouplissement supplémentaire.

**À retenir.** Toute liste d'identifiants Wikidata écrite de mémoire doit être vérifiée contre ses libellés avant usage. Et comparer une passe à la précédente (entrés / sortis, triés par notoriété) est ce qui a révélé chaque erreur.

## Photos des artistes tramées (24/09/2026)
`data/artists-photos.py`, lancé par le workflow « Artist photos » (1 h 38 sur GitHub Actions, un seul passage). Chaque photo Commons est prise en vignette 330 px, recadrée au carré (le haut pour un portrait), puis tramée en 132 px (Bayer 8×8, 1 bit). Elle est enregistrée comme masque PNG (`data/masks/<QID>.png`, 2 Ko en moyenne, 7,7 Mo pour tout le lot) que le site colorera avec la couleur de la famille.

**Résultat.** 4 036 masques sur 4 081 photos. 45 sont écartées faute d'auteur ou de licence lisible, aucune image illisible. Licences : domaine public 894, CC BY-SA 3.0 737, CC BY-SA 4.0 655, CC BY 2.0 627, puis les autres CC. `data/artist-photos.csv` porte fichier, auteur, licence et lien pour la ligne de crédit.

**Corrigé après coup.** 185 auteurs étaient écrits deux fois (« Unknown authorUnknown author », un modèle Commons répète le nom en caché). Dédoublonnés dans le CSV et dans le script.

**Rendu jugé sur une planche de 40 masques colorés.** Les portraits et photos de scène se lisent bien. Quelques « photos » Wikidata sont en fait une pochette ou un logo (Blumfeld, une enseigne pour Kraftwerk) : à trier à la relecture d'équipe. `artist-photos.csv` permet de retirer une image sans rien relancer.

**Livraison au site, prévue pour l'étape 4.** Le dépôt étant privé, les masques partiront dans l'extension (assets), avec le CPT `artist`.

## Introductions Wikipedia (24/09/2026, pas encore publié)
`data/wikipedia-fetch.py`, lancé par le workflow « Wikipedia leads » (quelques minutes). Sur 2 098 genres :
- **1 308 textes** ;
- 664 genres sans article anglais ;
- 104 dont le lien renvoie à une section d'un article plus large, écartés parce que l'introduction décrirait un autre genre ;
- 21 écartés parce qu'ils partageaient un article avec un autre genre (hard techno recevait le texte de Hardcore) : l'article va au genre qui porte son nom, sinon au plus haut dans l'arbre ;
- 1 page d'homonymie.

Les textes gardent des paragraphes entiers, 1 200 caractères au plus (médiane 633).

**Dans l'extension.**
- L'importeur lit `description` et ne remplit que les genres dont le contenu est vide ; un texte écrit à la main n'est jamais remplacé (vérifié par un réimport).
- Il pose `ga_text_source = wikipedia` et `ga_wikipedia` (titre de l'article).
- La fiche affiche « TEXT FROM WIKIPEDIA · CC BY-SA 4.0 » sous le dernier paragraphe, et le lien WIKIPEDIA en tête des sources.
- Nouvelle vérification au banc : 24 au total.

**Poids de l'arbre.** Chaque page charge l'arbre entier, et avec les textes il passait de ~215 à 635 Ko. L'extrait du panneau (`d`) est ramené de 320 à 160 caractères : 444 Ko, 137 Ko compressé.

**À savoir.** Si Maxitriangle réécrit entièrement un texte venu de Wikipedia, la mention de crédit reste. Elle est juste tant que le texte en est adapté ; pour la retirer, il faut supprimer le champ `ga_text_source` du genre. Une case dans l'écran du genre sera à prévoir si le cas se présente souvent.

## Artistes clés dans l'extension (v0.9.0, 24/09/2026)
Version unique pour les introductions Wikipedia et les artistes, décision de Maxitriangle : un seul import à refaire.

**Données.**
- `data/artists-build.py` écrit `artist-import.csv` : 5 529 artistes, 4 036 avec photo, 7 180 liens genre → artiste, 1 437 genres servis.
- Les masques ont quitté `data/masks` pour `genre-atlas/assets/masks` : le dépôt étant privé, l'extension les sert elle-même (zip ~8 Mo de plus). `artists-photos.py` et son workflow écrivent désormais là.

**Modèle WordPress.**
- Type `ga_artist` (préfixé pour ne pas heurter un thème qui aurait son `artist`), non public, rangé sous Genres → Artists. Champs : Wikidata, kind, start, country, et les quatre champs de crédit photo.
- Enregistrer un artiste à la main le passe en `reviewed` : un réimport ne l'écrase plus.
- Chaque genre porte `ga_artists` (IDs des artistes, dans l'ordre de l'import). Une boîte « Key artists » sur l'écran du genre permet de retirer (case à cocher) et d'ajouter (nom complété parmi les artistes connus ; un nom inconnu crée l'artiste). Modifier la liste pose `ga_artists_edited`, et le réimport garde alors la liste de Maxitriangle.
- L'écran Import CSV reconnaît le fichier d'artistes à sa colonne `genres`. Ordre : genres, puis artistes.

**Fiche.**
- Section KEY ARTISTS de la maquette : 4 colonnes (2 sur mobile), 8 au plus, de A à Z (« The » ignoré).
- Masque coloré par `--fam`. Crédit « PHOTO: auteur · licence » avec des liens vers la page Commons et la licence.
- Sans crédit ou sans masque, l'artiste s'affiche avec une case hachurée « NO PHOTO ».
- Le bouton lecture et le bloc Listen de la maquette attendent le choix du service d'écoute : pas de bouton qui ne fait rien.

**Banc** : 26 vérifications, dont l'import des artistes (qui fait échouer le banc s'il rate), l'ordre A → Z, et une vérification que chaque photo a son crédit et que son masque répond en 200. Vérifié aussi à la main : retrait, ajout, puis réimport qui garde la liste modifiée.

## Section Listen (v0.10.0, publiée le 30/09/2026)
Choix de Maxitriangle : une section sous KEY ARTISTS, une chanson par artiste clé (8 au plus), lecture de toute la liste sur YouTube, et un lien Spotify, Deezer et YouTube sur chaque titre. La chanson est choisie automatiquement : le titre le plus écouté de l'artiste sur Deezer. Elle reste modifiable à la main.

**Pourquoi pas de vraies playlists Spotify ou Deezer.** Il en faudrait une par genre (~1 400 par service), créées sur un compte par leur API et tenues à jour. De plus, Spotify a restreint son API pour les petits projets. YouTube, lui, sait enchaîner une liste de vidéos dans un lecteur intégré sans aucun compte : c'est le seul « tout lire » possible sans compte.

**Données.**
- `listen-ids.py` (GitHub Actions « Listen IDs ») lit sur Wikidata l'identifiant Deezer (P2722), Spotify (P1902) et de chaîne YouTube (P2397) de chaque artiste → `artist-streaming.csv`. Deezer est connu pour 2 527 artistes sur 5 529.
- `listen-tracks.py` tourne dans la session : l'API Deezer et la recherche YouTube y répondent. Il faut environ 2 h 15 à 4 fils ; le cache `.listen-cache.json` permet de reprendre après la limite de 2 h d'une tâche de fond. Il écrit `artist-songs.csv`.
- **Règles**, chacune ajoutée après une erreur vue sur un échantillon :
  - l'artiste Deezer est celui de Wikidata, sinon le nom exact ;
  - la chanson est celle au meilleur `rank` Deezer, un score de fond. L'ordre de la liste « top » suit les écoutes de la semaine : Madonna sortait « Danceteria Afterhours », elle sort maintenant « La Isla Bonita » ;
  - pas de live, remix, démo, karaoké, ni de titre de plus de 80 caractères (les compilations classiques du genre « …Great for Baby's Brain ») ;
  - le nom du compositeur est retiré en tête de titre ;
  - parmi des homonymes Deezer, la chanson n'est gardée que si YouTube l'a sur la chaîne même de l'artiste (Spazz sortait « Sweet Home Alabama ») ;
  - la vidéo YouTube doit contenir le titre, venir de l'artiste (sa chaîne Wikidata, ou une chaîne à son nom, dont « - Topic » et VEVO) ou le nommer, et être intégrable (oEmbed répond 200). La chaîne de l'artiste passe avant les autres.
- **Résultat** : 4 171 artistes ont une chanson (2 417 par Wikidata, 1 561 par le nom, 193 parmi des homonymes), dont 3 760 jouables sur YouTube. Bach, Wagner, Verdi et d'autres compositeurs n'en ont pas : leurs « titres » Deezer sont des enregistrements d'autres interprètes, qu'aucune vidéo ne confirme.
- `artists-build.py` ajoute `song_title`, `song_deezer` et `song_youtube` à `artist-import.csv`.

**Extension.**
- Trois champs de plus sur l'artiste (écran Artist data). On peut y coller un lien Deezer ou YouTube entier : seul l'identifiant est gardé. Sans titre, l'artiste n'a pas de chanson.
- Spotify n'a pas d'identifiant : le lien ouvre une recherche « artiste titre ».
- Un réimport n'écrase pas un artiste modifié à la main, mais lui donne une chanson s'il n'en a aucune. Conséquence : une chanson vidée volontairement (les trois champs) revient au réimport suivant ; pour retirer un titre, vider seulement le champ YouTube ou mettre un autre titre.
- La fiche affiche la section LISTEN sous KEY ARTISTS, dans le même ordre A → Z. Le bouton PLAY ALL ON YOUTUBE charge `youtube-nocookie.com` **seulement au clic** : aucune requête vers YouTube avant. ▶ sur une ligne lance le lecteur à ce titre, puis enchaîne la suite. Un titre sans vidéo a une case pointillée et seulement Spotify et Deezer.

**Piège rencontré.** La classe `.ga-lhead` existait déjà (en-tête de la vue liste, hauteur fixe de 36 px) : sur mobile, la mention sous le bouton chevauchait le premier titre. La section utilise `.ga-listen-head`.

**Banc** : 29 vérifications, dont un titre par artiste dans l'ordre des artistes avec son lien Spotify, aucun lecteur avant le clic puis une liste enchaînée après (YouTube est simulé dans le banc), et la largeur mobile de la section. Capture `05d-ecoute.png`.

**Chez Maxitriangle** : extension mise à jour et `artist-import.csv` réimporté (confirmé le 05/10/2026) ; le fichier des genres n'avait pas changé.

## Lecture YouTube décalée d'un titre (v0.10.1, 06/10/2026)
Vu par Maxitriangle sur Rock Music : PLAY ALL lançait le deuxième titre (Chuck Berry au lieu des Beatles), et ▶ sur une ligne lançait la suivante. L'ordre envoyé par l'atlas était juste : c'est le lecteur YouTube intégré qui, quand l'adresse porte un paramètre `playlist`, joue cette liste depuis son début et **ignore la vidéo placée dans l'adresse** (`/embed/<vidéo>`), contrairement à ce que dit sa documentation. L'atlas mettait le premier titre dans l'adresse et seulement la suite dans `playlist`.

**Correction.** `playlist` porte désormais tous les titres, le premier compris (et la vidéo de l'adresse reste la même que le premier).

**Banc** : 30 vérifications. La vérification du lecteur compare maintenant la liste envoyée aux titres affichés, dans l'ordre, et une nouvelle vérification clique ▶ sur le deuxième titre et s'assure que la liste commence par lui. YouTube restant simulé dans le banc, et injoignable depuis le navigateur des sessions, le comportement réel du lecteur n'y est pas testé : à vérifier sur le site après chaque changement de ce côté.

**Chez Maxitriangle** : publiée et vérifiée sur Rock Music le 06/10/2026.

## Page RANDOM (v0.11.0, publiée le 06/10/2026)
Idée de Maxitriangle, cadrée avec lui : une entrée RANDOM dans le menu, une page dédiée, un bouton qui ouvre la fiche d'un genre tiré au hasard, avec un filtre.

**Page** `/genre/random/` (règle de réécriture sur l'archive, `ga_random`, transmis au script comme `CFG.random`).
- WITHIN : ALL GENRES, les 15 tuiles en boutons, ou n'importe quel genre qui a des sous-genres, tapé au clavier.
- Deux cases : ONLY GENRES WITH SUBGENRES, et INCLUDE SPARSE DOSSIERS (décochée).
- Le compteur IN THE DRAW donne la taille du tirage : 1 009 sur tout l'atlas par défaut.
- SPIN fait défiler les glyphes une seconde environ (rien si le système demande moins d'animations), puis ouvre la fiche à son adresse normale.

**Règles du tirage.**
- Par défaut, seulement les **fiches complètes** : un texte (`d` dans l'arbre) et des artistes clés. Pour cela, l'arbre porte maintenant `a: 1` quand un genre a des artistes ; la clé du cache de l'arbre passe à `genre_atlas_tree_v2`, et l'import des artistes comme la boîte « Key artists » vident ce cache.
- **Une tuile ferme la lignée** : tirer dans Rock exclut Metal et Punk, qui ont leur propre tuile. Tirer dans Metal reste possible par sa tuile.
- Pas deux fois le même genre dans une visite. Quand tout le tirage a été vu, il recommence.
- Le genre de départ n'est jamais tiré lui-même.

**Sur la fiche tirée.** Un bouton ↻ ANOTHER ONE, avec le filtre en micro-texte (« IN METAL MUSIC »), relance sans repasser par la page. Il n'apparaît que sur une fiche venue du tirage. MAP mène alors à la carte du genre, pas à la page RANDOM. Les identifiants WD/MB de la barre sont masqués quand ce bouton est là, pour laisser la place au fil d'Ariane (ils restent dans Sources).

**Adresse partageable** : le filtre est dans l'adresse (`/genre/random/?within=rock-music/metal-music&sub=1&all=1`), le chemin complet du genre faisant foi parce que deux genres peuvent porter le même slug sous des parents différents.

**Mobile** : le menu ne garde que RANDOM (le logo mène à l'index), et la machine à sous passe au-dessus des filtres.

**Banc** : 36 vérifications, dont 6 sur le hasard. Elles contrôlent :
- le compte du tirage, comparé à l'arbre ;
- le filtre Metal, qui compte exactement ses genres hors tuiles ;
- SPIN puis ANOTHER ONE, qui restent dans la branche ;
- l'adresse avec filtre et « with subgenres » ;
- la largeur mobile.

Captures `08-hasard.png`, `08b-hasard-fiche.png`, `08c-hasard-mobile.png`.

**Chez Maxitriangle, après la mise à jour** : aucun réimport. L'arbre se reconstruit seul, grâce à sa nouvelle clé de cache.

**Pour plus tard** (proposé, pas fait) : un bouton « RANDOM IN … » directement sur la fiche ou dans le panneau de la carte.

## Formulaire de contact (v0.12.0, publiée le 12/10/2026)
Demande de Maxitriangle : un formulaire pour les retours des visiteurs, une entrée CONTACT au menu, des messages qui arrivent dans son Gmail sous une adresse du domaine (contact@every-genre.com). Choix faits avec lui : champs complets, lien SUGGEST A CORRECTION sur chaque fiche, copie des messages dans WordPress. Le site tourne sur every-genre.com, chez o2switch.

**Page** `/contact/` (règle de réécriture à la racine vers l'archive, `ga_contact`, transmise au script comme `CFG.contact`). Même grille que RANDOM :
- à gauche le formulaire : 01 TOPIC (FEEDBACK, CORRECTION, MISSING GENRE, OTHER), 02 GENRE (facultatif, choisi au clavier ou déjà rempli), 03 MESSAGE, 04 YOU (nom facultatif, e-mail) ;
- à droite une fiche récapitulative qui se met à jour pendant la saisie : sujet, genre, longueur, adresse de réponse.
Le brouillon vit dans `C` : rien de ce qui est tapé ne se perd au rendu ni en changeant de page. La page ne se redessine pas au redimensionnement, parce que le clavier d'un téléphone redimensionne la fenêtre et ferait perdre le champ en cours.

**Sur chaque fiche**, un bloc CORRECTIONS en bas : SUGGEST A CORRECTION ouvre `/contact/?genre=chemin/complet` avec le genre et le sujet CORRECTION déjà choisis.

**Envoi** (`includes/contact.php`) :
- le script poste sur `/wp-json/genre-atlas/v1/contact`. Sans JavaScript, la page de secours poste sur `admin-post.php`, qui renvoie sur `/contact/?sent=1` ou `?error=…`. Les deux passent par `genre_atlas_contact_submit()` ;
- **antispam sans captcha ni service extérieur** :
  - un champ caché que seuls les robots remplissent ;
  - au moins 3 s entre le chargement de la page et l'envoi : un jeton horodaté et signé, qui n'expire pas, donc une page en cache marche toujours ;
  - 5 messages par heure et par connexion, l'adresse IP n'étant gardée qu'en empreinte salée pendant une heure.
  Un robot repéré reçoit « envoyé » et rien n'est gardé ;
- le courriel part vers l'adresse de Genres → Settings (à défaut, celle de l'administrateur). Le visiteur est en Reply-To : « Répondre » dans Gmail lui écrit. Quand cette adresse est sur le domaine du site, elle est aussi l'expéditrice, ce qui évite le dossier spam. Le sujet et le corps nomment le genre et donnent le lien de sa fiche ;
- **copie dans WordPress** : type `ga_message`, menu « Messages » (on ne peut pas en créer à la main), avec un extrait, l'expéditeur, le genre et une colonne E-mail Sent / Not sent. Si le courriel échoue, le message reste là.

**Banc** : 43 vérifications au navigateur, dont 7 sur le contact :
- le menu ouvre `/contact/` ;
- un envoi vide est arrêté sans requête ;
- SUGGEST A CORRECTION remplit le genre ;
- le message part et la confirmation s'affiche ;
- le piège est muet et la 6e requête reçoit 429 ;
- les 5 messages sont gardés dans WordPress ;
- la largeur mobile tient.
Les courriels sont interceptés par un mu-plugin (`pre_wp_mail` → `wp-content/mail.log`) et relus par `test-local.sh` : destinataire, Reply-To, genre dans le sujet. Captures `09-contact.png` à `09d-messages.png`. La version sans JavaScript a été vérifiée à la main (curl).

**Chez Maxitriangle : fait le 12/10/2026.**
- Extension mise à jour, sans réimport.
- Boîte `contact@every-genre.com` créée chez o2switch : c'est une vraie boîte, pas un simple renvoi, pour pouvoir un jour écrire depuis Gmail sous ce nom.
- Redirecteur cPanel de `contact@` vers son Gmail.
- Genres → Settings → « Send messages to » : `contact@every-genre.com`. Le formulaire écrit donc de `contact@` à `contact@`, et la redirection le porte dans Gmail.
- Message d'essai depuis `/contact/` reçu dans Gmail.

**Le domaine, vu de l'extérieur (DNS, 12/10/2026)** : tout pointe sur o2switch.
- MX sur la même machine que le site ;
- SPF présent (serveur du site et relais d'o2switch) ;
- DKIM `default._domainkey` présent ;
- DMARC `p=none`.

**Reste facultatif** : dans Gmail → Paramètres → Comptes → « Envoyer des e-mails en tant que », ajouter `contact@every-genre.com` avec le serveur SMTP d'o2switch, pour répondre sous ce nom plutôt que sous son adresse Gmail. Maxitriangle tape lui-même le mot de passe dans Gmail, jamais dans la conversation.

**Piège rencontré pendant les essais.**
- Avant le réglage dans Settings, le formulaire écrivait à l'adresse administrateur de WordPress, et rien n'arrivait dans Gmail. C'est le comportement prévu quand le champ est vide ; les messages restaient visibles dans Messages.
- Un premier essai à la main vers `contact@` a semblé perdu, puis un second est bien arrivé. Pour trancher un « je n'ai rien reçu », vérifier dans cet ordre :
  - les envoyés de l'expéditeur (adresse exacte, retour d'erreur ou non) ;
  - le suivi de la livraison dans cPanel ;
  - le dossier Spam du webmail et de Gmail.

**Points d'attention** :
- une page WordPress nommée « contact » serait masquée par la règle `^contact/?$` ;
- le compteur de 5 messages par heure peut gêner un visiteur derrière une connexion partagée (bureau, école). À relever si Maxitriangle s'en plaint.

## Propositions de la communauté (v0.13.0, publiée le 12/10/2026)
Idée de Maxitriangle : que les visiteurs proposent des artistes ou des playlists sur chaque fiche, validés à la main, pour donner de la profondeur aux sous-genres. Choix faits avec lui :
- la section se place **après LISTEN**, qui joue les artistes clés et reste donc collée à KEY ARTISTS ;
- le contributeur donne un **pseudo facultatif** et pas d'e-mail ;
- l'alerte est une **pastille** dans le menu de WordPress, sans e-mail ;
- les liens sont limités à une **liste fermée de plateformes** : Spotify, Deezer, YouTube, Apple Music, Bandcamp, SoundCloud, Tidal et Qobuz.

**Sur la fiche**, une section COMMUNITY PICKS, avec en micro-texte « SUGGESTED BY LISTENERS · CHECKED BY HAND ».
- Chaque proposition validée est une ligne : étiquette `[ARTIST]` ou `[PLAYLIST]` en pointillé, le nom, la plateforme, « PICKED BY » suivi du pseudo, le mot du contributeur entre guillemets, et un bouton « OPEN ON SPOTIFY ↗ ».
- Les lignes sont triées de A à Z, avec le même tri que les artistes clés (« The » ignoré). Au-delà de 8, un bouton SHOW ALL.
- Pas de photo ni de lecteur : c'est ce qui distingue ces propositions des artistes clés.
- Sans proposition, une phrase invite à en faire une.
- Le bouton « + SUGGEST AN ARTIST OR A PLAYLIST » ouvre le formulaire dans la section. Il demande : ARTIST ou PLAYLIST, le lien (la plateforme s'affiche dès qu'elle est reconnue), le nom, le pseudo et un mot de 140 caractères au plus. Échap ou CANCEL le referme.
- Seul le formulaire est redessiné : le reste de la fiche, et le lecteur YouTube s'il joue, ne bougent pas. Pour la même raison, la fiche ne se redessine plus au redimensionnement de la fenêtre.

**Serveur** (`includes/picks.php`) :
- type `ga_pick`, statut `pending` à l'arrivée, `publish` une fois validé ;
- un refus envoie à la corbeille, que WordPress vide au bout de 30 jours ;
- l'API dossier renvoie `picks`, les seules propositions validées ;
- envoi par `POST /wp-json/genre-atlas/v1/pick`, avec le même antispam que le contact : champ piège, 3 s minimum par le même jeton, et 10 envois par heure et par connexion. La limite est maintenant écrite une seule fois, dans `genre_atlas_rate_ok()` (`contact.php`) ;
- le lien est nettoyé avant d'être gardé : https forcé, `si`, `utm_*`, `feature`, etc. retirés, fragment retiré. Le même lien pour le même genre, en attente ou en ligne, est refusé (409).

**Écran Suggestions** (menu à part, avec une pastille du nombre en attente) :
- colonnes Kind, Link, Genre (lien vers la fiche), Note, Picked by, Status ;
- les propositions en attente sont listées en premier ;
- sur chaque ligne, **Approve**, ou **Take offline** pour une proposition en ligne, et **Reject** (corbeille). Approve existe aussi en action groupée ;
- avant de valider, Maxitriangle peut corriger le nom (titre), le type, le lien, le mot ou le pseudo.

**Banc** : 50 vérifications, dont 7 sur les propositions :
- la section suit LISTEN ;
- un lien hors liste est refusé sans requête ;
- la plateforme est reconnue et l'erreur s'efface ;
- l'envoi part en attente, sans rien afficher ;
- le doublon reçoit 409 ;
- la pastille et la ligne Waiting apparaissent dans Suggestions ;
- après Approve, la proposition s'affiche sur la fiche avec le lien nettoyé ;
- la largeur mobile tient.
Captures `10-propositions-formulaire.png`, `10b-suggestions.png` et `10c-propositions-fiche.png`.

**Chez Maxitriangle** : la version a été publiée et installée, sans réimport ni réglage. Le parcours entier a été vérifié sur son site le 12/10/2026 : proposition depuis une fiche, pastille dans Suggestions, Approve, affichage sur la fiche.

**Pour plus tard** (proposé, pas fait) :
- remplir le nom tout seul à partir du lien collé ;
- transformer en un clic un artiste proposé en artiste clé ;
- vérifier de temps en temps que les liens validés répondent encore.

## Liens validés vérifiés (v0.14.0, publiée le 22/10/2026)
Point 7 de « Ce qui attend », choisi par Maxitriangle avant les deux autres. Choix fait avec lui : un lien mort est **signalé, jamais retiré** du site tout seul.

**Fonctionnement** (`includes/picks.php`, section « Link check ») :
- une tâche planifiée WordPress, une fois par jour (`genre_atlas_check_picks`, programmée au premier chargement après la mise à jour, retirée à la désactivation). Chaque passage dure 20 s au plus, les liens vérifiés depuis le plus longtemps passant en premier ;
- chaque lien validé (statut `publish`) est revu **une fois par semaine** ;
- un lien est déclaré mort après **deux « introuvable » de suite, à un jour d'écart** ;
- un retour du lien efface le signalement ;
- un refus ou une panne ne change rien au verdict précédent ;
- métadonnées : `ga_pick_checked` (date), `ga_pick_code` (code HTTP), `ga_pick_misses`, `ga_pick_broken`. Corriger le lien dans l'écran de la proposition les remet à zéro.

**Comment chaque plateforme répond à un lien inexistant** (essayé le 22/10/2026 depuis la session) :
- Spotify, Deezer, Apple Music, Tidal, et les albums Qobuz : 404 sur la page elle-même ;
- YouTube : une vidéo supprimée répond 200 en page. On passe donc par son oEmbed, qui répond 400 ou 404 ; 401 et 403 veulent dire que l'intégration est seulement désactivée, et le lien est vivant. Les chaînes (`/@nom`) répondent 404 en page ;
- SoundCloud : par son oEmbed (404) ;
- Bandcamp : 403 à tous les robots depuis la session, et les pages artiste Qobuz renvoient vers la boutique. **Seuls 404 et 410 comptent comme « mort »**. Un lien Bandcamp disparu risque donc de n'être jamais signalé ; le statut affiche alors « Could not check (HTTP 403) ».

**Dans Suggestions** :
- la pastille du menu compte les propositions en attente **et** les liens morts ;
- un bandeau rouge nomme chaque lien mort, avec son genre et un lien vers la plateforme ;
- une vue « Broken links (n) » s'ajoute à côté de All / Published ;
- la colonne Status indique le résultat de la dernière vérification : Link OK, Not found once, Broken link (HTTP 404), Could not check, ou Link not checked yet ;
- l'action de ligne **Check link** vérifie tout de suite ; demandée à la main, un seul « introuvable » suffit pour signaler le lien.

**Banc** : 54 vérifications, dont 4 sur les liens. Les plateformes sont simulées par un mu-plugin (`fake-platforms.php`, `pre_http_request`) : une adresse qui contient `smoke-gone` répond 404, toute autre 200. La route `POST /wp-json/smoke/v1/check-picks {days}` lance la vérification comme si des jours avaient passé. Capture `10d-liens-morts.png`.

**Chez Maxitriangle, après publication** : mettre à jour l'extension, sans réimport. La première vérification part dans l'heure qui suit le premier chargement d'une page. Sur o2switch, WordPress lance ses tâches planifiées quand quelqu'un visite le site : il n'y a rien à régler.

## Visibilité : la page lisible par les moteurs (v0.15.0, publiée le 23/10/2026)
Demande de Maxitriangle : que les gens tombent par hasard sur le site. Constat sur le site en ligne (22/10/2026) :
- le site était ouvert aux moteurs (robots.txt correct, aucun noindex, plan du site avec les 2 000 genres) ;
- mais le HTML envoyé par le serveur ne contenait, pour un genre, que le nom, le parent, le texte et les enfants directs. Tout le reste était dessiné par le script ;
- pas de résumé, pas de balises de partage, pas de données structurées, pas de favicon (`/favicon.ico` renvoyait le logo WordPress) ;
- `/about/` avait pour canonique la carte.

Choix fait avec Maxitriangle : **un visiteur venu de Google arrive sur la fiche** (`/about/`), pas sur la carte.

**Ce que fait la v0.15.0** (`includes/seo.php`, `includes/glyph.php`) :
- **Page écrite en HTML** avant le script : pour un genre, la fiche entière (lignée, texte et crédit Wikipedia, origine et époque, sous-genres, artistes clés, titres, propositions validées en `nofollow ugc`, sources, lien vers la carte et vers la correction). Pour l'accueil, une phrase et les 15 familles avec leurs sous-genres directs (environ 860 liens). La version texte est masquée tant que le script dessine (classe `ga-js` posée dans le `<head>`), puis montrée au bout de 4 s s'il n'a jamais rien dessiné. Elle reste visible sans script ;
- **adresse canonique** : la fiche, sur la carte comme sur la fiche (filtre `get_canonical_url`) ; l'accueil, `/contact/`, `/genre/random/` ont la leur. Le plan du site donne `…/about/` pour chaque genre, et celui des utilisateurs est coupé (il livrait l'identifiant de connexion) ;
- **titre** « Shoegaze: history, subgenres and key artists – Every Genre » ; **résumé** tiré du texte (moins de 160 caractères, coupé à une phrase ou à un mot), ou une phrase construite pour les 790 genres sans texte ;
- **Open Graph et Twitter** : titre, résumé, adresse, image ;
- **données structurées** : `WebSite` sur l'accueil, `WebPage` + `BreadcrumbList` (la lignée) + sujet `DefinedTerm` avec `sameAs` Wikipedia et Wikidata sur un genre ;
- `/genre/random/` est en `noindex, follow` ;
- un plugin SEO actif (Yoast, Rank Math, AIOSEO, SEOPress, The SEO Framework) prend la main sur l'en-tête, la page texte reste.

**Image d'aperçu** (`genre_atlas_og_image`) :
- 1200 × 630, dessinée en PHP GD : le glyphe du genre à gauche, avec le même calcul que `glyph()` dans `atlas.js`. Il est porté en PHP avec le découpage en groupes (`genre_atlas_model`), pour compter les points et les anneaux comme la carte. À droite : la famille, le nom en Azeret Mono 600 sur trois lignes au plus sans couper un mot, le parent, l'année et l'origine, puis `EVERY-GENRE.COM` en pied ;
- l'accueil a sa propre image, avec les 15 glyphes des familles ;
- les traits sont dessinés trois fois plus grands, puis réduits (GD ne lisse pas). Les polices sont des instances statiques de la police variable de Google Fonts (`assets/fonts/azeret-mono-400.ttf` et `-600.ttf`, OFL) ;
- l'image est dessinée à la première visite d'une page (0,2 s environ) et gardée dans `wp-content/uploads/genre-atlas/og/{id}-{empreinte}.png`. L'empreinte change avec ce que montre l'image, donc un genre renommé a une nouvelle adresse, et les réseaux ne gardent pas l'ancienne en cache. Monter `GENRE_ATLAS_OG_DRAWING` redessine tout.

**Favicon** : le glyphe de l'atlas, un hexagone dans un anneau de huit points (le maximum autour d'un centre), lavande `#C2B0FB` sur `#121016`. Fichiers dans `assets/icons/` (SVG, 48, 192, et 180 pour Apple), dessinés par `tools/make-icons.php` avec le même code. Ils passent par le filtre `get_site_icon_url` : WordPress écrit lui-même les balises et renvoie `/favicon.ico` vers notre PNG. Une icône choisie dans Apparence → Personnaliser reprend la main.

**Banc** : 63 vérifications, dont 9 nouvelles :
- canonique et résumé ;
- image PNG de 1200 px ;
- fil d'Ariane en données structurées ;
- fiche lisible sans script ;
- accueil vers les 15 familles ;
- hasard en noindex ;
- plan du site en `/about/` sans les utilisateurs ;
- favicon ;
- page lisible sans JavaScript, sans éclair avec. Capture `11-sans-script.png`.

**Piège** : `pkill -f "php -S …"` a encore tué le shell pendant un essai à la main. Garder le PID du serveur et faire `kill $PID`.

**Chez Maxitriangle, après publication** :
- mettre à jour l'extension, sans réimport ;
- Search Console n'a rien à refaire : le plan du site garde son adresse et donne maintenant les fiches ;
- pour voir un aperçu de partage, coller l'adresse d'une fiche dans une conversation WhatsApp ou Slack. Les réseaux gardent en cache un aperçu déjà vu : le débogueur de partage de Facebook permet de le rafraîchir.

**Vérifié en ligne le 23/10/2026** (v0.15.0) :
- titre, résumé, canonique `/about/`, Open Graph, fil d'Ariane JSON-LD (Every Genre > Rock Music > Alternative Rock > Shoegaze) ;
- fiche entière dans la page, 862 liens sur l'accueil ;
- image d'aperçu en PNG 1200 × 630 ;
- `/favicon.ico` renvoie vers notre icône ;
- plan du site en `/about/`, sans les utilisateurs ;
- `/genre/random/` en noindex.

**v0.15.1** : dans les images, la ponctuation était mal espacée (« EVERY -GENRE .COM », « 2,098 »). Chaque lettre avançait de la largeur de son propre dessin, et une lettre étroite (point, tiret, virgule, ·) laissait trop peu de place. Désormais, chaque lettre avance d'un pas fixe, celui de la police à chasse fixe (`genre_atlas_og_advance`). `GENRE_ATLAS_OG_DRAWING` est passé à 2 : toutes les images sont redessinées à leur prochaine visite, sous une nouvelle adresse.

## Page légale (v0.16.0, publiée le 23/10/2026)
Choix faits avec Maxitriangle :
- **anonyme** : un particulier qui publie un site non commercial peut ne donner que l'hébergeur (LCEN, art. 6-III-2) ;
- **retirer le bandeau de cookies** ;
- **retirer FormLayer** : il ne servait à rien, aucune page n'en utilise de formulaire.

**Constat sur le site en ligne (23/10/2026)** :
- aucun cookie sur l'accueil, aucune mesure d'audience, aucune publicité ;
- police locale ;
- YouTube chargé au clic, depuis youtube-nocookie.com ;
- deux extensions venues d'ailleurs, sans doute installées par l'installateur d'o2switch avec WordPress : **CookieAdmin** (+ Pro, le bandeau à quatre catégories) et **FormLayer** (outil de formulaires, dont les fichiers étaient chargés sur chaque page sans servir).

**La page** `/legal/` (`includes/legal.php`, même règle de réécriture que `/contact/`) contient six sections :
- PUBLISHER : particulier, site non commercial, identité confiée à l'hébergeur, contact par `/contact/` ;
- HOST : o2switch SAS, Chemin des Pardiaux, 63000 Clermont-Ferrand, +33 4 44 44 60 40, coordonnées relevées sur o2switch.fr le 23/10/2026 ;
- WHAT THIS SITE KEEPS : contact, propositions, empreinte d'IP d'une heure ; ni compte, ni lettre, ni publicité, ni mesure d'audience ;
- COOKIES : aucun ; YouTube au clic en mode sans cookie ; police locale ;
- YOUR RIGHTS : RGPD, recours CNIL ;
- SOURCES AND CREDITS : Wikidata CC0, MusicBrainz, Wikipedia CC BY-SA 4.0, Wikimedia Commons, Deezer, Azeret Mono OFL.

Mise en œuvre :
- le texte n'est écrit qu'une fois, en PHP. Le serveur l'imprime dans la page, et `atlas.js` le reprend (`LEGAL`, lu avant le premier rendu) dans le cadre de la page contact : en-tête « Who runs it, what it keeps. », compteurs COOKIES 00 et TRACKERS 00. Date de mise à jour : `GENRE_ATLAS_LEGAL_UPDATED` ;
- liens : pied de l'index (« LEGAL NOTICE · PRIVACY · CREDITS / NO COOKIE · NO TRACKER »), une ligne sous les deux formulaires vers `#what-this-site-keeps`, et la version texte de l'accueil et des fiches ;
- le script emoji de WordPress, qui pouvait chercher des images sur s.w.org, est coupé sur les pages de l'atlas.

**Engagement pris dans le texte** : les messages sont supprimés quand ils ne servent plus, ou à la demande. C'est à faire à la main dans Messages.

**Banc** : 67 vérifications, dont 4 sur la page légale :
- le pied de l'index l'ouvre, avec ses 6 sections ;
- **aucun cookie et aucune requête extérieure** sur l'index, une fiche et la page légale ;
- le lien du formulaire de contact arrive en haut de la section des données ;
- la page tient en largeur mobile.
Capture `12-legal.png`.

**Chez Maxitriangle, après la mise à jour** : désactiver puis supprimer **CookieAdmin**, **CookieAdmin Pro** et **FormLayer** (Extensions). Tant que CookieAdmin est actif, la page dit « aucun cookie » alors que le bandeau en pose un au clic.

## Matomo et le pied de page (v0.16.1, publiée le 23/10/2026)
Deux remarques de Maxitriangle après la v0.16.0 :
- le lien légal doit être sur toutes les pages : il a choisi **en bas de chaque page** ;
- la page disait « no audience measurement » alors que **Matomo est installé**.

**Mon erreur** : Matomo (extension « Matomo Analytics » pour WordPress, hébergée sur le site, réglée `disableCookies`) était bien dans les pages. Je ne l'avais pas vu, parce que j'avais cherché les extensions par leur chemin `wp-content/plugins/…`, et celui de Matomo est écrit échappé (`matomo\/matomo.js`) dans son extrait. Pour inventorier ce qu'une page charge, il faut aussi chercher `_paq`, `gtag`, `fbq`, et les scripts en ligne.

**Ce qui change** :
- **pied commun** `foot()` dans `atlas.js` : « LEGAL NOTICE · PRIVACY · CREDITS » à gauche, « NO COOKIE · NO ADVERTISING » à droite. Il est présent sur l'index, la fiche, la carte (en bas du panneau), la liste, l'arbre mobile, RANDOM, CONTACT (formulaire et confirmation), LEGEND et LEGAL. Les mentions « NO TRACKER » et « NO TRACKING » ont disparu ; le compteur de la page légale affiche « THIRD PARTIES 00 » ;
- **page légale** : si Matomo est actif (`MATOMO_ANALYTICS_FILE` ou classe `WpMatomo`), un paragraphe « Audience measurement » (Matomo sur le site, aucun cookie, IP raccourcies, 25 mois au plus, données à personne) et un bouton **STOP COUNTING MY VISITS / COUNT MY VISITS AGAIN** (`optUserOut` / `forgetUserOptOut` de Matomo). La section Cookies cite le seul cookie posé, à la demande : `mtm_consent_removed`. Sans Matomo, le texte reste « There is no audience measurement ». Vérifié avec le `matomo.js` du site (Matomo 4) : le refus pose ce cookie, plus aucune page n'est comptée, et l'annulation l'efface ;
- **chaque page vue est comptée** : l'extrait de Matomo ne compte que la page d'arrivée, et l'atlas change d'adresse sans recharger. Désormais, à chaque nouveau chemin (`count()` après chaque rendu), l'atlas envoie `setCustomUrl`, `setDocumentTitle` et `trackPageView`. Un filtre de RANDOM, le genre choisi dans CONTACT ou `#centre` ne comptent pas comme une nouvelle page.

**Conditions de la CNIL pour se passer de consentement** (mesure d'audience exemptée) :
- finalité limitée à la mesure ;
- IP anonymisées ;
- conservation de 25 mois au plus ;
- pas de croisement ;
- information et droit d'opposition.

Les deux réglages à vérifier dans Matomo chez Maxitriangle : **anonymisation des IP (2 octets)** et **suppression des anciennes données (25 mois au plus)**. Le texte de la page les affirme.

**Banc** : 70 vérifications. Un mu-plugin `fake-matomo.php` joue Matomo (file `_paq`, pages comptées dans `window.__views`, refus en cookie `mtm_consent_removed`). Trois vérifications nouvelles :
- le pied mène à la page légale sur la fiche, la carte, RANDOM, CONTACT et LEGEND ;
- chaque page est comptée une fois, sans rechargement ;
- le refus marche, ne pose que son cookie, et se reprend.

**Chez Maxitriangle, le 23/10/2026** :
- réglages Matomo vérifiés (IP anonymisées, conservation de 25 mois au plus) ;
- v0.16.1 publiée et installée ;
- CookieAdmin, CookieAdmin Pro et FormLayer retirés.

Il reste à vérifier en ligne, au navigateur, le pied de chaque page et le comptage d'une navigation, ce qui n'a pas été fait en fin de séance. La page légale sert bien la v0.16.1, avec son bouton de refus.

## Vérification en ligne et Bing (25/10/2026)
**Vérifié au navigateur sur le site en ligne (v0.16.1)** :
- le pied « LEGAL NOTICE · PRIVACY · CREDITS » mène à `/legal/` sur l'accueil, la carte, la légende, la fiche, RANDOM, CONTACT, la page légale et la vue mobile ;
- Matomo compte la page d'arrivée, puis la famille ouverte d'un clic sans rechargement, avec son adresse et son titre ;
- le bouton de refus est sur la page légale.
Les envois à `matomo.php` ont été interceptés par le script (`route.fulfill`), pour ne pas compter ces visites dans les statistiques de Maxitriangle.

**Piège : o2switch (`server: o2switch-PowerBoost-v3`) répond 429** à un Chromium sans tête après quelques pages, même espacées de 25 s, et parfois sur la page entière. Avec l'identité d'un Chrome ordinaire (`userAgent` de Chrome macOS), la même page passe sans refus, et `curl` aussi. Les visiteurs ne sont donc pas gênés. Pour une vérification en ligne : donner un `userAgent` ordinaire et intercepter Matomo. À surveiller dans Search Console (Paramètres → Statistiques sur l'exploration) et dans Bing : que les robots des moteurs ne reçoivent pas de 429.

**Bing Webmaster Tools** : importé par Maxitriangle depuis Search Console le 25/10/2026, sans DNS à refaire. Le plan du site y figure (vérifié par Maxitriangle dans Sitemaps).

## Genre City, le mini-jeu (25–26/10/2026, prototypes) — EN PAUSE depuis le 27/10/2026
Idée de Maxitriangle : une ville où l'on se promène, vue de dessus comme le premier Pokémon. Chaque genre y est un lieu, une entrée de menu y mène. Sources dans `prototypes/genre-city/` (voir son README) ; rien dans l'extension pour l'instant.

**Décisions prises avec Maxitriangle** :
- **but** : faire découvrir les genres d'abord ; le jeu sert l'atlas ;
- **hiérarchie** : la gare (une ligne par tuile de l'accueil) → une ville par famille → une rue par groupe éditorial → un bâtiment par genre, dont la taille suit le nombre de descendants → à l'intérieur, une porte par groupe ou sous-genre (8 au plus, regroupement de `atlas.js`). Les sous-genres sont des bâtiments, pas des villages ;
- **direction artistique** : pixel art sur une grille de 16, la nuit, néons dans la couleur de la famille, pluie, reflets sur sol mouillé. L'écran de référence est la rue d'Electronic City (croquis, écran 2) ; une version plus « adulte » (personnages élancés, ou silhouettes) et une grande place en hub ont été essayées puis **refusées** : on garde les personnages ronds du croquis 03 ;
- **pas de surcharge** : peu d'objets, le détail est dans la matière et la lumière ;
- **pas de personnage immobile** tant qu'il n'y a pas de quêtes : un seul passant par écran, qui marche de profil. Ce qui répond, ce sont les objets (enseignes, juke-box, bornes) ;
- **son** : plus tard, une ambiance générée par genre qui monte à l'approche, et le vrai morceau au juke-box, au clic ;
- **comptes** : plus tard, avec les quêtes ; proposer d'abord un code de sauvegarde sans compte ;
- **poids** : le jeu aura sa propre page, son script ne se charge que là ;
- **nom** : « Genre City » reste un titre de travail, entrée de menu courte (CITY) à confirmer.

**Prototype 1** (lien d'aperçu privé envoyé à Maxitriangle) :
- la gare : 15 escaliers, seule la ligne 01 est ouverte. La borne MAP mène au site ;
- Electronic City, construite à partir des données : une rue par quartier, le panneau du quartier, l'escalier TERMINAL ;
- l'intérieur de chacun des 392 genres et groupes, jusqu'au bout des branches ; le juke-box (vers LISTEN si la fiche a des artistes, sinon vers la page pour en proposer) et la borne ABOUT ;
- commandes : flèches, WASD ou ZQSD, Espace ou Entrée pour lire, Échap pour fermer ; croix et boutons A et B à l'écran. Vérifié au navigateur, sur ordinateur et sur téléphone.

**Ce qui reste** : avis de Maxitriangle sur le prototype ; les 14 autres villes ; le son ; puis l'intégration dans l'extension (page `/city/`, entrée de menu, déclaration sur la page légale si quelque chose est gardé dans le navigateur).

**Retours de Maxitriangle sur le prototype 1 (26/10/2026)** et ce qui a changé (prototype 2) :
- une flèche maintenue faisait repasser la porte : corrigé, il faut relâcher la touche après un passage ;
- « ça fait couloir, pas ville » : la ville devient une **place centrale et des quartiers en étoile** (grille 3 × 3, 8 quartiers au plus, choix de Maxitriangle) avec un panneau des directions ;
- « un enchaînement de portes fait labyrinthe » : la forme dépend de la profondeur (**choix « selon la taille »**) : kiosque lu au comptoir, maison à une salle où tout se voit, tour à ascenseur (un étage par groupe), arche vers un quartier en plein air pour les plus grands (Electronic Dance Music, House Music, Hardcore). Dans Electronic : 4 quartiers, 4 tours, 72 maisons ;
- Maj ou B maintenu pour courir ;
- « les bâtiments les plus à gauche ne s'affichent pas » : non reproduit (Chrome, ordinateur et téléphone). Question posée à Maxitriangle : appareil, navigateur, capture ;
- une DA par ville : retenue pour plus tard (Rock briques et entrepôts, Jazz art déco, Folk bourg, Latin façades colorées, Reggae bord de mer, Country désert…) ;
- un genre ajouté dans WordPress : le prototype a une copie figée ; la version intégrée lira `/wp-json/genre-atlas/v1/tree` et le montrera seule. Chaque quartier garde sa case : un ajout n'agrandit que sa rue.

**Prototype 3 (26/10/2026)** :
- les arches (quartiers en plein air dans un genre) **désorientaient** Maxitriangle ; les tours fonctionnent mieux : tout genre à groupes est une tour à ascenseur, plus haute à partir de 50 descendants. Un étage s'élargit si son groupe compte plus de 8 genres ;
- le personnage est plus petit (16 × 22 au lieu de 18 × 27), à la demande de Maxitriangle ;
- **démo sonore** (`audio.js`) : boucles générées dans le navigateur, sans fichier ni service extérieur, et rien avant le bouton SOUND. Vérifié au navigateur que les voix apparaissent, montent avec la proximité et se coupent ; la qualité musicale reste à juger à l'oreille par Maxitriangle.

**À garder pour plus tard, demandé par Maxitriangle : la musique réelle via Deezer.** Jouer en fondu les extraits de 30 secondes des titres que l'atlas connaît déjà (LISTEN), selon la même règle de proximité. Conditions : un choix explicite du joueur au départ (« musique réelle via Deezer »), puisque c'est un service extérieur appelé sans autre clic ; déclaration sur la page légale ; vérifier les conditions d'utilisation de l'API Deezer pour les extraits ; repli sur les boucles générées pour les genres sans titre.

**Prototype 3, correctifs (26/10/2026)** :
- **écran noir sur Firefox en quittant la gare** : non reproduit ici (pas de Firefox dans les sessions). Cause probable : le halo des néons était flouté à chaque image sur toute la carte du lieu, trop lourd pour Firefox dans la ville. Il est désormais précalculé une fois par lieu (`bake`, au tiers de la taille, agrandi avec le reste). Garde-fou : un lieu qui ne se construit pas affiche son erreur au lieu de laisser l'écran noir. **La vraie cause**, révélée par ce garde-fou chez Maxitriangle (« rows is null ») : `audio.js` déclarait `var AC` (le contexte audio), le même nom que le climatiseur dessiné sur les toits (`art.js`). Son coupé, `AC` valait `null` et la ville plantait, dans tous les navigateurs ; mes tests activaient le son et le masquaient. Renommé `audioCtx`. **Leçon** : les fichiers du prototype partagent une seule portée, vérifier les noms en double, et tester aussi son coupé ;
- les passants ont la taille du héros (16 px de large).

**27/10/2026 : mis en pause par Maxitriangle.** Le dernier prototype (version 3, avec les correctifs Firefox et son coupé) reste jouable à son lien d'aperçu privé ; `python3 prototypes/genre-city/build.py` le reconstruit. Rien à faire tant que Maxitriangle ne le redemande pas.

## Recul sur le projet : vers l'écoute et la communauté (28/10/2026)
Demande de Maxitriangle : prendre du recul. Le site plaît quand il le montre ; son objectif est qu'il soit **utile** et qu'il crée **une vraie communauté de passionnés de musique**, la plus large possible. Avant de faire venir du monde, il veut des fonctionnalités au point : la visibilité (point 8 de « Ce qui attend ») passe après. Mon avis ci-dessous coïncide avec ses idées ; chaque point sera repris et affiné avec lui, un par un.

**Ce qui est réussi** : l'identité (glyphes générés, fond noir, monospace), la rigueur (arbre cohérent, données rejouables, banc de test, référencement, vie privée), le moment (Every Noise at Once a fermé fin 2023).

### Ce qui ne va pas
1. **Un bel objet à visiter, pas un lieu où revenir.** Une fois la carte explorée, rien ne fait revenir : contenu figé, rien de neuf, rien à soi, personne à retrouver.
2. **On n'entend pas assez la musique** — le point essentiel pour Maxitriangle. Every Noise marchait parce qu'un clic faisait entendre le genre. Ici, l'écoute est en bas de la fiche, un titre par artiste. Mesuré le 28/10/2026 sur les CSV : **781 genres sur 2 098 (37 %) n'ont aucun son** (aucun artiste clé avec une chanson) ; 1 317 en ont au moins un (Deezer ou YouTube), 1 239 au moins un jouable sur YouTube.
3. **Les « Community picks » ne créent pas de communauté** : formulaire anonyme, validé à la main, sans nom ni trace ni reconnaissance pour qui propose.
4. **On a caché ce dont les passionnés aiment débattre** : filiations et influences. L'arbre strict reste juste pour la carte, mais les désaccords n'ont nulle part où vivre.
5. **Le contenu n'est pas à nous** : textes Wikipedia, liens Wikidata, 790 genres sans texte. Ce qui est unique, c'est la structure, le visuel et la sélection d'artistes. Il manque un point de vue humain.
6. **Sur mobile, l'identité se perd** : arbre vertical correct mais banal, alors que le trafic venu des réseaux est surtout mobile.
7. **Pas prêt pour l'affluence** : o2switch renvoie déjà des 429 à un navigateur automatique ; un passage en une de Reddit ou de Hacker News peut faire tomber le site. Toute la modération passe par Maxitriangle.

### Où je pousserais
Phrase d'orientation proposée : « Le meilleur endroit pour entendre un genre en 30 secondes, et pour en parler entre passionnés. »
- **A. Faire du site un instrument** : extrait audio au survol ou au toucher d'un nœud de la carte (extraits Deezer de 30 s) ; « radio de branche » qui joue en continu en descendant dans les sous-genres ; export d'un genre en playlist Spotify ou Deezer.
- **B. Gardiens de genre** : des passionnés adoptent un genre (texte, artistes, morceaux d'entrée), avec leur nom sur la fiche. Règlerait les 790 genres sans texte, la relecture des artistes, le contenu emprunté à Wikipedia et la reconnaissance des contributeurs.
- **C. Parcours** : chemins guidés d'un genre à un autre (« du delta blues à la drill en 12 étapes »), un morceau par étape ; d'abord écrits par Maxitriangle, puis par la communauté.
- **D. Ma carte à moi** : cocher les genres écoutés (« 312 / 2 098 explorés »), carte qui s'allume là où l'on est allé ; plus loin, connecter Last.fm ou Spotify pour voir son territoire musical et partager son glyphe personnel.
- **E. Donner une place aux débats** : « Ce genre est-il bien rangé ? » avec vote sous chaque fiche ; influences en liste sur la fiche (toujours pas sur la carte).
- **F. Des raisons de revenir** : genre du jour, derniers ajouts, lettre mensuelle.
- **G. Commencer la communauté hors du site** : Discord ou subreddit avant de construire des comptes.

### Décisions de Maxitriangle (28/10/2026)
- **Priorités, dans cet ordre : A, D, E, F.** B, C et G restent des pistes, non écartées.
- **Comptes utilisateurs** : à faire, et si possible **liés à Deezer, Spotify ou d'autres services**, pour créer ou importer des playlists et **les écouter sur le site en le parcourant**.
- Les fonctionnalités d'abord, la venue du public ensuite.
- Méthode : traiter chaque point avec lui et l'affiner avant toute évolution du code.

## Les genres muets : artistes MusicBrainz et exemples d'écoute (v0.17.0, 28/10/2026, pas encore publiée)
Première étape du point A (« faire du site un instrument »), décidée avec Maxitriangle : **combler les genres sans aucun son** avant le lecteur permanent et l'écoute au survol. Ordre convenu ensuite : la suite du point A (lecteur permanent, son au survol avec un bouton SOUND ON à activer une fois, radio de branche en extraits de 30 s avec le titre entier au clic), puis **l'expérience mobile et les comptes utilisateurs** (Maxitriangle a des idées sur les deux).

**Contraintes vérifiées le 28/10/2026** (à revérifier avant de construire les comptes) :
- **Spotify** : depuis février 2026, une application en mode développement est limitée à 5 utilisateurs (et son auteur doit être Premium). L'accès élargi est réservé aux entreprises qui ont au moins 250 000 utilisateurs actifs par mois. Lire Spotify sur le site pour tout le monde est donc impossible.
- **Deezer** : n'accepte plus la création de nouvelles applications, et son SDK de lecture n'est plus maintenu. L'API publique sans compte répond toujours (extraits de 30 s, playlists publiques, recherche).
- Conséquence : la lecture sur le site repose sur YouTube (titres entiers, sans compte) et les extraits Deezer. « Lier son compte » passera d'abord par l'import d'une playlist publique par son lien.

**Le constat** : 781 genres sur 2 098 (37 %) n'avaient aucun son, faute d'artiste clé avec une chanson. Ce sont surtout des genres folk (219) et de musique savante (149), souvent des traditions ou des formes.

**1. Artistes MusicBrainz** (`data/artists-mb.py` → `artists-mb.csv`, fusionné par `artists-build.py`) :
- tous les genres ont un identifiant MusicBrainz, et MusicBrainz classe artistes et albums par genre. Le script prend, pour chaque genre muet, les artistes classés dans ce genre, les retrouve sur Deezer, et prend une chanson **tirée d'un album classé dans le genre** quand Deezer l'a (sinon leur titre le mieux classé), puis la même sur YouTube. L'artiste doit avoir un lien Wikidata dans MusicBrainz, puisque l'extension range les artistes par identifiant Wikidata ;
- **règles**, chacune ajoutée après une erreur vue sur un échantillon :
  - un artiste compte s'il porte le genre lui-même, ou si au moins trois de ses albums le portent. Sans cette règle, Drake passait pour du zess et Bad Bunny pour du Philly club, chacun pour un seul album ;
  - le genre doit peser au moins le quart du vote principal de l'artiste. Sans cette règle, Daft Punk et Prince passaient en « organic house » et Juice WRLD en « nightcore », sur un vote isolé ;
  - un vote négatif ne compte pas ;
  - un artiste de 100 000 fans Deezer ou plus doit avoir deux signaux (Khalid en « leftfield electronic », Moby en « demostyle ») ;
  - parmi des homonymes Deezer, la chanson n'est gardée que si YouTube l'a sur la chaîne de l'artiste (règle reprise de `listen-tracks.py`) ;
- **résultat** : 203 genres trouvent un son, avec 597 artistes, dont 476 nouveaux dans l'atlas (**sans photo** : `artists-photos.py` ne lit que `artists.csv`). `artist-import.csv` passe à 5 980 artistes ;
- MusicBrainz n'accepte qu'une requête par seconde, et répond parfois en 9 s : le passage complet a pris environ 3 h, en deux fois (le cache reprend). Le script traite quatre genres à la fois et ne questionne MusicBrainz sur un artiste qu'une fois que Deezer lui a trouvé une chanson.

**2. Exemples d'écoute** (`data/genre-examples.py` → `genre-examples.csv` → colonne `examples` de `genre-import.csv`) :
- pour chacun des 578 genres encore muets, jusqu'à trois vidéos YouTube **portant le nom du genre** dans leur titre (mot entier), de 1 à 15 minutes, intégrables. Sont écartés : leçons, réactions, « type beat », reprises, karaokés, versions ralenties ou accélérées, bandes-annonces, entretiens, actualités et listes ;
- **488 genres ont au moins une proposition** (1 342 vidéos en tout), et 90 restent sans rien. Sur un échantillon de 30, environ deux sur trois tombent juste. Erreurs typiques : un groupe ou un titre qui porte le nom du genre (Goombay Dance Band, « BOP »), ou une actualité (« cruise ») ;
- **piège** : dans le CSV, le JSON échappe les guillemets droits par une barre oblique inverse, que le lecteur CSV de PHP (`fgetcsv`, échappement `\\`) prend pour le sien. 64 genres sur 488 perdaient ainsi leurs propositions. Les guillemets et les barres obliques sont remplacés dans les titres (`plain()`).

**Dans l'extension** (`includes/examples.php`) :
- **Genres → Listening examples** : une ligne par genre en attente, avec le compteur au menu. Pour chaque genre, la vidéo se joue sur place (« ▶ Play here », chargée au clic), avec **Accept** et **Reject**. Un refus passe à la proposition suivante, et la vidéo refusée n'est jamais reproposée. La vue « Accepted » permet de retirer un exemple ;
- boîte **Listening example** sur l'écran du genre, pour coller ou changer une vidéo à la main, ou la vider ;
- un réimport ne touche ni un exemple accepté ni un refus. Les métadonnées sont `ga_example_youtube`, `_title`, `_channel`, `ga_example_candidates` (JSON) et `ga_example_rejected` ;
- **la fiche** : l'exemple accepté ouvre la section LISTEN (« LISTENING EXAMPLE · interprète »), avec le même lecteur YouTube chargé au clic. Il figure aussi dans la version sans script (« Example: … »). Rien ne change pour la page légale : YouTube au clic y est déjà déclaré.

**Banc** : 73 vérifications plus une côté PHP. `test-local.sh` propose deux fausses vidéos à un genre sans artiste, et `smoke.mjs` vérifie que :
- elles sont en attente avec le compteur au menu, sans rien sur la fiche ;
- le refus passe à la suivante ;
- l'acceptation la montre dans LISTEN, la joue au clic et l'écrit dans la page sans script.

Après le navigateur, un réimport des mêmes propositions ne doit ni remplacer l'exemple accepté ni reproposer la vidéo refusée. Captures `13-exemples.png` et `13b-exemple-fiche.png`.

Deux corrections du banc :
- il retrouve le Chromium de l'image (dossier `chrome-linux64`) ;
- la vérification « pas d'éclair » prenait pour un éclair la version texte déjà retirée par le script, qui n'a plus de style. Faux échec selon la vitesse.

**Piège rencontré, encore** : arrêter un script avec `for p in $(pgrep -f "[a]rtists-mb.py")` dans une commande qui contient aussi `data/artists-mb.py` tue le shell, car le motif se retrouve dans la commande elle-même. Viser la commande exacte : `pgrep -f "python3 -u data/[a]rtists-mb"`.

**Chez Maxitriangle, après publication** :
1. mettre à jour l'extension ;
2. réimporter **`genre-import.csv` puis `artist-import.csv`** (Genres → Import CSV), dans cet ordre ;
3. ouvrir **Genres → Listening examples** : 488 genres attendent une décision, à son rythme.

Rien ne s'affiche avant qu'il accepte. Les 476 nouveaux artistes s'affichent sans photo.

## Lecteur permanent et son au survol (v0.18.0, 29/10/2026, pas encore publiée)
La v0.17.0 est publiée et installée chez Maxitriangle, avec les deux CSV réimportés (29/10/2026). Deuxième étape du point A, selon les choix faits avec lui le 28/10 : un bouton SOUND ON à activer une fois, puis le son au survol, et un lecteur qui continue pendant la navigation.

**Ce que fait la v0.18.0** :
- **SOUND ON / SOUND OFF**, dans l'en-tête, seulement sur un écran large avec une souris. Allumé, il joue **30 secondes** d'un genre quand le pointeur reste 350 ms sur lui (nœuds et feuilles de la carte, tuiles, liste, sous-genres du panneau, résultats de recherche). Un balayage rapide reste silencieux. Chaque nouveau survol du même genre passe à la chanson suivante. Le choix est gardé dans le stockage local du navigateur (`ga-sound`), pas dans un cookie. La carte rappelle l'état sous son titre ;
- **HEAR <genre> · 30 S** sur le panneau de la carte, et sur mobile (genre au centre et genre ouvert) : il joue à tout moment, sans interrupteur, puisque le clic vaut choix ;
- **la barre** (`.ga-bar`) est placée **hors de `#genre-atlas`**, que chaque rendu réécrit. Elle continue donc de la carte à la fiche et retour. Elle montre le glyphe, le titre, l'artiste, le genre (lien vers sa fiche), lecture ou pause, ⏭ (une autre chanson du genre), le temps, FULL ON DEEZER ↗ et ✕. Elle porte ses propres couleurs, puisqu'elle est hors du conteneur ;
- **les chansons de la fiche** (PLAY ALL, ▶) jouent maintenant **dans la barre**, avec le lecteur YouTube dans une carte de 356 × 200 au-dessus d'elle (la taille minimale demandée par YouTube ; pleine largeur en 16:9 sur mobile). La liste continue donc pendant la navigation. Un survol ne coupe jamais une écoute YouTube.

**Serveur** (`includes/sound.php`) :
- `GET /wp-json/genre-atlas/v1/sound/<id>?i=<n>` renvoie la n-ième chanson Deezer des artistes clés (ordre A → Z de la fiche, en boucle) avec l'adresse de son extrait. Deezer signe cette adresse pour 15 minutes, et elle est gardée 10 (transient `ga_dz_<piste>`) ;
- l'arbre porte `s` (le nombre de chansons avec extrait) : seuls ces genres réagissent au survol. La clé du cache passe à `genre_atlas_tree_v3`, et l'enregistrement d'un artiste vide le cache ;
- le navigateur charge l'extrait chez Deezer (`cdnt-preview.dzcdn.net`).

**Page légale** (mise à jour le 29/10/2026) :
- le choix SOUND ON est gardé dans le navigateur ;
- les extraits viennent de Deezer seulement après SOUND ON ou HEAR, et Deezer voit alors l'adresse IP ;
- crédits : chansons tirées d'un album classé par MusicBrainz et exemples d'écoute choisis à la main. **Les étiquettes de genre de MusicBrainz sont des « données complémentaires » sous CC BY-NC-SA 3.0** (les données de base sont en CC0), ce que la page dit maintenant. C'est compatible avec un site non commercial, mais à revoir si le site devenait commercial.

**Banc** : 79 vérifications, dont 6 sur le son. `fake-platforms.php` joue l'API Deezer (un extrait par piste), et `smoke.mjs` sert un WAV d'une seconde à la place de l'extrait. Elles contrôlent que :
- rien ne part chez Deezer avant SOUND ON ;
- SOUND ON joue l'extrait du genre survolé ;
- la barre continue de la carte à la fiche ;
- ✕ ferme la barre, et SOUND ON survit au rechargement sans cookie ;
- sur mobile, HEAR joue l'extrait, sans interrupteur, et la barre tient en 390 px ;
- la liste YouTube de la fiche continue sur la carte.

Captures `14-son.png` et `14b-son-mobile.png`.

**Piège** : le navigateur du banc à 390 px a une souris, et l'interrupteur s'y affichait et faisait déborder l'en-tête. L'interrupteur et le survol sont donc coupés sous 900 px (`isMobile()`), en plus du test `(hover: hover) and (pointer: fine)`.

**Limite connue** : sur une nouvelle visite avec SOUND ON déjà choisi, le navigateur refuse de jouer un son avant le premier clic sur la page. La barre s'ouvre alors en pause, avec ▶.

**Chez Maxitriangle, après publication** : mettre à jour l'extension, sans réimport. L'arbre se reconstruit seul (nouvelle clé de cache).

**Radio de branche** (ajoutée à la v0.18.0 à la demande de Maxitriangle, avant publication) :
- bouton **RADIO <genre> · NN GENRES ◉** sur le panneau et sur mobile, quand au moins deux genres de la branche ont un extrait ;
- elle joue un extrait par genre, le genre lui-même et tous ses descendants, **dans un ordre mélangé**, puis passe au genre suivant à la fin de l'extrait. Une fois la liste finie, elle la remélange ;
- **une tuile ferme la lignée**, comme pour le tirage au hasard : la radio de Rock laisse Metal et Punk à la leur ;
- la barre affiche « RADIO <BRANCHE> 03/57 », l'artiste et le genre en cours (lien vers sa fiche) ; ⏭ passe au genre suivant ;
- un survol ne coupe pas la radio, alors qu'un HEAR ou une liste YouTube l'arrête. Un genre dont l'extrait échoue est sauté, et la radio s'arrête après 5 échecs de suite ;
- **banc** : 80 vérifications. La radio d'une branche démarre à 01/NN, passe seule à 02 à la fin de l'extrait (le WAV du banc dure 1 s), puis à 03 avec ⏭, sans sortir de la branche. Capture `14c-radio.png`.

Pistes non faites : un bouton radio sur les tuiles de l'accueil (une tuile est un lien, et un bouton ne peut pas y être imbriqué) et sur la fiche ; surligner sur la carte le genre en cours.

## Les extraits ne jouaient pas en ligne (v0.18.1, 29/10/2026)
Vu par Maxitriangle sur le site, juste après la v0.18.0 : HEAR et RADIO ne font rien, même avec SOUND ON. L'adresse `/wp-json/genre-atlas/v1/sound/<id>` répondait 404 (« No preview ») pour tous les genres.

**Cause** : Deezer renvoie sa page d'accueil en HTML, au lieu des données du titre, à toute requête dont l'agent commence par « WordPress/ ». C'est l'agent que `wp_remote_get` envoie par défaut. Le banc ne l'avait pas vu, parce que son faux Deezer répondait à tout le monde.

**Correction** :
- l'extension se présente sous son propre nom (`GenreAtlas/<version> (+adresse du site)`) ;
- le faux Deezer du banc refuse maintenant l'agent WordPress, comme le vrai. Sans la correction, le banc échoue bien sur le son (« 0 extrait »), et passe avec elle (80/80) ;
- un HEAR ou une RADIO dont l'extrait ne vient pas affiche « NO PREVIEW CAN BE PLAYED RIGHT NOW » dans la barre pendant 5 s, au lieu de ne rien faire ;
- le banc ne s'arrête plus au milieu quand le son échoue : la fermeture de la barre ne bloque plus la suite.

**Leçon** : vérifier depuis le site en ligne, et pas seulement au banc, toute API extérieure appelée par le serveur (`curl -A "WordPress/6.8; https://every-genre.com"` reproduit l'appel). Les liens vérifiés de `picks.php` passent par le même `wp_remote_get`, mais une page HTML y vaut réponse, ce qui suffit.

**Chez Maxitriangle** : mettre à jour l'extension, sans réimport.

**Publiée et vérifiée le 29/10/2026** : v0.18.1 installée chez Maxitriangle, le son marche. Vérifié en ligne : `/wp-json/genre-atlas/v1/sound/2108` renvoie « Lip up Fatty » de Bad Manners (2 Tone) avec son extrait Deezer. Avis de Maxitriangle : « le lecteur est parfait ». Il reste des améliorations d'UX, qu'il veut voir plus tard ; les lui demander le moment venu.

## Carte mobile pivotée : maquette (29/10/2026)
Remarque de Maxitriangle : sur téléphone, il n'y a pas de carte avec les nœuds, seulement la liste, « moins visuelle et moins fluide ».

**Choix faits avec lui** :
- **la carte pivotée** : la lignée en haut (deux niveaux au plus, puis « ↑ NN LEVELS ABOVE »), le genre au centre en grand, ses sous-genres en éventail dessous, en deux rangées de 4 au plus. On garde les règles de la carte : 8 nœuds au plus, les mêmes groupes éditoriaux ;
- toucher un sous-genre le fait **glisser au centre** ; toucher un genre de la lignée fait remonter ;
- **un appui long** sur un nœud joue ses 30 s, à la place du survol et de SOUND ON ;
- **la liste reste**, derrière un bouton MAP / LIST comme sur ordinateur.

Écarté : la roue complète en petit (les noms se chevauchent sur 390 px) et une roue qu'on fait tourner du doigt (trop proche du cadran supprimé en v0.7.0).

**Maquette cliquable**, privée, à ouvrir sur téléphone : https://claude.ai/artifact/5Jj4R5UVypbHYSRe2fK4wr. Elle contient les 2 098 vrais genres (arbre du site en ligne du 29/10), ainsi que le code des glyphes et des groupes copié d'`atlas.js`. Le son y est simulé. Les fiches ouvrent le vrai site. Le placement de l'éventail se fait en deux temps : on mesure d'abord le bloc du nom au centre, puis on place les rangées et les liens dessous. En attente des retours de Maxitriangle avant de l'intégrer à l'extension.

**Intégrée au site (v0.19.0, 29/10/2026, pas encore publiée)**. Maxitriangle a trouvé la maquette « parfaite », sans retouche demandée.
- **Script** : `viewMobileMap()` dessine la lignée, le centre et les nœuds. `layoutMobileMap()` les place ensuite, une fois le nom du centre mesuré (rangées, liens, hauteur). `glide()` fait glisser le nœud touché au centre. L'appui long passe par `pointerdown` et `hear(id, false, true)`, et le clic qui suit est avalé. `S.mview` vaut `map` (par défaut) ou `list` ; la liste est l'ancien `viewMobile()`, avec le même bouton MAP / LIST.
- Le genre affiché au centre est le genre ouvert s'il y en a un (`S.open || S.centre`) : arriver sur l'adresse d'un genre le montre au centre, pas son parent.
- **CLAUDE.md** : la règle « Mobile : un seul arbre vertical » est remplacée par la carte pivotée.
- **Banc** : 83 vérifications. Elles contrôlent que :
  - Rock tient sur la carte pivotée en 8 nœuds, sans chevauchement ni débordement à 390 px ;
  - toucher un sous-genre le centre, et toucher la lignée fait remonter ;
  - la liste reste à un toucher ;
  - un appui long fait entendre un genre sans changer le centre.
  
  Captures `07-mobile.png` (carte), `07c-mobile-liste.png` et `14d-appui-long.png`.

**Chez Maxitriangle, après publication** : mettre à jour l'extension, sans réimport.

## Titres entiers sur YouTube par défaut (v0.20.0, 30/10/2026, pas encore publiée)
v0.19.0 publiée ; la carte pivotée marche sur le téléphone de Maxitriangle.

**Demande de Maxitriangle** : écouter les titres en entier, idéalement en se connectant à sa plateforme (il a Deezer). **Constat, vérifié le 29/10/2026** :
- **Deezer** : le lecteur intégrable (widget) est limité à 30 s pour la musique, même pour un abonné connecté. Et plus aucune nouvelle application n'est acceptée, donc pas de connexion « avec Deezer ».
- **Spotify** : en mode développeur, 5 comptes au plus, ajoutés à la main (le 6e visiteur est refusé, même avec son propre abonnement), et Premium exigé. L'accès élargi est réservé aux entreprises d'au moins 250 000 utilisateurs par mois.
- **Apple Music** : possible (MusicKit JS, compte développeur à 99 $ par an), mais pour ses seuls abonnés.
- **YouTube Music** : rien pour un site extérieur.
- **Tidal** : peut-être, à vérifier.

À garder pour l'étape « comptes ».

**Choix de Maxitriangle** (toutes mes recommandations) :
1. **titre entier par défaut** ; le survol garde l'extrait, puisqu'un titre YouTube par survol serait lent et chargé de pubs ;
2. **vidéo visible en petit**, pas masquée. Les règles de YouTube l'exigent (200 × 200 au moins), et une pub jouée sans être vue passe pour du trafic invalide, la sanction la plus rapide ;
3. **lecteur youtube.com** (et non plus youtube-nocookie.com), pour que les abonnés **YouTube Premium** connectés n'aient pas de pubs. YouTube peut alors poser ses cookies : le clic sur HEAR, RADIO, PLAY ou un appui long vaut choix, et la barre l'annonce la première fois.

**Ce que fait la v0.20.0** :
- **le lecteur YouTube passe par son API** (`iframe_api`, chargée au premier titre entier). La barre le pilote : lecture et pause, ⏭, temps qui défile, fin d'un titre qui fait avancer la radio. Il s'affiche dans une carte de 200 × 200 au-dessus de la barre, toujours visible pendant la lecture, et cachée seulement à l'arrêt ou en mode extrait ;
- **par défaut, FULL** : HEAR (« FULL TRACK »), RADIO, l'appui long sur mobile et les chansons de la fiche jouent le titre entier. `/sound/<id>?full=1` renvoie, à tour de rôle, une chanson qui a une vidéo, sans rien demander à Deezer ; un genre sans vidéo se rabat sur l'extrait ;
- **FULL / 30 S** dans la barre : le choix est gardé dans le navigateur (`ga-full`), et ce qui joue repart sous l'autre forme ;
- **la note YouTube** apparaît au-dessus de la barre la première fois (« YouTube may set its cookies and show its ads, none for its Premium subscribers »), avec OK, USE 30 S PREVIEWS et MORE (vers la page légale). Elle est gardée en `ga-yt-ok` ;
- **les publicités** ne sont ni bloquées ni sautées, ce qui serait contraire aux règles de YouTube. L'API ne dit pas de façon fiable qu'une pub joue : pas d'étiquette « AD » pour l'instant ;
- **textes** :
  - pied de page « NO COOKIE · NO AD OF ITS OWN » (au lieu de « NO COOKIE · NO ADVERTISING ») ;
  - compteurs de la page légale « COOKIES OF ITS OWN 00 · THIRD PARTIES, ON YOUR CLICK 02 » ;
  - section Cookies réécrite (titres entiers sur youtube.com au clic, cookies et pubs de YouTube, Premium, 30 S comme alternative, extraits Deezer) ;
  - « What this site keeps » cite les trois choix gardés dans le navigateur. Date : 30/10/2026.

**Banc** : 84 vérifications, deux passes vertes de suite. Un **faux YouTube** (`FAKE_YT` dans `smoke.mjs`, servi à la place de `iframe_api`) note ce qu'on lui demande dans `window.__yt` et termine chaque titre en 1,5 s. Vérifications adaptées ou nouvelles :
- la liste de la fiche se charge entière et visible en 200 × 200, et ▶ repart du titre choisi ;
- elle continue sur la carte, et ✕ l'arrête ;
- la radio avance au fil des titres entiers ;
- HEAR et l'appui long jouent le titre entier sur mobile ;
- l'exemple d'écoute se joue ;
- titre entier par défaut avec la note, puis 30 S passe aux extraits, et le choix tient au rechargement.

Capture `14e-titre-entier.png`. La vérification « pas d'éclair » a encore échoué une fois par lenteur, puis passé deux fois : à surveiller.

**Chez Maxitriangle, après publication** : mettre à jour l'extension, sans réimport. À vérifier sur le vrai site : que YouTube joue bien dans la carte, qu'une pub éventuelle s'y affiche, et que la barre suit.

**Vidéo sur téléphone** (question de Maxitriangle avant la PR) : le carré de 200 × 200 flottait au-dessus de la barre et cachait la moitié de l'écran (OPEN DOSSIER, HEAR). Choix de Maxitriangle : **intégrer la vidéo dans la barre**. Sous 900 px, pendant un titre entier, la barre passe en grille : la vidéo à gauche (200 × 200), le titre, l'artiste et les boutons à droite. La page gagne 208 px de marge en bas, ce qui la raccourcit sans rien cacher. Classes `ga-bar-video` sur la barre et `ga-barred-video` sur la page, posées par `video()`. Sur ordinateur, le carré reste au-dessus de la barre. Au passage, le bouton HEAR coupe le nom du genre plutôt que de le faire chevaucher « FULL TRACK ». Banc : 85 vérifications, dont « un titre entier met la vidéo dans la barre, la page reste lisible jusqu'en bas ». Capture `14f-video-mobile.png`.

**Publiée et vérifiée le 02/11/2026** : la v0.20.0 est installée chez Maxitriangle. Les titres entiers marchent sur ordinateur et sur téléphone ; selon lui, « c'est parfait ». Prochaine étape : les comptes utilisateurs.

## Comptes utilisateurs (v0.21.0, 03/11/2026, pas encore publiée)
**Décisions de Maxitriangle** (02 et 03/11/2026) :
- des **favoris** pour les genres (☆) et les titres (♥ dans la barre), pas pour les artistes, qui n'ont pas de page à eux ;
- un genre compte comme **écouté** au bout de **20 secondes** d'un de ses titres ;
- **un vrai compte**, complet, avec mot de passe, **Google et Facebook**, et tout ce qu'il faut pour être en règle sur les données ;
- **profil privé par défaut**, public en un clic, pages non référencées ;
- **historique d'écoute complet**, mais au choix du membre (éteint par défaut) ;
- **pas d'étape « dans le navigateur »** : Maxitriangle l'a arrêtée en cours. Un visiteur sans compte qui clique ☆ ou ♥ est envoyé vers la connexion, et rien n'est gardé pour lui ;
- le pseudo est demandé à l'inscription, unique, et c'est lui que montre le profil public ; l'e-mail n'est jamais affiché.

**Comment c'est fait** :
- **Membres** : utilisateurs WordPress au rôle « subscriber », tenus hors de l'administration (redirigés vers `/my-atlas/`), sans barre d'admin. Le pseudo est le `user_login` (3 à 24 caractères parmi a-z, 0-9, - et _ ; une liste de mots réservés). Mots de passe de 10 caractères au moins, hachés par WordPress.
- **`/my-atlas/`** (`includes/me.php`, `includes/accounts.php`, vue `viewMe()` dans `atlas.js`) :
  - **les portes**, pour qui n'est pas connecté : connexion (e-mail ou pseudo), création de compte, mot de passe oublié, nouveau mot de passe, et choix du pseudo après Google ou Facebook ;
  - **derrière elles**, l'atlas (familles avec leur progression, titres favoris rejouables, genres favoris, écoutés récemment) et les réglages : profil public, historique, e-mail, mot de passe, liaison Google et Facebook, téléchargement, déconnexion, suppression.
- **API** (`/wp-json/genre-atlas/v1/account/…`) :
  - `register`, `verify`, `resend`, `login`, `forgot`, `reset`, `logout` ;
  - `fav`, `like`, `heard` ;
  - `settings`, `password`, `email`, `export`, `delete` ;
  - `profile/<pseudo>`.
  
  Les appels d'un membre passent par le cookie WordPress et le nonce `wp_rest` (`CFG.nonce`). Un nonce périmé (page en cache) est renouvelé une fois par `admin-ajax.php?action=rest-nonce`. Après une connexion, la page se recharge, ce qui lui donne son nonce.
- **Données** :
  - user meta : `ga_atlas` (JSON : `heard`, `genres`, `tracks`), `ga_public`, `ga_history`, `ga_verified`, `ga_password`, `ga_terms`, `ga_seen`, `ga_warned`, `ga_google`, `ga_facebook`, `ga_verify`, `ga_new_email` ;
  - table `{prefix}ga_history`, créée par `dbDelta` (option `genre_atlas_db`).
- **Inscription** :
  - jeton daté (3 s au moins) et champ piège, comme le formulaire de contact ;
  - 5 inscriptions par heure et par connexion ;
  - la même réponse si l'adresse a déjà un compte (le propriétaire reçoit alors un e-mail), pour ne pas révéler qui est inscrit ;
  - **lien de confirmation** valable 2 jours, à usage unique (haché dans `ga_verify`), qui connecte directement. On ne peut pas se connecter avant d'avoir confirmé.
- **Connexion** :
  - 30 essais par heure et par connexion ;
  - **8 mauvais mots de passe verrouillent le compte 15 minutes** ;
  - message identique pour un compte inconnu et un mauvais mot de passe ;
  - l'administrateur est refusé : il garde `wp-login.php`.
- **Mot de passe oublié** : la clé de réinitialisation de WordPress (1 jour), avec le lien `/my-atlas/?reset=…&login=…`. Le nouveau mot de passe connecte directement.
- **Nouvelle adresse e-mail** : gardée en attente, puis confirmée par un lien envoyé à la nouvelle adresse avant de compter.
- **Google et Facebook** (`includes/oauth.php`) :
  - la connexion passe par des redirections `/my-atlas/oauth/<fournisseur>/` puis `…/callback/` : aucun script de Google ni de Meta n'est chargé ;
  - Google utilise PKCE, un nonce et un `state` à usage unique (transient de 15 min), et le jeton d'identité est lu à la source et vérifié (aud, iss, exp, nonce) ;
  - Facebook utilise `appsecret_proof` (Graph API v23.0, réglable) ;
  - un nouveau venu choisit son pseudo, avec une proposition tirée de son nom, et accepte les conditions ;
  - une adresse Google déjà inscrite est reliée au compte existant, puisque Google garantit l'adresse ; avec Facebook, c'est refusé, puisque Facebook ne la garantit pas ;
  - un membre connecté peut relier Google ou Facebook depuis ses réglages (nonce `genre_atlas_link`) ;
  - **rappel de suppression de Meta** : `POST /wp-json/genre-atlas/v1/oauth/facebook/delete`, signature vérifiée. Le lien Facebook est retiré, et le compte entier est supprimé si Facebook était son seul accès ;
  - les clés se règlent dans **Genres → Settings**, qui affiche aussi les adresses de retour. Sans clés, pas de bouton.
- **Ménage quotidien** (`genre_atlas_accounts_daily`, seulement les comptes créés ici, ceux qui ont `ga_terms`) :
  - un compte non confirmé part après 7 jours ;
  - un compte inutilisé reçoit un e-mail au bout de 3 ans moins un mois, puis il est supprimé un mois plus tard s'il ne revient pas.
- **E-mails** : texte simple, expédiés depuis l'adresse de contact quand elle est sur le domaine du site (comme le formulaire de contact).
- **MY MAP** (◐, seulement pour un membre) : éteint les genres pas encore écoutés, sur la carte et sur la carte pivotée. Les tuiles de l'accueil affichent « NNN / NNN HEARD ».

**Page légale** (03/11/2026) :
- nouvelles sections **Accounts** (données, finalité, base légale, durées, Google et Facebook, profil public, sécurité et fuite de données) et **Terms of use** (15 ans, un compte par personne, pseudo correct, usage loyal, service gratuit sans garantie, fermeture annoncée un mois avant, droit français) ;
- Cookies : aucun à la visite, ceux de connexion seulement si l'on se connecte ;
- Your rights : tout en libre-service dans MY ATLAS ;
- compteurs « COOKIES BEFORE YOU SIGN IN 00 · TRACKERS 00 », et pied de page « NO TRACKER · NO AD OF ITS OWN ».

**Documents** : `docs/registre-rgpd.md` (registre des traitements, procédure en cas de fuite) et `docs/connexion-google-facebook.md` (créer les clés, et vérifier SPF et DKIM chez o2switch pour que les e-mails n'arrivent pas en spam).

**Deux bugs trouvés en route** :
- **un formulaire se vidait** quand la fenêtre changeait de taille, puisque la page se redessinait ; sur téléphone, le clavier suffit. Les pages de compte sont maintenant protégées comme la page de contact ;
- **les boutons pleins étaient invisibles** (`#genre-atlas button{background:none}` l'emportait sur `.ga-cta`). Les règles `#genre-atlas button.ga-cta` y remédient, et le banc vérifie que le bouton de connexion est lisible.

**Banc** : 97 vérifications. Le site de test reçoit des clés Google et Facebook factices. `fake-platforms.php` joue leurs API, et `smoke.mjs` joue leurs pages de consentement. Le navigateur de test ne route pas une requête atteinte par redirection : la page de départ `/my-atlas/oauth/<fournisseur>/` est donc interceptée, son adresse de sortie lue, et la réponse renvoyée directement. Avant cette correction, un essai était sorti vers le vrai Google. Sont aussi ajoutés une route `smoke/v1/mails`, pour lire les e-mails envoyés, une route `smoke/v1/accounts-daily`, pour avancer le temps, et un réglage qui ramène les 20 secondes à 1 sur le banc (`quick-ear.php`). Les vérifications couvrent :
- inscription, confirmation et connexion ;
- ☆, genre écouté et ♥ retrouvés dans un autre navigateur ;
- historique et profil public dans les deux sens, et téléchargement ;
- mot de passe oublié, et changement d'adresse ;
- Google (nouveau venu, puis retour) et le verrou après 8 essais ;
- l'administrateur refusé ;
- Facebook, puis la suppression demandée par Meta, et une signature fausse refusée ;
- l'administration interdite aux membres, et la suppression du compte ;
- le ménage à 7 jours et à 3 ans.

Captures `16a-connexion.png`, `16-compte.png` et `16b-profil-public.png`.

**Chez Maxitriangle, après publication** :
1. Mettre à jour l'extension. Aucun réimport.
2. Vérifier que l'adresse de Genres → Settings → Contact form est bien `contact@every-genre.com`, puis SPF et DKIM dans cPanel (E-mail Deliverability).
3. Créer un compte de test avec une autre adresse que celle de l'administrateur, et vérifier que l'e-mail de confirmation arrive.
4. Créer les clés Google et Facebook (`docs/connexion-google-facebook.md`), guidé pas à pas.

**Publiée le 03/11/2026** : la v0.21.0 est installée chez Maxitriangle, avec l'adresse de contact `contact@every-genre.com`.
- **Un compte de test avec une autre adresse fonctionne** : l'e-mail de confirmation arrive, et le lien connecte.
- **Incident vers une autre adresse de Maxitriangle** : aucun e-mail reçu, même en spam. Le compte avait pourtant été créé et le message « Almost there… » s'était affiché.
- **Le diagnostic** : dans cPanel → Suivi de la livraison, le statut est « defer », avec « retry time not reached for any host ». L'e-mail passe par le relais d'o2switch, déjà en échec avant le premier essai. Le site n'est pas en cause : l'expéditeur `contact@every-genre.com`, SPF, DKIM et DMARC du domaine sont tous en place (vérifié le 03/11).
- **La suite** : Maxitriangle a ouvert un ticket chez o2switch le 03/11/2026, sans réponse pour l'instant. Pour joindre o2switch : l'espace client, « Support & Assistance », ou le 04 44 44 60 40.
- **Pour un prochain problème d'e-mail** : regarder d'abord cPanel → Suivi de la livraison (une ligne par envoi, et le détail en cliquant sur « i »), puis les enregistrements DNS (`curl "https://dns.google/resolve?name=every-genre.com&type=TXT"`).

**Google et Facebook : mis de côté le 03/11/2026.** Maxitriangle préfère rester pour l'instant sur l'inscription par e-mail : « on verra plus tard ». Tout est prêt dans l'extension, et le guide `docs/connexion-google-facebook.md` attend. Sans clés, aucun bouton ne s'affiche. La page légale ne parle de Google et Facebook que lorsque des clés sont réglées : le paragraphe et la mention dans la description des comptes dépendent de `genre_atlas_oauth_ready()`, en attente de la prochaine version. Le projet Google « every-genre » n'a pas été créé. **Ne pas relancer sans demande de Maxitriangle.**


## 100 artistes par genre, SUGGEST, YouTube seul (v0.22.0, 03-04/11/2026)
Demande de Maxitriangle : « BEAUCOUP plus d'artistes », 100 par genre, la section COMMUNITY PICKS remplacée par un lien bien visible, Bandcamp en lien, puis « enlever les 30 s de preview » pour ne garder que YouTube. « Art music » reste comme il est (pas de tuile Classical, décidé). Essai sur **Electronic** d'abord, pour mesurer.

**La fiche** : KEY ARTISTS (les 8 premiers du classement, avec photo, de A à Z), LISTEN, **MORE ARTISTS** (le reste, jusqu'à 100, de A à Z, avec ▶ quand la chanson a une vidéo, liens DEEZER et BANDCAMP — recherche Bandcamp, pas d'API), puis **SUGGEST** : le bouton « + SUGGEST A BAND OR AN ARTIST FOR THIS GENRE ». Les propositions ne portent plus que sur des artistes ; validées, elles rejoignent MORE ARTISTS (« SUGGESTED BY … », lien en `nofollow ugc`). Les anciennes playlists validées ne s'affichent plus.

**Les données** (voir `data/README.md`) :
1. `artists-wide.py`, sur GitHub (« Wide artists », Wikidata bloque les sessions) : pour chaque genre des familles de `artists-wide.txt`, les artistes que Wikidata classe dans le genre, les mieux documentés d'abord. 19 min pour Electronic (392 genres) ;
2. `artists-cross.py`, dans la session : un artiste ne reste dans un genre que si **MusicBrainz est d'accord** (le genre ou un sous-genre parmi ses tags, avec au moins un quart des votes de son tag principal). Sans ça, Cher sortait en house et Flo Rida en techno. Puis les genres sous 100 sont complétés par les artistes que MusicBrainz y classe, **25 nouveaux au plus par genre et par passage** (une requête par seconde : sans plafond, 6 h). Electronic : 1 757 liens Wikidata confirmés sur 4 684, 3 082 ajoutés par MusicBrainz, 3 040 artistes ; environ 4 h ;
3. `wide-songs.py` : la chanson (Deezer, puis la même sur YouTube). 1 994 artistes sur 3 040 ont une vidéo ; 1 h ;
4. `artists-build.py` écrit les genres sous la forme `Q123:4` (rang) : choisis à la main, puis MusicBrainz (`artists-mb.csv`), puis les élargis. 8 172 artistes, 11 851 liens.

Electronic avant / après (artistes par genre) : aucun 80 → 51 ; 1 à 7 : 270 → 162 ; 8 à 29 : 42 → 124 ; 30 à 99 : 0 → 53 ; 100 : 0 → 2.

**Import** : l'écran découpe le fichier des artistes en lots de 1 000 lignes avec une barre de progression (garder la page ouverte). Le banc et l'appel direct importent toujours d'un coup.

**Son** : plus d'extraits Deezer. Le survol avec SOUND ON joue le titre entier sur YouTube ; un titre lancé en pointant cède au genre pointé ensuite, pas un titre lancé à la main ni la radio. Un genre ne s'entend que si une de ses chansons a une vidéo. Le site n'appelle plus Deezer.

**Suite** :
- Maxitriangle regarde le résultat en ligne sur Electronic, puis on lance les 12 autres familles (`artists-wide.txt`, puis `artists-cross.py` avec les QID des familles, puis `wide-songs.py`, puis `artists-build.py`) : compter 4 à 5 h de session par grosse famille ;
- relancer `artists-cross.py` ajoute 25 artistes MusicBrainz de plus par genre ;
- 1 046 artistes élargis n'ont pas de vidéo : repli possible par la chaîne YouTube officielle quand Wikidata la connaît (proposé à Maxitriangle, pas décidé) ;
- photos : seulement pour les essentiels ; les artistes élargis devenus essentiels (genres sans 8 choix à la main) n'en ont pas.


## Rock, Metal, Punk, Hip hop et Pop (v0.23.0, 04-11/11/2026)
Demande de Maxitriangle : « Lancer les autres familles », puis « publie dès que Rock, Hip hop et Pop sont prêts ». Même chaîne que pour Electronic.

- **Tuiles** : Metal et Punk sont des tuiles, donc des familles à part. `artists-wide.py` et `artists-cross.py` ne descendent plus dans un enfant à tuile quand ils parcourent une famille (sinon Metal était compté deux fois, sous Rock et seul). Les liens en double sont retirés.
- **Fusion** : `artists-cross.py` garde tels quels les genres des familles déjà passées (`mine = set(order)`) ; on peut donc passer les familles une par une.
- **`wide-songs.py`** écrit son cache (260 Mo) toutes les dix minutes au lieu de tous les 50 artistes : 15 fois plus rapide (1 h 30 pour 13 919 artistes).

Artistes par genre, dans `genre-artists-checked.csv` (avant les choix à la main et `artists-mb.csv`) :

| Famille | Genres | 0 | 1-7 | 8-29 | 30-99 | 100 | Liens |
|---|---|---|---|---|---|---|---|
| Rock | 153 | 8 | 26 | 52 | 65 | 2 | 5 150 |
| Metal | 62 | 0 | 9 | 18 | 31 | 4 | 2 598 |
| Punk | 81 | 2 | 20 | 29 | 27 | 3 | 2 277 |
| Hip hop | 102 | 12 | 32 | 38 | 15 | 5 | 2 034 |
| Pop | 231 | 52 | 72 | 51 | 51 | 5 | 4 322 |

`artist-import.csv` : 16 886 artistes, 11 977 avec une chanson, 26 176 liens, 24 genres à 100. Défaut connu : « rock music » contient des artistes pop-rock (Shakira), seulement dans MORE ARTISTS.

**Suite** : les 9 autres familles (Folk Q43343, Latin Q18345375, Art music Q1583807, Jazz Q8341, Experimental Q1640319, R&B Q45981, Country Q83440, Blues Q9759, Reggae Q9794) : `artists-cross.py` avec leurs QID (les extraits Wikidata sont déjà dans `artists-wide.csv`), puis `wide-songs.py`, puis `artists-build.py`.


## Les 9 dernières familles (v0.24.0, 11-13/11/2026)
Demande de Maxitriangle : « Lance toutes les familles d'un coup ». Même chaîne, un seul passage de `artists-cross.py` pour les 9 familles (1 077 genres, environ 2 jours avec les redémarrages du conteneur, repris chaque fois depuis le cache), puis `wide-songs.py` et `artists-build.py`. Les lignes des familles déjà passées sont inchangées.

| Famille | Genres | 0 | 1-7 | 8-29 | 30-99 | 100 | Liens |
|---|---|---|---|---|---|---|---|
| Folk | 323 | 191 | 70 | 44 | 18 | 0 | 1 774 |
| Latin | 257 | 92 | 105 | 41 | 19 | 0 | 2 115 |
| Art music | 262 | 125 | 66 | 43 | 27 | 1 | 2 180 |
| Jazz | 58 | 7 | 13 | 15 | 21 | 2 | 1 649 |
| Experimental | 40 | 5 | 9 | 16 | 10 | 0 | 936 |
| R&B | 55 | 2 | 11 | 22 | 18 | 2 | 1 586 |
| Country | 30 | 0 | 7 | 14 | 9 | 0 | 783 |
| Blues | 26 | 0 | 5 | 7 | 14 | 0 | 795 |
| Reggae | 26 | 5 | 10 | 3 | 8 | 0 | 580 |

Folk, Latin et Art music ont beaucoup de genres à 0 : musiques régionales ou traditionnelles sans artiste lié dans Wikidata ni MusicBrainz. Les choix à la main restent leurs essentiels.

`artist-import.csv` : 22 520 artistes, 4 036 avec photo, 15 271 avec une chanson, 36 756 liens, 29 genres à 100.

**Suite** : relancer `artists-cross.py` ajoute 25 artistes MusicBrainz de plus par genre ; les genres à 0 de Folk, Latin et Art music attendent d'autres sources (ou les propositions SUGGEST).


## Combler les trous (v0.25.0, 14/11/2026)
Demande de Maxitriangle : « Ok, comble les trous ». Diagnostic avant : 424 genres sans aucun artiste sur le site, 664 avec 1 à 7.

- **Deuxième passage** de `artists-cross.py` sur les 15 racines (13 familles, Metal, Punk) : 25 artistes MusicBrainz de plus par genre encore sous 100.
- **Étape 3, nouvelle** : un genre resté sous 8 reprend les artistes que Wikidata y range et que MusicBrainz ne connaît pas ou n'a jamais étiquetés (source `wikidata`, 1 049 liens). Rien ne les confirme, rien ne les contredit ; les stars rangées par erreur (Cher en house) restent dehors puisque MusicBrainz les étiquette. Échantillon relu : gaita zuliana → Betulio Medina, funaná → Mayra Andrade, kan ha diskan → Nanda Troadeg, kuduro → DJ Nigga Fox.

Genres par nombre d'artistes sur le site (`artist-import.csv`, choix à la main compris) :

| | 0 | 1-7 | 8-29 | 30-99 | 100 |
|---|---|---|---|---|---|
| v0.24.0 | 424 | 664 | 564 | 417 | 29 |
| v0.25.0 | 352 | 635 | 657 | 418 | 36 |

`artist-import.csv` : 24 160 artistes, 15 993 avec une chanson, 39 249 liens.

**Ce qui reste** : environ 260 genres (surtout Folk, Latin, Art music) n'ont d'artiste ni dans Wikidata ni dans MusicBrainz ; il faudra les choix à la main ou les propositions SUGGEST. Un nouveau passage de `artists-cross.py` ajoute encore 25 artistes MusicBrainz par genre, avec un gain qui baisse.


## Améliorations UX (à partir de v0.26.0, 25/11/2026)
Retours de Maxitriangle : le site marche et a des visites, mais les fonctionnalités sont cachées ; un seul compte créé et une seule suggestion. Ses notes, triées en cinq points, dans l'ordre décidé avec lui :

1. **Écouter et le mot « dossier »** — fait en v0.26.0.
2. **La page d'un genre** : l'écoute en haut (moins de défilement), une seule section ARTISTS (les 8 essentiels en photo puis les autres en liste, chacun jouable) au lieu de KEY ARTISTS / LISTEN / MORE ARTISTS.
3. **Favoris et suggestions mis en avant** : ☆ devient « ☆ SAVE », qui invite un visiteur sans compte à en créer un ; « + SUGGEST AN ARTIST » dans l'en-tête de ARTISTS et en fin de liste. Question posée à Maxitriangle : combien de visites par mois (pour juger en taux, pas en nombre).
4. **Menu et page About** : retirer INDEX (le logo ramène à l'accueil ; proposé de garder le logo, éventuellement « EVERY GENRE ») ; MY ATLAS devient SIGN IN pour un visiteur, le pseudo une fois connecté ; **une page ABOUT** (décidé) : le projet, « How it works », la lecture des glyphes (LEGEND y est fusionnée). Menu visé : ABOUT · RANDOM · CONTACT · SIGN IN.
5. **My atlas** : chaque famille se déplie sur ses genres écoutés ; réglages du compte en bas.

### v0.26.0 : l'écoute
- **Un seul bouton ▶ LISTEN** (choix de Maxitriangle : « genre puis sous-genres »), en tête et en couleur pleine dans le panneau, la liste et le mobile : `tune()` met le genre d'abord, puis ses sous-genres mélangés (arrêt aux tuiles, comme l'ancienne radio) ; un genre sans sous-genre enchaîne ses chansons. Le petit texte dit ce qu'on entend (« THIS GENRE + 12 SUBGENRES »). La barre affiche « GENRE 03/12 » au lieu de « RADIO … ». HEAR et RADIO n'existent plus.
- **GENRE PAGE** (choix de Maxitriangle) remplace OPEN DOSSIER, sous LISTEN, en bouton secondaire, avec « ARTISTS · STORY ».
- **Plus de lecture au survol (SOUND ON/OFF) ni à l'appui long** sur téléphone (demande de Maxitriangle : « pas de vraie plus-value ») ; le bouton SOUND quitte le menu. Page légale et registre RGPD mis à jour (un réglage local de moins).
- La vidéo YouTube flottante (200 × 200) se met à gauche du panneau, dans le coin de la carte : à droite, elle couvrait GENRE PAGE.
- Banc : 98 vérifications (les tests du survol remplacés par « pointer ne joue rien » et « LISTEN joue d'abord le genre »).

### v0.27.0 : la page d'un genre, SAVE et SUGGEST (points 2 et 3)
Maxitriangle : 600 visiteurs uniques et 3 000 pages vues par mois environ (5 pages par visite) ; 1 compte et 1 suggestion, soit 0,17 %. Objectif proposé : 1 à 2 % de comptes (6 à 12 par mois), quelques suggestions par mois ; juger en taux.

Choix de Maxitriangle : les 8 essentiels seuls puis SHOW ALL ; LISTEN de la fiche comme sur la carte ; points 2 et 3 ensemble ; une petite fenêtre d'invitation sur SAVE.

- **En-tête** : sous le nom, ▶ LISTEN · ☆ SAVE · + SUGGEST AN ARTIST, avant le premier paragraphe : on écoute sans défiler.
- **Une seule section ARTISTS**, juste après l'en-tête :
  - les 8 essentiels en cartes, chacune avec ▶ et le titre de sa chanson (la liste des essentiels se joue à partir de celle-ci) et Spotify, Deezer, YouTube ;
  - l'exemple d'écoute, s'il y en a un, en tête ;
  - les autres artistes derrière SHOW ALL, ouverts sans redessiner la page ;
  - au bout, « MISSING AN ARTIST? » et le formulaire, que le bouton du haut ouvre et rejoint ;
  - un genre sans artiste dit « Be the first to suggest it ».
  - Les sections LISTEN, MORE ARTISTS et SUGGEST n'existent plus. Ordre ensuite : la suite du texte, la lignée, les sources, les corrections.
- **☆ SAVE / ★ SAVED** porte son mot partout (carte, mobile, fiche) ; dans les listes de My atlas, l'étoile seule.
- **Invitation** (`showInvite`) : pour un visiteur sans compte, ☆ SAVE ou ♥ ouvre une fenêtre sur la page. Elle contient « Keep X in your atlas », ce qu'apporte un atlas, CREATE MY ATLAS, I HAVE ONE · SIGN IN, NOT NOW ; Échap la ferme. Le genre demandé est gardé dans le navigateur (`ga-pending-fav`) et enregistré dans l'atlas dès la connexion (`savePending`, appelé par `useAccount`, avant même la lecture de l'arbre), puis effacé. Déclaré dans la page légale et le registre RGPD.
- Banc : 103 vérifications (fiche : ARTISTS juste après l'en-tête, actions en tête, SHOW ALL ; propositions : bouton du haut ; comptes : invitation, Échap, genre gardé après l'inscription).

### v0.28.0 : le menu et la page ABOUT (point 4)
- **Menu** : ABOUT · RANDOM · CONTACT · SIGN IN. INDEX et LEGEND retirés, le logo ramène à l'accueil (proposé de le garder ; « EVERY GENRE » à la place de « GENRE » reste une idée non décidée). Connecté : ◉ et le pseudo au lieu de SIGN IN. Sur téléphone : ABOUT, RANDOM, SIGN IN ; CONTACT au pied de page.
- **Pied de page** de chaque page : LEGAL NOTICE · ABOUT · CONTACT.
- **Page ABOUT** `/about/` (`includes/about.php`, route `ga_info`, `S.info` côté script), sous « Every genre, every lineage. » :
  - The project. Maxitriangle a demandé « personal project », sans « non-commercial » ni la France ; la page légale garde « non-commercial », qui fonde l'anonymat de l'éditeur (LCEN) ;
  - How it works : LISTEN, la carte, GENRE PAGE, SAVE et l'atlas, SUGGEST, RANDOM, les corrections ;
  - Where it comes from ;
  - How to read a glyph : les exemples dessinés de l'ancienne LEGEND, D corrigé en « MAX 8 » ;
  - un bouton OPEN THE ATLAS.
  - Côté serveur : titre, résumé et canonique propres ; lien depuis l'accueil sans script. Les anciens liens `#legend` renvoient à `/about/#how-to-read-a-glyph`.
- Premier jet du texte rédigé par Claude (Maxitriangle n'en avait pas) ; à faire relire.
- **Mis de côté** (« on verra plus tard ») : rendre le texte éditable dans WordPress. Idée proposée : une page WordPress d'adresse `about`, publiée, remplace le texte du code (titres de niveau 2 = parties), les glyphes et le bouton restant dessous ; les chiffres y seraient figés.
- Banc : 107 vérifications (menu, page ABOUT avec et sans script, `#legend`, mobile).

### v0.29.0 : My atlas (point 5)
Choix de Maxitriangle : familles dépliables sur place ; un bouton DISCOVER ; réglages repliés en bas ; même détail sur le profil public.
- **Familles** : chaque carte (bouton `data-mfam`) ouvre sous la grille un panneau qui contient :
  - le nom, le nombre de genres écoutés et à découvrir ;
  - **▶ DISCOVER WHAT I HAVEN'T HEARD** (`discover()` : les genres de la famille qui ont une chanson et ne sont pas encore entendus, mélangés, comme LISTEN ; la barre affiche « REGGAE 01/22 ») ;
  - les genres écoutés de A à Z avec la date de première écoute ;
  - un lien vers la famille sur la carte.
  - Une famille ouverte à la fois ; les panneaux sont tous écrits et cachés, donc ouvrir ne redessine rien.
- **Réglages** : ACCOUNT SETTINGS (`data-setopen`, état gardé dans `A.setOpen` pendant la visite) déplie le profil public, l'historique, l'e-mail, le mot de passe, Google et Facebook, le téléchargement et la suppression. SIGN OUT reste à côté.
- **Profil public** : mêmes familles dépliables, sans DISCOVER ni date.
- Piège rencontré : une règle `display:flex` passait au-dessus de l'attribut `hidden` (toutes les familles et les réglages ouverts). Corrigé par `[hidden]{display:none}` explicite, et le banc vérifie qu'une seule famille est ouverte.
- Banc : 109 vérifications (`openSettings()` ouvre les réglages avant les tests de compte).

**Suite proposée** : mesurer comptes et suggestions un mois après v0.27.0 ; reprendre les idées mises de côté si Maxitriangle le demande.


## Dons et licences (v0.30.0, 25/11/2026)
Question de Maxitriangle : on lui suggère un bouton de dons, avec des paliers (fonctionnalités, curation, voire un temps plein). Faut-il une structure ? Patreon suffit-il ?

**Réponse donnée** : techniquement simple (un lien vers Ko-fi ou Liberapay, sans module intégré, donc sans cookie). Pas besoin de structure pour commencer, mais des dons réguliers sont un revenu à déclarer (bénéfices non commerciaux) ; micro-entreprise si ça grossit. Deux points ont été signalés :
- l'anonymat de l'éditeur (LCEN, « à titre non professionnel ») tombe si le site devient un revenu régulier ;
- les licences des sources, vérifiées ci-dessous.
Conseils : rester modeste, des paliers comme objectifs communs plutôt que des contreparties, Ko-fi ou Liberapay plutôt que Patreon.

**Licences vérifiées (textes officiels lus le 25/11/2026)** :
- Wikidata (CC0), Wikipedia (CC BY-SA 4.0), Wikimedia Commons (nos 4 036 photos : domaine public, CC BY, CC BY-SA ; aucune NC), Azeret Mono (OFL) : commercial permis, avec crédit.
- **MusicBrainz** : données de base CC0 (genres compris) ; « tags (including genre associations) » = données complémentaires CC BY-NC-SA 3.0. Ces étiquettes servent à garder et ajouter les artistes (`artists-cross.py`). MetaBrainz : non commercial = « personal use » ; « small non-profit » invités à s'inscrire gratuitement (offre à 0 $) ; usage commercial à partir de 100 $ par mois. Rien sur les dons. API : 1 requête par seconde, User-Agent propre, gratuite en non commercial.
- **YouTube** : ToS interdisent l'accès « by automated means (such as robots… or scrapers) » sans autorisation écrite → **nos scripts qui lisent www.youtube.com/results (`listen-tracks.py`, `genre-examples.py`) ne sont pas conformes** (problème existant, indépendant des dons). Interdit aussi : vendre de la pub ou du sponsoring sur des pages dont les vidéos sont l'attrait principal, et faire payer l'écoute. Les dons ne sont pas mentionnés. Le lecteur IFrame compte comme « YouTube API Services » : obligation de lier les conditions de YouTube et de le dire dans la politique de confidentialité (fait en v0.30.0).
- **Deezer** : API réservée à un usage « private, personal and non-commercial ». Sans accord écrit, le site ne doit tirer « any revenue, income or other consideration… (whether through subscription, advertising or other mechanisms) » : des dons risquent d'entrer dedans. Aussi interdit : constituer une base de leurs données, métadonnées comprises (on garde titres et identifiants choisis via Deezer). Un logo Deezer visible est obligatoire (absent). **Problèmes existants.**

**Plan proposé à Maxitriangle** :
1. Fait en v0.30.0 : page légale complétée (MusicBrainz CC BY-NC-SA avec partage à l'identique des listes d'artistes, conditions de YouTube, « uses YouTube API Services »).
2. À faire par Maxitriangle : s'inscrire gratuitement chez MetaBrainz (https://metabrainz.org/supporters/account-type, offre « non-profit » à 0 $).
3. Avant tout bouton de dons : ne plus dépendre de l'API Deezer pour choisir les chansons. Garder seulement des liens de recherche Deezer, comme pour Spotify.
4. Indépendamment des dons : trouver les vidéos YouTube autrement que par lecture des pages de recherche. Pistes : API YouTube Data (environ 100 recherches par jour au quota par défaut, quota à demander) ; liens YouTube déjà connus de Wikidata et de MusicBrainz. À creuser avant de proposer.
5. Ensuite seulement : un bouton SUPPORT discret (pied de page, ABOUT), une section « Why support » avec des objectifs, et la page légale et le registre mis à jour.

## Tempo retiré (v0.30.0)
Demande de Maxitriangle : « la notion de tempo ne sert à rien sur le site, j'aimerais qu'on la retire de partout ». Retiré :
- les rayons du glyphe, côté script et côté serveur (`glyph.php`, images d'aperçu, favicon) ;
- la règle B de la légende (sur ABOUT, les règles deviennent A Famille, B Profondeur, C Sous-genres, D Époque), et la phrase de la page ABOUT ;
- la ligne TEMPO du panneau et de la fiche, la colonne BPM de la liste et le BPM du mobile ;
- `b` de l'arbre REST ;
- les champs BPM de l'édition et la colonne BPM de l'administration ;
- la lecture de `bpm_min` et `bpm_max` par l'importeur.
Les colonnes restent dans `genre-import.csv` et les anciennes valeurs dans la base : elles sont ignorées.

## Dons : la mise en place (v0.30.0)
Maxitriangle : « on ne fera plus d'import de masse » (donc plus de lecture des pages de recherche YouTube ni d'appels à Deezer) et « il faudrait que le site devienne très très gros » avant un souci juridique ; il veut mettre les dons en avant pour financer de l'aide à la curation.
- **Accord, avec deux règles** (YouTube, Deezer, MusicBrainz) : pas de publicité ni de sponsoring, rien de réservé aux donateurs ; le site reste gratuit et identique pour tous. Si le site devient gros : remplacer les liens Deezer par des liens de recherche et revoir MusicBrainz (offre payante).
- Choix de Maxitriangle : **Ko-fi** ; mis en avant **partout** (menu, ABOUT, pied de page, barre de lecture, genres vides) ; **objectifs communs** sans contreparties.
- `includes/support.php` : page `/support/` (route `ga_support`, `S.support` côté script) avec :
  - « Help map every genre. » ;
  - le bouton ♥ SUPPORT THE ATLAS, un lien Ko-fi dans un nouvel onglet ;
  - les objectifs avec jauge ;
  - les textes « Why » et « No strings ».
  - Réglages dans Genres → Settings, section « Donations (Ko-fi) » : adresse Ko-fi (https), montant mensuel reçu (saisi à la main, Ko-fi n'en donne pas de flux ; vide = pas de jauge), objectifs (une ligne par objectif, « montant | texte », en anglais). Par défaut : 30 € hébergement, 150 € un curateur quelques heures par mois, 1 000 € plus de temps pour le projet.
  - **Tant que l'adresse Ko-fi est vide, rien ne s'affiche.**
- **Points d'entrée** :
  - ♥ SUPPORT dans le menu (le cœur seul sur téléphone) et au pied de chaque page ;
  - une 5e partie « Support the atlas » sur ABOUT ;
  - dans la barre de lecture, après 3 chansons entendues dans la visite, une fois par semaine au plus (`ga-support-seen` dans le navigateur, déclaré), une ligne « ENJOYING THE ATLAS? IT IS MADE BY ONE PERSON: HELP ITS CURATION ♥ SUPPORT » ;
  - sur les genres sans artiste, « …or support the curation ♥ ».
- Page légale (Ko-fi parmi les liens extérieurs, réglage local) et registre RGPD mis à jour.
- **À faire par Maxitriangle** : créer sa page Ko-fi, puis saisir son adresse dans Genres → Settings → Donations. Mettre à jour le montant mensuel de temps en temps.
