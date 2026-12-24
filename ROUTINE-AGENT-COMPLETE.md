# Routine d'agent — Veille appels d'offres digital

Dépôt : https://github.com/louanbardou/opportunites-business
Espace de veille : « Opportunités business — appels d'offres digital »
Routine planifiée : `opportunites-digital-daily-refresh`, tous les jours vers 08:12 (Europe/Paris), action `refreshOpportunities` de l'espace.

## Objectif

- Collecter chaque jour les nouveaux appels d'offres publics du digital.
- Filtrer pour ne garder que les marchés jouables en solo / micro-entreprise.
- Faire remonter les plus importants en tête de l'espace, dans la section « Le top — jouables en solo ».
- Ne jamais déposer, signer ou payer quoi que ce soit : la routine collecte, trie et classe uniquement.

## Sources balayées

1. BOAMP (boamp.fr / api) — source principale, avis du jour et de la veille.
2. TED (ted.europa.eu) — avis européens correspondants, rapprochés par numéro.
3. Portails fournisseurs et plateformes de dépôt cités dans `docs/` :
   - `docs/portails-fournisseurs-grands-comptes.md`
   - `docs/ariba-discovery-acces.md`
   - Maximilien, AWS / achatpublic, autres plateformes nommées dans chaque avis.
4. Veilles annexes documentées dans `docs/` :
   - `docs/boamp-ted-mode-emploi.md`
   - `docs/g2-capterra-mode-emploi.md`
   - `docs/reseaux-playbook-recherche.md`

## Secteurs identifiés (ceux déjà retenus dans l'espace)

- Développement web, applicatif, évolutions et TMA / MCO
- Création et refonte de sites, PWA, e-commerce
- Data, SIG, expertise et formation sur plateformes de données
- Hébergement, licences et expertise plateforme quand la part service est réelle

Sont écartés : marchés de pur matériel, travaux, nettoyage, sécurité physique, et les accords-cadres géants manifestement hors de portée en solo.

## Pipeline de collecte (scripts dans `scripts/`)

1. `collecte_boamp_cpv.py`, `collecte_boamp_desc.py`, `collecte_boamp_full.py`, `collecte_boamp_info.py`
   - Interrogent l'API BOAMP par CPV et mots-clés, récupèrent avis complets et descripteurs.
2. `collecte_ted.py`, `collecte_ted2.py`
   - Récupèrent les avis TED correspondants et les fusionnent.
3. `filtre2.py` à `filtre5.py`, `final.py`
   - Déduplication par identifiant d'avis (BOAMP puis TED).
   - Filtrage pertinence : secteur digital, date limite à venir, dépôt possible en ligne.
   - Classement : pertinent / limite / rejeté.
4. Sorties intermédiaires dans `data-brute/` (`boamp_brut.json`, `pertinents*.json`, `rejetes*.json`, `ted_notices.json`).
5. Sorties propres à la racine : `collecte-*.json` et `collecte-*.md` du jour.

## Mise à jour des priorités

- Les priorités recommandées (P1 / P2 / P3) sont **recalculées à chaque scraping quotidien**, juste après le rafraîchissement de 08:12 : les avis expirés sortent, les nouveaux avis forts entrent, les rangs sont refaits selon les mêmes critères (périmètre solo, vraie prestation digitale, temps restant avant la date limite, pondération technique/prix quand elle est publiée).
- À chaque changement de classement, le fichier `PRIORITES-RECOMMANDEES.md` est mis à jour **et republié sur GitHub** dans la foulée (dépôt public louanbardou/opportunites-business). S'il n'y a aucun changement, le fichier n'est pas retouché.
- La routine dédiée est `opportunites-priorites-github-daily`, quotidienne vers 09:00 (Europe/Paris), après le scraping.

## Règles de tri et de mise en avant

- Un avis déjà présent dans le registre n'est jamais réinséré : contrôle par identifiant BOAMP / TED.
- Les colonnes de curation `priorite` et `jouabilite` survivent aux rafraîchissements : un rafraîchissement n'écrase jamais le tri manuel.
- Les entrées du Top sont protégées de l'élagage automatique.
- Monte dans « Le top — jouables en solo » tout avis qui réunit :
  - prestation de service digitale réelle (pas seulement des licences),
  - périmètre compatible avec une candidature solo,
  - date limite laissant le temps de monter le dossier,
  - dépôt électronique identifié.
- Badge « Limite » quand la part service est faible ou le périmètre ambigu (ex. licences + expertise, expertise sur un outil précis type QlikSense).
- Aucun montant n'est inventé : quand l'avis ne publie pas d'estimation, le champ reste vide et seuls des ordres de grandeur de marché peuvent être donnés à part, présentés comme tels.

## Top actuel (24 décembre 2026, 13 entrées — après filtre « remote intégral »)  

Critère ajouté le 24 décembre 2026 : aucun déplacement, aucun présentiel. Vérification sur le texte intégral des avis BOAMP. Écartées : CSTB et Creuse (prestations sur site écrites dans l'avis, incompatibles), Decoset / Hall 9 (réunions et formations à Balma / Toulouse, risque fort), Aveyron (audition obligatoire, modalité non précisée). 

1. Var Habitat — 25/01/2027
2. Musée de l'Armée — 14/01/2027
3. EPLEFPA Besançon — 15/01/2027
4. EPT Plaine Commune « Bien VU », évolutions applicatives + MCO — 28/01/2027
5. AGS, expertise DATA (60 % technique / 40 % prix) — 21/01/2027
6. CDT Savoie — 14/01/2027
7. Rennes — 15/01/2027
8. Arts Décoratifs PWA — 18/01/2027
9. Cannes Seniors — 21/01/2027
10. Agence de l'eau SIG — 25/01/2027
11. Roannais — 26/01/2027
12. Ferney-Voltaire — 26/01/2027
13. RIVAGE / La Rochelle — 27/01/2027

Aucun des 13 avis n'autorise explicitement le télétravail : pour chacune, la clause de présence du DCE reste la vérification prioritaire avant rédaction du dossier.

## Pièces généralement demandées (rappel pour la candidature)

- SIRET / APE, extrait RNE
- Attestation de régularité fiscale
- Attestation de vigilance URSSAF de moins de 6 mois
- RIB, attestation RC professionnelle si exigée
- DC1, DC2 ou DUME
- Book de références (SELEGO, Etustock, ladonu / wha.)
- Moyens humains et techniques, 1 page
- Par offre : acte d'engagement, mémoire technique, bordereau de prix, planning
- Détail complet : `checklist-candidature-15-marches-2026-12-24.md`

## Définition technique de la routine planifiée

```
id: opportunites-digital-daily-refresh
enabled: true
owner: space:opportunites-business-appels-d-offres-digital
execution:
  kind: space_action
  slug: opportunites-business-appels-d-offres-digital
  action: refreshOpportunities
  args: {}
mode: task
schedule:
  kind: daily
  timezone: '@user.current'
  time: 08:12:23
```

Note : le code interne de l'action `refreshOpportunities` vit dans l'espace Muse et ne peut pas être exporté tel quel. Cette fiche, les scripts de `scripts/` et les modes d'emploi de `docs/` décrivent et reproduisent l'intégralité de la logique de collecte, de filtrage et de classement.
