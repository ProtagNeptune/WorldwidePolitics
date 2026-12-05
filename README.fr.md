[English](/README.md) [Français](/README.fr.md)

# Worldwide Politics Promise Tracker
<!-- translation-of: 4c714e08e15a -->

Un suivi ouvert et mondial des promesses politiques et des engagements internationaux : qui a promis quoi, et si la promesse a été tenue. Site : https://protagneptune.github.io/WorldwidePolitics/index.fr.html

Ce dépôt contient le site public. Un script le construit à partir du dépôt de données du projet, [PromiseTracker](https://github.com/ProtagNeptune/PromiseTracker) (privé *pour l'instant*), et le met à jour automatiquement.

> **État : prototype à un stade précoce.** La méthodologie est un brouillon. Les données couvrent les rapports de chaque pays dans le cadre de l'accord de Paris. Elles couvrent aussi les engagements de dépenses de défense de chaque membre de l'OTAN. Ces deux ensembles sont importés de données officielles. Elles comptent aussi un nombre croissant de promesses étudiées. Les promesses sont *pour l'instant* surtout celles de quelques grands acteurs : les États-Unis, la Chine, l'Inde, la France et l'UE. La couverture des autres pays augmente, et les propositions pour tout pays sont les bienvenues. Des agents d'IA étudient les fiches. Un autre agent vérifie chaque fiche. Les fiches peuvent contenir des erreurs, et tout le monde peut les contester. Le site ne publie aucun score tant qu'un acteur n'a pas assez de promesses vérifiées.

Pour contester une fiche, proposer une promesse ou signaler une erreur, [ouvrez un ticket ici](https://github.com/ProtagNeptune/WorldwidePolitics/issues/new/choose). Les modèles vous guident. Voir [CONTRIBUTING.fr.md](CONTRIBUTING.fr.md) pour savoir comment contribuer.

## Ce que le site suit

Les promesses de six types d'acteurs, dans l'ordre de leur autorité formelle sur les personnes. Chaque type a sa propre page sur le site :

- **[Pays](https://protagneptune.github.io/WorldwidePolitics/countries.fr.html)** : engagements internationaux (traités, déclarations de sommets, promesses). Aussi les plans nationaux et les cibles inscrites dans la loi, avec un score à part
- **[Gouvernements](https://protagneptune.github.io/WorldwidePolitics/governments.fr.html)** : programmes, accords de coalition
- **[Régions](https://protagneptune.github.io/WorldwidePolitics/regions.fr.html)** (États des États-Unis, provinces, Länder, régions…) : cibles de leurs lois et de leurs programmes. Leur score est à part de celui de leur pays
- **[Organisations](https://protagneptune.github.io/WorldwidePolitics/organisations.fr.html)** : leurs propres engagements et cibles. Ce sont des organisations publiques internationales (par exemple l'UE, l'OMS, la Banque mondiale, les agences de l'ONU et la Croix-Rouge). Les organisations nationales sont présentes aussi : banques centrales, agences publiques et entreprises publiques. Le projet suit aussi les ONG et les fondations qui agissent dans plusieurs pays. Pendant l'essai, le site n'affiche pas leurs nouvelles fiches
- **[Partis](https://protagneptune.github.io/WorldwidePolitics/parties.fr.html)** : programmes électoraux
- **[Politiques](https://protagneptune.github.io/WorldwidePolitics/politicians.fr.html)** : promesses de campagne, déclarations

Chaque acteur reçoit un score de confiance dès qu'il a assez de promesses vérifiées. Ce score n'est comparé qu'avec celui des acteurs du même type. Les pays, les organisations internationales, et les ONG et fondations reçoivent aussi un score international, sur leurs seuls engagements internationaux. Voir la [méthodologie, section 6](https://protagneptune.github.io/WorldwidePolitics/methodology.fr.html#6) pour toutes les règles.

## Organisation du dépôt

Dans l'ordre où GitHub les affiche : d'abord les dossiers, puis les fichiers, par ordre alphabétique. Chaque page existe en Simple English (`.html`) et en Français Simple (`.fr.html`), côte à côte. C'est aussi le cas de chaque fichier Markdown (`.md` et `.fr.md`).

```
.github/
  ISSUE_TEMPLATE/             formulaires pour contester, proposer une promesse ou signaler une erreur, dans les deux langues
actor/                        une page par acteur
commitment/                   une page par engagement multilatéral
data/
  promisetracker.json         toutes les fiches, avec leurs traductions vérifiées, dans un seul fichier
  scores.json                 tous les scores
promise/                      une page par promesse, avec son historique et ses sources
about.fr.html                 la page À propos, en français
about.html                    qui tient le site à jour et comment contribuer
apple-touch-icon.png          icône sur l'écran d'accueil des appareils Apple
CONTRIBUTING.fr.md            comment contribuer, en français
CONTRIBUTING.md               comment contribuer
countries.fr.html             liste des pays, en français
countries.html                liste des pays
favicon-32.png                icône pour les navigateurs plus anciens
favicon.svg                   icône dans les onglets du navigateur
governments.fr.html           liste des gouvernements, en français
governments.html              liste des gouvernements
icon-192.png                  icône d'application
icon-512.png                  icône d'application, grande
icon-maskable-512.png         icône d'application pour les icônes à forme d'Android
index.fr.html                 la vue d'ensemble, en français
index.html                    vue d'ensemble : résumé, accès par type d'acteur, mises à jour récentes
LICENSE                       AGPL-3.0 (code)
LICENSE-CONTENT.txt           DbCL-1.0 (contenus individuels des données)
LICENSE-DATABASE.txt          ODbL-1.0 (données)
manifest.webmanifest          permet d'installer le site comme une application
methodology.fr.html           la méthodologie, en français
methodology.html              les règles : ce qui compte comme une promesse, statuts, scores
organisations.fr.html         liste des organisations, en français
organisations.html            liste des organisations, internationales et nationales
parties.fr.html               liste des partis, en français
parties.html                  liste des partis
politicians.fr.html           liste des responsables politiques, en français
politicians.html              liste des responsables politiques
README.fr.md                  ce fichier, en français
README.md                     ce fichier
regions.fr.html               liste des régions, en français
regions.html                  liste des régions
SECURITY.fr.md                la politique de sécurité, en français
SECURITY.md                   comment signaler un problème de sécurité en privé
ServiceWorker.js              nécessaire pour installer le site comme une application
style.css                     les styles du site
```

## Licences

| Quoi | Licence | Texte complet |
|---|---|---|
| **Données** : les fiches affichées sur le site, `data/promisetracker.json` et `data/scores.json` | [Open Database License v1.0 (ODbL-1.0)](https://opendatacommons.org/licenses/odbl/1-0/) | [LICENSE-DATABASE.txt](LICENSE-DATABASE.txt) |
| **Contenus individuels** de la base de données | [Database Contents License v1.0 (DbCL-1.0)](https://opendatacommons.org/licenses/dbcl/1-0/) | [LICENSE-CONTENT.txt](LICENSE-CONTENT.txt) |
| **Code** : les modèles HTML, le CSS et le JavaScript du site | [GNU Affero General Public License v3.0 (AGPL-3.0)](https://www.gnu.org/licenses/agpl-3.0.html) | [LICENSE](LICENSE) |

### Données

La base de données de Worldwide Politics Promise Tracker, ce sont les fiches affichées sur ce site et les fichiers `data/promisetracker.json` et `data/scores.json`. Elle est disponible sous l'[**Open Database License v1.0 (ODbL-1.0)**](https://opendatacommons.org/licenses/odbl/1-0/). Le texte complet est dans [LICENSE-DATABASE.txt](LICENSE-DATABASE.txt).

Les droits éventuels sur les contenus de la base de données sont sous la [**Database Contents License v1.0 (DbCL-1.0)**](https://opendatacommons.org/licenses/dbcl/1-0/). Le texte complet est dans [LICENSE-CONTENT.txt](LICENSE-CONTENT.txt).

En bref, vous pouvez copier, utiliser et adapter les données, y compris pour un usage commercial, si vous faites trois choses :

1. **Citer la source**, par exemple : *« Données de [Worldwide Politics Promise Tracker](https://protagneptune.github.io/WorldwidePolitics/index.fr.html), ODbL-1.0 »* ;
2. **Partager dans les mêmes conditions** : publier toute version adaptée de la base de données sous l'ODbL aussi ;
3. **Garder l'accès ouvert** : si vous la partagez avec des restrictions techniques (par exemple des DRM), donner aussi une version sans ces restrictions.

Ce résumé ne remplace pas le texte de la licence.

### Ce que cela ne couvre pas

- **Les œuvres de tiers** derrière les liens vers les sources et les preuves (articles, documents officiels, rapports) gardent leurs propres conditions. La base de données ne contient que des liens vers elles.
- **Les citations** sont de courts extraits de déclarations publiques, donnés comme référence. Les droits éventuels sur ces citations restent à leurs auteurs.

### Code

Le code du site (ses modèles HTML, son CSS et son JavaScript) est sous la [GNU Affero General Public License v3.0 (AGPL-3.0)](https://www.gnu.org/licenses/agpl-3.0.html) : voir [LICENSE](LICENSE). Vous pouvez l'utiliser, le modifier et le partager, y compris pour un usage commercial. Si vous distribuez une version modifiée, vous devez rendre son code source accessible sous la même licence. Si des personnes utilisent votre version modifiée par un réseau, vous devez leur proposer son code source sous cette licence. Copyright (C) 2026 ProtagNeptune et les contributeurs de Worldwide Politics Promise Tracker.
