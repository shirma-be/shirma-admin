# Nomenclature des fichiers (STRAPS_GROUP V2)

Référence : *Manuel de nomenclature STRAPS_GROUP, V2 du 25.12.2026* (document complet conservé hors du dépôt, dans les fichiers du projet : le site publie ce dossier).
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
