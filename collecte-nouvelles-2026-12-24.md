# Collecte complémentaire — nouveaux appels d'offres digital, 24 décembre 2026 (après-midi)

Complément à `collecte-multi-sources-2026-12-24.json` (127 avis, collecte du 24 déc. au matin).
Données : `collecte-nouvelles-2026-12-24.json` (même dossier).
Critères inchangés : digital (développement web/applicatif, refontes, plateformes, PWA/mobile, maintenance/TMA, data/SIG, concertation), deadline ≥ 13 janvier 2027, jouable en solo.

## Résultat : 4 avis réellement nouveaux, tous publiés le 24 décembre 2026

La première collecte a tourné entre 23 h 55 le 23 déc. et 0 h 21 le 24 déc. : elle ne pouvait pas capter les avis parus dans la journée du 24. Les 4 avis ci-dessous sont absents des 127 retenus **et** de tout l'univers brut de la première collecte (1 240 identifiants BOAMP et 2 663 avis TED vérifiés un par un).

| # | Deadline | Acheteur | Objet | Jouable solo |
|---|---|---|---|---|
| 1 | **28/01/2027, 12 h** | EPT Plaine Commune | Évolutions applicatives et MCO du logiciel libre « Bien VU » (framework Lutèce) — BOAMP [26-124336](https://www.boamp.fr/pages/avis/?q=idweb:26-124336), TED 900294-2026, CPV 72212900, dépôt Maximilien | **Oui** |
| 2 | **21/01/2027, 13 h** | AGS (Garantie des créances des Salariés) | Prestations d'expertise DATA (Data Engineering, Analyse, Science, Architecture, gouvernance) — BOAMP [26-124136](https://www.boamp.fr/pages/avis/?q=idweb:26-124136), TED 900057-2026, dépôt achatpublic.com | **Oui** (format expertise) |
| 3 | **20/01/2027, 11 h** | CA Paris-Saclay | Licences + expertise pour la mise en œuvre de la plateforme de données de l'Agglomération — BOAMP [26-124547](https://www.boamp.fr/pages/avis/?q=idweb:26-124547), TED 902574-2026, CPV 72200000/72268000/48000000 | Limite |
| 4 | **29/01/2027, 12 h** | Nantes Métropole | Expertise et formation sur le logiciel QlikSense (groupement Nantes Métropole, Ville de Nantes, CCAS) — BOAMP [26-124337](https://www.boamp.fr/pages/avis/?q=idweb:26-124337), TED 903056-2026, CPV 72266000 | Limite |

### Le plus important : « Bien VU » (Plaine Commune)

- Développement d'évolutions et maintien en condition opérationnelle d'un **logiciel libre existant**, bâti sur le framework Lutèce, pour la gestion des signalements d'un territoire (Plaine Commune, Seine-Saint-Denis).
- Lot unique, durée 1 an reconductible 3 fois, dépôt sur Maximilien (consultation 949384).
- Périmètre applicatif borné, aucun matériel, aucune équipe exigée dans l'avis : c'est le seul avis de développement/TMA sur mesure de cette passe, et il est directement comparable aux marchés du top 15 de la première collecte (TMA petit périmètre).

### AGS expertise DATA : le cas « passé à travers »

L'avis était publié dès le 24 au matin mais invisible pour la première collecte : TED le code en CPV 64212600 (services EDGE/télécoms), incohérent avec son objet, et le BOAMP ne lui attache aucun CPV informatique — seuls l'intitulé et le descripteur « Informatique (prestations de services) » le signalent. Le contenu confirme : expertise Data Engineering / Analyse / Science / Architecture / gouvernance, notée 60 % technique / 40 % prix. Format proche de l'expertise CSTB déjà retenue dans le top 15.

### Les deux « limite »

- **Paris-Saclay** : l'expertise data est dans le périmètre, mais l'avis couple licences (revente éditeur) et expertise sans nommer la plateforme ; jouable seulement si le DCE isole un lot d'expertise. Deadline la plus proche des quatre : 20/01.
- **QlikSense Nantes** : expertise + formation sur un produit BI éditeur. Petit et faisable en solo expert Qlik, mais ce n'est pas du développement sur mesure.

## Vérifiés puis écartés (publiés les 23–24 déc., deadline ≥ 13/01, jamais collectés)

- **ANGDM, 26-124212 / TED 902930-2026** (dl 25/01) : fourniture en mode SaaS de solutions de paie, gestion des temps et gestion des talents — produit éditeur SIRH, un solo ne peut pas le fournir.
- **Grand Annecy, 26-124282 / TED 902953-2026** (dl 08/02) : renouvellement des systèmes d'information voyageurs — rectificatif d'un avis antérieur, système transport complet sur 8 ans, hors échelle solo.
- **Commune de Prévessin-Moëns, 26-124088 / TED 901117-2026** (dl 01/02) : fourniture et intégration de matériels et logiciels + infogérance — matériel et infogérance lourde, exclus par les critères.
- **Ministère de la Culture, 26-124321 / TED 902185-2026** (dl 25/01) : données d'enquêtes sur panel de consommateurs (achats de livres) — prestation d'institut de sondage, pas du développement.

## Méthode et sources effectivement consultées

- **API BOAMP (DILA / Opendatasoft)** : extraction exhaustive des 412 avis publiés les 23 et 24 décembre 2026 avec date limite ≥ 13/01/2027 (tous types, tous secteurs), dédupliqués contre l'univers complet de la première collecte (fichier final + bruts + pertinents intermédiaires : 1 240 identifiants). 358 avis n'avaient jamais été vus ; filtrage CPV 72/48 dans le contenu complet + mots-clés objet/descripteurs, puis **relecture manuelle des 185 objets « services »** et des fournitures à coloration logiciel. Aucun avis pertinent supplémentaire ne s'y cache : le reste est nettoyage, assurances, transports, maîtrise d'œuvre travaux, restauration, etc.
- **API TED Search v3** : 329 avis français publiés les 23–24 déc. avec deadline ≥ 13/01/2027 ; 166 absents de l'univers TED de la première collecte (essentiellement les miroirs TED des avis BOAMP du 23, publiés au JOUE du 24). Filtrage CPV 72/48 : exactement 6 avis, tous déjà identifiés côté BOAMP — **aucun avis TED-only dans le périmètre**.
- **Portails acheteurs (PLACE, Maximilien, achatpublic)** : pas d'extraction propre (pas d'API publique, comme déjà établi le matin) ; ils n'apparaissent ici que comme plateformes de dépôt indiquées dans les avis (Maximilien pour Bien VU, achatpublic.com pour AGS et Paris-Saclay, PLACE pour l'ANGDM).

## Honnêteté du stock

Le flux du 24 décembre est mince (fêtes) : passé les 4 avis ci-dessus, il n'y a **rien d'autre de nouveau et de pertinent** dans les publications des 23–24 décembre au critère « jouable en solo ». Aucun montant estimé n'est publié dans ces avis (champ absent côté BOAMP comme TED) : la compatibilité « budget < 120 k€ » est jugée sur le périmètre, pas sur un montant officiel — à confirmer dans chaque DCE.
