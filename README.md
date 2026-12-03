# Outil terrain biodiversité

Questionnaire de pré-repérage destiné à des non-spécialistes. Il donne une première lecture de la sensibilité biodiversité d'un site à partir d'une seule visite, dans un contexte de due diligence.

> Prototype de travail : les règles sont en cours de calibrage et l'outil ne remplace pas un diagnostic écologique.

## À quoi sert l'outil

L'outil s'adresse à un visiteur qui n'est pas écologue, venu sur le site pour d'autres raisons (technique, foncier, environnement au sens large) et qui ne connaît pas l'historique du site. À partir de ce qu'il voit, l'outil donne un niveau de sensibilité pour chaque groupe (oiseaux, mammifères, chauves-souris, amphibiens, reptiles, libellules, criquets, papillons) et traite à part la zone humide, le cours d'eau, la flore et les habitats. Il indique aussi le type de contrainte attendu si l'enjeu se confirme, ainsi que la liste des éléments à préserver.

Le résultat aide à choisir entre plusieurs sites, à écarter en amont les secteurs sensibles, puis à cadrer le diagnostic écologique à commander. L'outil n'évalue pas l'impact d'un projet, ce qui suppose un projet au moins esquissé. Il ne localise pas les enjeux et ne conclut jamais à l'absence d'espèces protégées. Un résultat « Faible » n'est délivré que sous conditions ; quand elles ne sont pas réunies, le résultat est « Indéterminée ».

## Contenu du dépôt

| Dossier | Contenu |
| --- | --- |
| `app/` | Prototype de web app terrain : tuiles illustrées, fiche d'exemple avec photos à l'appui long (`app/photos/`), résultats et résumé à copier. La page s'ouvre directement dans un navigateur, qui garde les réponses en stockage local. Version en ligne : https://anthalk.github.io/outil-terrain-biodiversite/ |
| `excel/` | Version Excel V2 (`Outil_terrain_biodiversite_V2.xlsx`) et script Python qui la génère (`construire_excel.py`, openpyxl). |
| `moteur/` | Moteur V3 en Python (`engine_v3.py`) : table de décision, signal d'alerte du score et conditions du « Faible ». |
| `docs/` | Table de décision V3 (`table_de_decision.md`) : conventions, règles par groupe, décisions prises et points ouverts. |
| `validation/` | Test à l'aveugle sur 50 avis publics de MRAe : tableau de comparaison, données de codage et scripts d'analyse. |

## Versions

La V2, utilisée par l'Excel et le prototype actuels, repose sur un score additif pondéré par groupe, des planchers sur les éléments déterminants et un croisement avec la sensibilité réglementaire.

Dans la V3 (moteur et table de décision), une table de règles fixe seule le niveau et le type de contrainte de chaque groupe. Le score additif ne sert plus que de signal d'alerte, avec un seuil de 30 % appliqué aux seuls vertébrés. La V3 reste à intégrer dans l'Excel et le prototype.

Les types de contrainte sont codés de C0 à C3 : C0, aucune contrainte attendue ; C1, calendrier de travaux ; C2, expertise avant travaux ; C3, inventaires saisonniers, avec dérogation ou compensation possibles.

## Validation sur 50 avis de MRAe

Le test s'est fait en deux passes. La description physique du site, tirée de chaque avis, a d'abord été codée en réponses au questionnaire, et les sorties de l'outil ont été figées. Les conclusions écologiques de l'avis ont ensuite été extraites et comparées à ces sorties. L'échantillon compte 18 plateformes logistiques, 13 projets photovoltaïques ou agrivoltaïques, 8 ZAC ou lotissements, 7 data centers et 4 autres projets.

Le tableau donne, pour chaque groupe, le nombre de sites détectés parmi ceux où l'avis relève un enjeu (règles actuelles, réponses non décrites traitées comme « Non ») :

| Groupe | Détectés |
| --- | --- |
| Oiseaux | 26/32 |
| Chauves-souris | 18/27 |
| Amphibiens | 11/16 |
| Reptiles | 6/17 |
| Insectes | 10/11 |
| Zones humides | 18/19 |
| Flore | 2/12 |
| Mammifères | 7/9 (9 sur-alertes sur 12 sites sans enjeu) |

Un « Faible » est fiable : on compte de 1 à 4 faux « Faible » globaux sur 50 sites selon le traitement des réponses non décrites. L'outil discrimine en revanche peu, puisque 43 sites sur 50 sortent en « Modérée » ou « Forte ». La flore et les reptiles sont les principaux angles morts. Des règles candidates (RE8, OI11, OI12, CS7) améliorent la détection sans ajouter de sur-alerte, mais elles risquent d'être trop ajustées à l'échantillon et ne sont pas intégrées.

Pour relancer l'analyse :

```bash
cd validation
python3 analyse.py non   # réponses non décrites traitées comme « Non »
python3 analyse.py nsp   # réponses non décrites conservées en « pas sûr »
```

Le test a ses limites. Les avis de MRAe décrivent les sites de façon inégale, le codage s'est fait à partir du texte et non d'une visite, et l'échantillon penche vers les projets soumis à évaluation environnementale.

## Pistes de travail

- Intégrer la V3 dans l'Excel et le prototype.
- Ajouter une tuile « grandes cultures, plaine ouverte » (Œdicnème criard, busards).
- Rendre systématique la vérification des zones humides au bureau, sur les cartes de prélocalisation.
- Séparer, parmi les résultats « Modérée », les cas qui ne demandent qu'un calendrier de ceux qui demandent une expertise.
- Trancher l'usage de l'ancienneté du site (H1).
- Ajouter ensuite un tableau de bord et la gestion de portefeuilles de sites.

## Licence

Aucune licence n'est définie pour l'instant, ce qui revient à tous droits réservés.

Les photos de `app/photos/` viennent de Wikimedia Commons et restent sous leur propre licence (CC0, CC BY, CC BY-SA ou domaine public). L'auteur et la licence de chaque photo figurent dans l'outil et dans [CREDITS.md](CREDITS.md).
