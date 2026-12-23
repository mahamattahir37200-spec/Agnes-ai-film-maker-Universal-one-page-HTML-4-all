# Agnes-ai-film-maker-Universal-one-page-HTML-4-all — copie de Mahamat

## À quoi correspond ce code
Un seul fichier HTML autonome, `deepseek_html_20261010_d59eb0.html` : **CINÉ-GENESIS, studio de films IA** qui fabrique un court-métrage complet étape par étape dans le navigateur, sans serveur ni base externe.

Ce qu'il produit : un film découpé en genre, format d'image, synopsis, personnages (fiche + image de référence, ou photo importée), scènes (décor, ambiance, dialogues, image), plans (type de plan, action, caméra, réplique, image), puis une vidéo courte par plan, assemblée en séquence jouable avec sous-titres. On s'en sert ainsi : 1) ouvrir le fichier ; 2) coller ses clés Agnes (une par ligne, type gratuit ou payant Token Plan) ; 3) choisir genre et format, décrire l'idée ; 4) laisser l'IA remplir synopsis, personnages, scènes et plans, corriger à la main si besoin ; 5) générer images puis vidéos plan par plan, modifier une image en français (« cheveux roux, ajoute un chapeau »). Projet sauvegardé automatiquement dans le navigateur (IndexedDB, repli localStorage), reprise après interruption, journal technique en cas d'erreur d'API.

Clés API : Agnes uniquement (`apihub.agnes-ai.com`, modèles texte `agnes-2.5-flash`/`agnes-3.0-flash`, image `agnes-image-2.5-flash`, vidéo `agnes-video-2.5-flash`/`agnes-video-v2.0`), répartition des requêtes entre clés. Limites visibles : tout dépend des quotas et de la file d'attente Agnes (le dépôt frère dit qu'on prépare pendant que la file gratuite est bloquée), données seulement dans le navigateur utilisé, cohérence des visages visée mais non garantie.

Utilité pour Mahamat : brique centrale possible de l'outil autonome pour vidéos Vitrine IA (pub d'un commerce de Tours en plans) et contenu manettes sans visage ; à tester en priorité, en sachant que `Voanh-Agnes-film-maker` contient le même outil avec un README détaillé.

## Fonctionnalités (d'après l'origine)
Voir description ci-dessus et README d'origine s'il existe. Ne pas supposer de fonction non présente dans les fichiers.

## Comment le lancer
HTML autonome : ouvrir le fichier .html principal dans le navigateur (téléphone ou PC), coller tes clés Agnes/Mistral dans les réglages de l'outil, jamais dans le code.

## Prérequis et clés
- Clés API Agnes et/ou Mistral de Mahamat, à coller uniquement dans les réglages de l'outil ou en variable locale, jamais en dur dans le code, jamais dans GitHub.
- Connexion internet pour les API Agnes/Mistral, sauf moteur local.
- Respecter les quotas fournisseurs : parallélisme oui, contournement non.

## Origine exacte
- Auteur : Laurent Voanh
- Dépôt d'origine : laurentvoanhofficiel-jpg/Agnes-ai-film-maker-Universal-one-page-HTML-4-all
- Lien source : https://github.com/laurentvoanhofficiel-jpg/Agnes-ai-film-maker-Universal-one-page-HTML-4-all
- Copie prévue : https://github.com/mahamattahir37200-spec/Agnes-ai-film-maker-Universal-one-page-HTML-4-all
- Date de copie préparée : 17 décembre 2026
- Licence écrite dans le dépôt d'origine : aucune détectée. Autorisation publique de copier et améliorer rapportée par Mahamat (vidéos TikTok de Laurent) ; trace à conserver. Usage personnel de Mahamat, pas de vente du code, pas de publication sous le nom de Laurent.

## Problèmes détectés et corrections
Aucune clé réelle détectée au scan du 17/12/2026 (seuls des exemples fictifs de format sk- dans les placeholders, le cas échéant). Aucune correction de code faite : copie telle quelle selon la règle de Mahamat.


## À quoi ça peut servir dans ton outil autonome
Vidéos et visuels pour vitrine ia commerces de tours et contenu manettes sans visage.
