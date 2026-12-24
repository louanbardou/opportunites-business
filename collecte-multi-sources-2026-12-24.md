# Collecte multi-sources — marchés publics digital, deadline ≥ 13 janvier 2027

Collecte réalisée le 24 décembre 2026. Fichier de données : `collecte-multi-sources-2026-12-24.json` (même dossier).
Critère de pertinence : développement web/applicatif sur mesure, refontes, applications, plateformes, TMA petit périmètre, data/SIG, automatisation, IA — positionnable par un développeur solo. Exclus : matériel/fourniture, infogérance lourde, télécoms opérés, licences/revente éditeur, produits logiciels existants, travaux, nettoyage, restauration, hébergement touristique/social, portails/portes automatiques, distributeurs automatiques.

## Les chiffres

| Étape | Total | BOAMP | TED |
|---|---|---|---|
| Collectés (brut, uniques par source) | 3 678 | 1 015 | 2 663 |
| Après filtre bruit automatique | 258 | 105 | 153 |
| Après déduplication inter-sources | 204 | — | — |
| **Pertinents uniques après relecture** | **127** | **80** | **47** |

- BOAMP brut : ~150 requêtes API (mots-clés sur l'objet, descripteurs BOAMP, codes CPV cherchés dans le contenu complet des avis), filtre `datelimitereponse >= 2027-01-13`.
- TED brut : l'API officielle a été interrogée en CPV 72/48 et par mots-clés de titre ; l'univers français complet des avis actifs avec deadline ≥ 13/01/2027 (2 663 avis, tous secteurs) a été récupéré puis filtré localement — c'est ce qui a permis de capter les avis TED dont le titre ne contient aucun mot-clé dev mais dont le CPV est informatique.
- Déduplication : une même consultation paraît souvent au BOAMP **et** sur TED (parfois 2 à 4 publications TED pour un seul marché). 54 doublons retirés.
- Relecture : 77 faux positifs résiduels retirés un par un (maintenance de bâtiments, SSI, onduleurs, traiteurs, études d'urbanisme, matériel, etc.).

## Objectif 300+ : non atteint, et voici pourquoi

Le filtre automatique large produit bien un chiffre au-delà de 300 (306 lors d'un premier passage), mais ce chiffre est gonflé par ~65 faux positifs et ~55 doublons inter-sources. En consultations **uniques et réellement dans le périmètre**, le stock français ouvert au 24 décembre 2026 avec deadline au 13 janvier 2027 ou après est de **127**. Ce qui manque pour aller au-delà :

- Les petites consultations sous les seuils de publicité, publiées uniquement sur les profils d'acheteur (PLACE, Maximilien, e-marchespublics, Klekoon, AWS Achat) : pas d'API publique ni d'export en masse sans compte ; leurs avis structurants remontent de toute façon au BOAMP/TED.
- Le flux est vivant : de nouveaux avis paraissent chaque semaine, et l'espace « Opportunités business » se rafraîchit quotidiennement. Le stock pertinent va donc croître mécaniquement d'ici fin janvier.

## Plateformes explorées sans apport propre

- **PLACE (marches-publics.gouv.fr)** : recherche en JavaScript, aucune API publique de collecte ; les consultations de l'État sont republiées au BOAMP/TED (vérifié sur plusieurs avis).
- **France Marchés (francemarches.com)** : miroir des avis BOAMP, aucun avis propre trouvé.
- **Klekoon / e-marchespublics.com** : profils d'acheteur et miroirs BOAMP ; consultation unitaire seulement, pas d'extraction en masse sans compte.
- **Maximilien** : portail de dépôt francilien, pas d'export public interrogeable.

## Jouables en solo — top 15 (par deadline)

1. **14/01/2027 — CDT Savoie** — Évolution du site explore-savoie.com vers une plateforme média + maintenance. Petit acheteur tourisme, dev web pur. BOAMP 26-122210 — https://www.boamp.fr/pages/avis/?q=idweb:26-122210
2. **14/01/2027 — Musée de l'Armée** — Conception et production de parcours pour le guide numérique du musée. Production digitale ciblée, périmètre borné. BOAMP 26-117874 — https://www.boamp.fr/pages/avis/?q=idweb:26-117874
3. **15/01/2027 — EPLEFPA Besançon** — Conception et développement d'une solution de simulation pédagogique. Dev sur mesure, sujet niche, concurrence probablement faible. BOAMP 26-118084 — https://www.boamp.fr/pages/avis/?q=idweb:26-118084
4. **15/01/2027 — CSTB** — Prestation d'expertise développement web FullStack Angular/Python. Format proche du freelance, profil exactement aligné. BOAMP 26-120157 — https://www.boamp.fr/pages/avis/?q=idweb:26-120157
5. **15/01/2027 — Ville de Rennes** — Plateforme web de concertation avec les habitants : paramétrage, installation, hébergement, maintenance. Produit + services, faisable en solo. BOAMP 26-122957 — https://www.boamp.fr/pages/avis/?q=idweb:26-122957
6. **18/01/2027 — Département de l'Aveyron** — Refonte du site aveyron.fr + création du site actualites.aveyron.fr. Refonte classique, acheteur départemental. BOAMP 26-124744 — https://www.boamp.fr/pages/avis/?q=idweb:26-124744
7. **18/01/2027 — Decoset (Hall 9, Toulouse)** — Conception, réalisation, mise en ligne et maintenance d'un site internet. Petit périmètre, idéal premier marché. BOAMP 26-123071 — https://www.boamp.fr/pages/avis/?q=idweb:26-123071
8. **18/01/2027 — Les Arts Décoratifs** — Lot PWA : parcours audioguidés et progressive web app. Web app moderne, différenciant. BOAMP 26-118836 — https://www.boamp.fr/pages/avis/?q=idweb:26-118836
9. **21/01/2027 — Cannes Seniors Le Club** — Reprise et développement d'une application web de gestion des membres. Petit acheteur, appli métier simple. BOAMP 26-122418 — https://www.boamp.fr/pages/avis/?q=idweb:26-122418
10. **21/01/2027 — Conseil départemental de la Creuse** — Plateforme web départementale multi-sites + refonte des sites institutionnels (procédure adaptée, valeur technique 50 %). Plus gros, mais taillé pour un prestataire web. BOAMP 26-119239 — https://www.boamp.fr/pages/avis/?q=idweb:26-119239
11. **25/01/2027 — OPH Var Habitat** — Maintenance, hébergement et modernisation ciblée du site internet. Le plus petit périmètre de la liste, parfait pour une première référence. BOAMP 26-124019 — https://www.boamp.fr/pages/avis/?q=idweb:26-124019
12. **25/01/2027 — Agence de l'eau Seine-Normandie** — Maintenance et évolution des briques applicatives du SIG mutualisé. Data/SIG, au cœur du profil data. BOAMP 26-117984 — https://www.boamp.fr/pages/avis/?q=idweb:26-117984
13. **26/01/2027 — Roannais Agglomération** — Refonte et exploitation de la plateforme Emploi et Attractivité. Refonte de plateforme, acheteur local. BOAMP 26-124313 — https://www.boamp.fr/pages/avis/?q=idweb:26-124313
14. **26/01/2027 — Ville de Ferney-Voltaire** — Refonte du site institutionnel + création d'une application mobile liée. Double livrable web + mobile. BOAMP 26-118373 — https://www.boamp.fr/pages/avis/?q=idweb:26-118373
15. **27/01/2027 — CA de La Rochelle** — Maintenance et développement de l'application de supervision RIVAGE (accord-cadre, max 120 k€ HT par période). TMA + dev sur une appli existante. BOAMP 26-121593 — https://www.boamp.fr/pages/avis/?q=idweb:26-121593

Mentions : OPCO Atlas, application mobile métiers de l'événementiel (29/01, BOAMP 26-122651) ; Ville d'Armentières, développement et maintenance des services numériques (29/01, BOAMP 26-117618) ; Université Bourgogne Europe, refonte des sites web (29/01, BOAMP 26-122949) ; Grenoble Alpes Métropole, plateforme linguistique Plie-O (05/02, BOAMP 26-121695) ; et le joker longue deadline : **Somme Numérique, « Services de Développement », deadline 28/05/2027** (BOAMP 26-44179) — quatre mois pour préparer, exécution possible après le retour des US.

## Méthode (reproductible)

- Scripts de collecte et de filtrage conservés dans `~/workspace/proactivity/besoins-b2b/_collecte/` (`collecte_boamp_full.py`, `collecte_boamp_cpv.py`, `collecte_boamp_desc.py`, `collecte_boamp_info.py`, `collecte_ted.py`, `collecte_ted2.py`, `filtre4.py`, `final.py`).
- Aucun compte créé, aucun envoi, aucune candidature : collecte publique uniquement.
