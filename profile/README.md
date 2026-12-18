# FireViewer

**Préserver, reconstruire et étudier les incendies de végétation à partir de sources vérifiables.**

FireViewer développe des outils de simulation, de cartographie et de reconstitution des incendies de végétation. L’objectif est de proposer des ateliers où le public peut apprendre à lire les traces d’un feu, et un atlas public pour consulter l’évolution documentée des incendies passés. Ces outils sont en recherche et développement.

Le projet rapproche des sources datées, des images autorisées et des données géographiques pour conserver la chronologie d’un feu et rendre visibles les lacunes du dossier.

> **observé ≠ reconstruit ≠ simulé ≠ prédit**

FireViewer ne prédit pas la propagation future. Il n’est ni un service d’alerte, ni une source officielle de sécurité civile, ni un outil de commandement. Une détection n’est pas une coordonnée géographique ; les résultats IA sensibles restent soumis à validation humaine.

## Comprendre le projet

- [Présentation en une page](https://github.com/fireviewer/Fireviewer_doc/blob/main/docs/public/presentations/PRESENTATION_1_PAGE.md).
- [Partenaires et financeurs](https://github.com/fireviewer/Fireviewer_doc/blob/main/docs/public/presentations/PRESENTATION_PARTENAIRES_FINANCEURS.md).
- [Architecture et responsabilités](https://github.com/fireviewer/Fireviewer_doc/blob/main/docs/public/ARCHITECTURE.md).
- [État du projet et limites de réception](https://github.com/fireviewer/Fireviewer_doc/blob/main/docs/public/STATUS.md).

## Architecture et maturité

**Data → Deterministic Perimeter → Simulation** est la chaîne locale de recherche. Elle relie collecte et qualification des preuves, reconstruction de périmètres et rejeu de scénarios par des paquets versionnés.

Le backend conserve les incidents, les droits, les révisions et les décisions de publication. Le frontend porte l’atlas et les interfaces de contribution et de revue. Map Builder / SIM fournit la cartographie et le moteur de simulation depuis un projet externe. La qualification de bout en bout reste à établir.

## Dépôts et ressources

- [Documentation publique](https://github.com/fireviewer/Fireviewer_doc), [Contracts](https://github.com/fireviewer/fireviewer-contracts) et [Fire State](https://github.com/fireviewer/fireviewer-fire-state).
- [Inventaire et responsabilités des dépôts](https://github.com/fireviewer/Fireviewer_doc/blob/main/docs/public/REPOSITORIES.md), avec les conditions d’accès.
- [Hugging Face](https://huggingface.co/fireviewer) et [catalogue public](https://huggingface.co/spaces/fireviewer/README/blob/main/docs/RESOURCE_INDEX.md). Commencer par les corpus V3 et les détecteurs flamme/fumée. Les modèles et corpus de la cascade V2.5 restent des références historiques.

## Gouvernance et soutien

L’association française FIRE-VIEWER assure l’administration et la gestion des ressources qu’elle contrôle. Le développement technique est actuellement assuré principalement par un mainteneur. Les actifs antérieurs et les composants UWD restent soumis à leurs licences ou conventions ; le placement d’un dépôt ne transfère pas les droits.

Les contributions en données, géomatique, recherche, validation, accessibilité, calcul et financement sont utiles. Un soutien ne donne aucune autorité sur les preuves ou les résultats.

[Contribution](https://github.com/fireviewer/.github/blob/main/CONTRIBUTING.md) · [Gouvernance](https://github.com/fireviewer/Fireviewer_doc/blob/main/GOVERNANCE.md) · [Code de conduite](https://github.com/fireviewer/.github/blob/main/CODE_OF_CONDUCT.md) · [Sécurité](https://github.com/fireviewer/.github/blob/main/SECURITY.md) · [Support](https://github.com/fireviewer/.github/blob/main/SUPPORT.md).

**Site institutionnel : [fire-viewer.fr](https://fire-viewer.fr)**
**Contact : contact@fire-viewer.fr**

Revue documentaire du 18 décembre 2026.
