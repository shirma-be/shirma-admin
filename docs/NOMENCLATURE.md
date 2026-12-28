# Nomenclature des fichiers (STRAPS_GROUP V2)

Références : *Manuel de nomenclature STRAPS_GROUP, V2 du 25.12.2026* et *Fiche nomenclature STRAPS_GROUP du 25.12.2026* (résumé d'une page, repris ci-dessous) (document complet conservé hors du dépôt, dans les fichiers du projet : le site publie ce dossier).
Tout fichier **généré par l'application** (baux, conventions, courriers…) suit cette règle,
via `docName()` dans `index.html`. Les documents **déposés** dans la fiche d'un locataire ou d'un candidat sont renommés à l'enregistrement (`tenDocName()`) ; les fichiers déjà enregistrés gardent leur nom.

## Règle appliquée par l'application

`AAAA.MM.JJ_TYPE_CODE_NOMS_DESCRIPTION.ext`

- Ordre fixe : DATE, TYPE, CODE (immeuble/unité ou société), NOMS, DESCRIPTION ; un élément inutile est omis.
- Majuscules, `_` entre les éléments, sans accents, espaces ni `+`.
- Le point sépare seulement l'immeuble de l'unité : `180_ASTRID.22`, `180_ASTRID.G1`, `180_ASTRID.COM`.
- Locatif : noms de famille seuls (sociétés : nom de la société), dans l'ordre des personnes de la fiche. Baux (générés, signés, enregistrement) : nom de famille de la première personne seulement.
- Date réelle du document (bail : date de signature ; calcul ou courrier d'indexation : date du calcul) ; date inconnue : `0000.00.00`.
- Pas de `FINAL`, `OK`, `DIVERS`, `copie`.

## Types utilisés par l'application

| Document généré | TYPE | Date | Exemple |
|---|---|---|---|
| Convention garage (avant signature) | `CONVENTION_OCCUPATION_PRECAIRE_GARAGE` | signature (sinon jour de génération) | `2026.01.03_CONVENTION_OCCUPATION_PRECAIRE_GARAGE_239_IVOZ.G4_DUPONT.pdf` |
| Convention hall | `CONVENTION_OCCUPATION_PRECAIRE_HALL` | idem | |
| Bail (modèle à signer) | `PROJET_BAIL` | idem | `2026.01.03_PROJET_BAIL_182_ASTRID.31_BLANDIN_GOBLET.pdf` |
| Courrier d'indexation (calcul en dernière page) | `COURRIER_INDEXATION_LOYER` | date du calcul | `2026.12.28_COURRIER_INDEXATION_LOYER_180_ASTRID.22_FAIRON.pdf` |

Autres types du manuel pour les modèles à venir : `BAIL_DEFINITIF`, `ENREGISTREMENT_BAIL`, `ETAT_DES_LIEUX`,
`FICHE_RENSEIGNEMENTS_CANDIDAT_LOCATAIRE`, `CALCUL_INDEXATION_LOYER`, `CARTE_IDENTITE`, `RENON`,
`REPRISE_ENERGIES_ELECTRICITE_GAZ`, `CHANGEMENT_USAGER_EAU_SWDE` / `_CILE` (toujours SORTANT puis ENTRANT).


## Documents déposés (fiche locataire / candidat)

| Document | TYPE | Date |
|---|---|---|
| Bail signé | `CONVENTION_OCCUPATION_PRECAIRE_GARAGE` / `_HALL`, sinon `BAIL_DEFINITIF` | signature du bail |
| Relation d'enregistrement | `ENREGISTREMENT_BAIL` | inconnue : `0000.00.00` |
| Ordre de mission, PV d'entrée | `ORDRE_MISSION_ETAT_DES_LIEUX_ENTREE`, `ETAT_DES_LIEUX_ENTREE` | état des lieux |
| Reprise énergies, eau (entrée) | `REPRISE_ENERGIES_ELECTRICITE_GAZ`, `CHANGEMENT_USAGER_EAU` | état des lieux |
| Lettre de renon, enveloppe | `RENON`, `RENON_…_ENVELOPPE` | date de la poste |
| Documents de sortie | `…_SORTIE` | inconnue : `0000.00.00` |

## Fiche nomenclature (25.12.2026)

`DATE_TYPE_CODE_NOMS_DESCRIPTION.pdf` — tout en majuscules, sans accents ni espaces ; `_` sépare les éléments ; le point sépare l'immeuble de l'unité.

| Code | C'est quoi |
|---|---|
| 180_ASTRID, 182_ASTRID | Immeubles construits, 5 appartements et 4 garages chacun |
| 184_ASTRID | Projet, 5 appartements et 4 garages |
| 186_188_190_ASTRID | Projet, 3 maisons mitoyennes |
| 148_ASTRID | Maison revendue, archives |
| 124_NOUVELLE_ROUTE | Rampe d'accès derrière les terrains Astrid |
| 2_INDUSTRIEL, 7_STATION, 25_VIGNES, 103_TERWAGNE, 105_FONTAINE, 239_IVOZ, 308_RAMIOUL | Autres immeubles |
| SHIRMA, STRAPS, MATHIEU | Sociétés et documents personnels |
| .COM, .11, .G1 | Communs, appartement 11, garage 1 |

| Document | Date à prendre |
|---|---|
| Bail | Signature |
| Acte | Date de l'acte |
| Facture | Date de la facture |
| Permis | Décision |
| Seulement l'année connue | `2019.00.00` |
| Aucune date, après avoir cherché et demandé | `0000.00.00` |

Jamais la date du scan. Les anciens fichiers gardent leur nom. Locataires : noms de famille seulement (baux : première personne seulement, à la demande de Yannick le 28.12.2026). Énergies : sortant puis entrant.

Exemples : `2023.01.27_CERTIFICAT_PEB_239_IVOZ.11_CLASSE_A.pdf`, `2016.03.09_RAPPORT_PREVENTION_INCENDIE_180_182_ASTRID.pdf`,
`2021.05.10_OCTROI_PERMIS_URBANISME_184_186_188_190_ASTRID.pdf`, `2022.10.13_ACTE_AGE_STRAPS_ADAPTATION_STATUTS.pdf`,
`2026.10.12_DECOMPTE_NOTARIAL_2_INDUSTRIEL_STRAPS_CREDIT_05_BELFIUS.pdf`.
