# Impalink : analyse d'impact SAS sur vos pull requests

**[Read in English](README.md)**

Impalink est une Action GitHub d'analyse d'impact et de lignage de données SAS. Quand une
pull request modifie un programme SAS, elle commente les tables et les rapports touchés, la
raison de chaque lien (fichier et ligne) et leur criticité.

L'analyse tourne sur le runner de votre dépôt. **Votre code n'est envoyé nulle part**,
sauf si vous allumez vous-même l'aide par IA, éteinte par défaut.

## Ce que vous verrez

Extrait d'un commentaire, après la modification d'un calcul de montant :

> **1 table modifiée, 6 éléments touchés ensuite : 3 sorties critiques et 3 tables temporaires.**
>
> **Avant de fusionner :** revalidez `dm.export_fidelite`, `dm.reg_tva`, `ca_region.csv`.
>
> | Élément | Type | Criticité | Pourquoi ce lien |
> |---|---|---|---|
> | `dm.export_fidelite` | sortie métier | Critique | via `work.ventes_enrichies`, `sas/03_restitutions.sas:25` |
> | `dm.reg_tva` | sortie métier | Critique | via `work.ventes_enrichies`, `sas/03_restitutions.sas:17` |
> | `ca_region.csv` | fichier | Critique | via `work.ca_region`, `sas/03_restitutions.sas:32` |

Impalink signale aussi les sorties qui ne sont plus produites, les fichiers modifiés qu'il
n'a pas analysés, la couverture du dépôt en pourcentage et les points à vérifier.

Quand une macro commune ou un fichier de réglages change, beaucoup de programmes peuvent être
touchés. Le commentaire le dit alors et regroupe les tables temporaires par programme. Au-delà de cinq
sorties critiques, il en nomme cinq et replie les autres. Le rapport liste toujours chaque table.

Quand aucun code SAS ne change, par exemple si seul un commentaire du code est modifié, un court
commentaire le dit.

## Le rapport et le graphe

En haut du commentaire, « Ouvrir le graphe et le rapport complet » ouvre un rapport HTML dans
le navigateur. Il a trois onglets :

- **Ce changement** : le graphe de ce qui est touché, la liste complète et les points à vérifier ;
- **Tout le dépôt** : le graphe de tous vos programmes, avec une recherche et l'impact de chaque élément ;
- **Couverture** : la part des endroits de votre code reliant des tables qu'Impalink a pu suivre, et
  chaque point à vérifier. Un endroit compte une fois, même s'il relie beaucoup de tables.

Vous pouvez télécharger le rapport, l'imprimer ou l'enregistrer en PDF, et exporter la liste
pour Excel (CSV). C'est un seul fichier, lisible hors ligne, gardé avec l'exécution GitHub
(section « Artifacts »). Il contient des noms de tables, de colonnes, de macros et de fichiers, et des
numéros de ligne, jamais votre code. Toute personne qui a accès en lecture au dépôt peut
l'ouvrir. GitHub l'efface après le délai réglé dans votre dépôt.
[Voir un exemple](https://impalink.com/exemple-rapport), ou les commentaires (en anglais) sur de
[vraies pull requests, avec des programmes inventés](https://github.com/k-dalli/impalink-demo/pulls).

## Installer

Ajoutez `.github/workflows/impalink.yml` :

```yaml
name: Impalink, analyse d'impact SAS
on:
  pull_request:
    paths: ["**/*.sas", "**/*.inc", ".github/workflows/impalink.yml"]
permissions:
  contents: read
  pull-requests: write
concurrency:   # un nouvel envoi annule l'analyse de l'ancien code
  group: impalink-${{ github.event.pull_request.number }}
  cancel-in-progress: true
jobs:
  impact:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
        with:
          fetch-depth: 0
      - uses: k-dalli/impalink@v1
        with:
          language: fr
          licence: ${{ secrets.IMPALINK_LICENCE }}   # nécessaire au-delà de 25 programmes
          programmes: "**/*.sas"
```

La pull request qui ajoute ce fichier montre déjà un résultat : ce qu'Impalink a lu dans tout
votre dépôt, la couverture et les tables à changer avec le plus de soin.

Votre dépôt a plus de 25 programmes SAS ? [Demandez une clé d'essai gratuite](https://licences.impalink.com/essai) :
30 jours, tout le dépôt, sans carte. Placez-la dans le secret `IMPALINK_LICENCE`. Les 30 jours commencent
quand vous demandez la clé, et chaque organisation ou compte GitHub a droit à un seul essai : si votre
entreprise doit d'abord approuver l'Action, demandez la clé après.

Pour ranger la clé :

1. Sur GitHub, ouvrez la page de votre organisation, puis **Settings**, **Secrets and variables**, **Actions**.
2. Ajoutez un secret nommé `IMPALINK_LICENCE`, collez-y la clé et donnez-y accès aux dépôts qui contiennent
   du SAS. Avec l'offre gratuite de GitHub, un dépôt privé ne peut pas utiliser un secret d'organisation :
   ajoutez alors le même secret dans les réglages de chaque dépôt.
3. Ouvrez une pull request, ou relancez la dernière analyse dans l'onglet **Actions**.

| Réglage | Défaut | Rôle |
|---|---|---|
| `language` | `en` | `fr` : commentaire, rapport et messages en français. `langue` fonctionne aussi |
| `programmes` | `**/*.sas` | Motifs à analyser, séparés par des virgules. Les fichiers inclus par `%include` suivent |
| `bloquer-si` | `jamais` | `critique` ou `modere` : l'étape échoue si ce niveau est touché, ou si l'impact d'une partie du changement n'est pas évalué (voir plus bas) |
| `commenter` | `true` | `false` : résumé de l'exécution seulement |
| `rapport` | `true` | `false` : ne pas joindre le rapport HTML |
| `licence` | vide | Clé de licence (secret `IMPALINK_LICENCE`), nécessaire au-delà de 25 programmes |
| `ia` | `non` | Aide par IA : `resume`, `couverture`, `demande` ou `tout`. Plusieurs choix possibles, séparés par des virgules |
| `ia-cle` | vide | Votre propre clé d'IA (secret `IMPALINK_IA_CLE`) |
| `ia-adresse` | vide | Autre fournisseur, au format OpenAI `chat/completions`. Vide : Anthropic |
| `ia-modele` | vide | Vide : `claude-sonnet-5-6` chez Anthropic. Nécessaire avec `ia-adresse` |

Pour que le blocage empêche la fusion, rendez la vérification obligatoire dans la
protection de la branche. Dans ce cas, **retirez la ligne `paths`** du workflow : sinon une
pull request sans fichier SAS attend indéfiniment une vérification qui ne se lance pas.

Avec `bloquer-si`, la vérification échoue aussi quand Impalink ne peut pas dire l'impact d'un fichier
modifié : changement sans table reconnue, programme qu'il n'a pas pu lire, ou fichier SAS exclu par
votre réglage `programmes`. Le message nomme les endroits à relire.

### Si votre entreprise limite les Actions

- **Autorisation.** Un administrateur doit parfois autoriser `k-dalli/impalink` dans les réglages Actions de
  l'organisation.
- **Versions figées.** Si vos règles exigent une empreinte complète (SHA), remplacez `@v1` par celle de la
  version choisie, affichée sur sa [page de version](https://github.com/k-dalli/impalink/releases), et faites de
  même pour `actions/checkout`. Chaque version garde sa propre image du moteur : ce que vous avez approuvé ne
  change pas.

## Avant de coder : décrivez le changement

Ouvrez une issue, par exemple « Le taux de TVA passe de 20 % à 21 % », et donnez-lui l'étiquette
`impalink` (à créer une fois). Impalink répond en commentaire : ce qui est à modifier, puis tout ce
qui serait touché, avec le graphe. Modifiez l'issue, et la réponse se met à jour.

- **Vous écrivez un nom exact**, comme `dm.ventes` ou `dm.ventes.montant` : pas besoin d'IA, et rien
  n'est envoyé.
- **Vous écrivez une phrase libre** : avec `ia: demande` et votre propre clé, l'IA propose les tables
  et les colonnes à modifier. Une proposition est gardée seulement si le nom existe dans votre dépôt
  et si un passage de la demande l'appuie. La suite est toujours calculée par Impalink, sans IA.

**Avec un document**, collez son texte dans l'issue, ou ajoutez le fichier au dépôt (Word, PowerPoint,
PDF ou texte ; une autre branche convient) et collez son lien ou son chemin. Au plus 3 documents, 10 Mo
chacun et 50 000 caractères en tout. Dans un dépôt privé, GitHub ne donne pas aux Actions les fichiers
glissés dans une issue : le commentaire dit alors que le document n'a pas été lu.

Un document parle aussi de ce qui ne change pas. Avec l'IA, c'est elle qui trie. Sans IA, tous les noms
exacts qu'il cite sont pris.

Ajoutez `.github/workflows/impalink-demande.yml` :

```yaml
name: Impalink, impact d'une demande
on:
  issues:
    types: [labeled, edited]
permissions:
  contents: read
  issues: write
concurrency: impalink-${{ github.event.issue.number }}
jobs:
  impact:
    if: contains(github.event.issue.labels.*.name, 'impalink')
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: k-dalli/impalink@v1
        with:
          language: fr
          licence: ${{ secrets.IMPALINK_LICENCE }}   # nécessaire au-delà de 25 programmes
          ia: demande                                # facultatif, éteint par défaut
          ia-cle: ${{ secrets.IMPALINK_IA_CLE }}
```

Dans un dépôt public, seule votre équipe peut lancer cette analyse.

## L'aide par IA, si vous la voulez

Elle est **éteinte par défaut**. Avec votre propre clé, elle peut écrire un résumé (`ia: resume`),
proposer une explication pour les points à vérifier (`ia: couverture`), comprendre un changement décrit
dans une issue (`ia: demande`), ou faire les trois (`ia: tout`).

- `resume` envoie des noms de tables, de colonnes et de fichiers, et des numéros de ligne.
- `couverture` envoie aussi une trentaine de lignes de code par point, et quelques lignes d'autres
  programmes qui citent le même nom. Les valeurs qui ressemblent à des mots de passe, des clés ou des
  jetons sont d'abord cachées ; certaines peuvent échapper.
- `demande` envoie le texte de l'issue et de ses documents, les noms de vos tables, colonnes et
  fichiers, et les liens entre eux. Aucune ligne de code ne part.

Tout part directement de votre runner vers le fournisseur que vous choisissez, jamais vers Impalink.
Vous le payez directement. Vérifiez que votre organisation le permet. Ce que l'IA propose est à
vérifier et ne change ni la criticité, ni le blocage.

## La criticité

| Niveau | Quand |
|---|---|
| Critique | Sortie métier (ODS, `PROC EXPORT`, noms `reg_*` ou `export_*`), ou table qui alimente au moins 3 sorties métier |
| Modéré | Table qui alimente 1 ou 2 sorties métier |
| Faible | Peu ou pas d'aval |

Sans sortie métier en aval, le niveau dépend du nombre de tables touchées (au moins 12 :
critique ; au moins 4 : modéré). Une table `work.*` qui n'est pas une sortie n'est jamais
critique.

## Tarifs

| | Prix |
|---|---|
| Dépôt de 25 programmes SAS ou moins | Gratuit |
| Essai de 30 jours, tout le dépôt, une fois par organisation ou compte GitHub | Gratuit, sans carte |
| Jusqu'à 500 programmes, licence par organisation GitHub | 390 $ US par an, plus les taxes applicables |
| Plus de 500 programmes | Écrire à licences@impalink.com |

La licence suit l'organisation GitHub où se trouve le code. Si vous travaillez dans celle de votre
client, c'est elle qui a besoin de la licence.

Tous les fichiers `.sas` du dépôt comptent, quel que soit le réglage `programmes`.
Au-delà de 25 programmes sans licence ni essai valide, Impalink **n'analyse rien** : le commentaire
propose un essai gratuit, une licence, ou de réduire le nombre de programmes. Il n'y a jamais
d'analyse partielle. Si `bloquer-si` est actif, la vérification échoue.

**[Acheter une licence](https://licences.impalink.com/acheter)**. La clé arrive par courriel ;
remboursement complet pendant 14 jours. Voir les [conditions](https://licences.impalink.com/conditions)
et la [confidentialité](https://licences.impalink.com/confidentialite).

## Essayé sur du vrai code SAS

Impalink a été lancé sur des dépôts SAS publics d'instituts de statistique et d'organismes de santé et de
logement, dans plusieurs pays. Ce ne sont pas des clients. Chaque rapport donne la couverture de votre
propre code, en pourcentage.

## Limites

Impalink lit le SAS sans l'exécuter : **un lien peut manquer**.

- **Noms absents de votre code.** Un nom de table lu dans une table, ou connu seulement quand le
  programme tourne, ne peut pas être deviné. Le plus souvent, le rapport liste l'endroit sous
  « Points à vérifier ».
- **Tables créées hors de votre dépôt.** Impalink ne connaît pas leurs colonnes : dans une jointure,
  une colonne sans préfixe peut être rattachée à la mauvaise table. Il ne connaît pas non plus leurs
  bibliothèques : deux `libname` vers le même dossier ne sont rapprochés que si les deux sont dans le
  dépôt, avec le chemin complet.
- **Fichiers hors de votre dépôt.** Un fichier appelé par `%include` n'est lu que s'il est dans le
  dépôt. C'est pareil pour une macro. Un programme que votre code écrit lui-même en tournant n'est
  pas lu.
- **Boucles.** Les boucles `%do` sont suivies quand leurs bornes ou leur liste sont écrites dans le
  code, jusqu'à 500 tours.
- **Instructions SAS rares.** Impalink suit les plus courantes, dont `rename`, `PROC IML` et
  `PROC REPORT`. Une instruction rare peut lui échapper, parfois sans avertissement.
- **SAS Viya.** Impalink suit `PROC CASUTIL`, `PROC FEDSQL`, `PROC DS2` et les actions CAS courantes
  quand le nom des tables est écrit dans le code. Sinon, l'endroit est listé sous « Points à
  vérifier ». Les flux et les notebooks (`.flw`, `.sasnb`) ne sont pas lus.
- **SAS Enterprise Guide.** Les projets (`.egp`) ne sont pas lus : enregistrez leurs programmes en fichiers
  `.sas` dans le dépôt.
- Un changement sans table reconnue est listé sous « Points à vérifier ».
- **Demandes écrites dans une issue.** L'IA voit les noms, pas le code : un nom comme `TX_A` ne lui dit
  pas « TVA ». Une valeur écrite dans un `%let` n'est pas un élément qu'Impalink peut désigner. Les
  images, les documents numérisés et les fichiers Excel ne sont pas lus. Dans un très grand dépôt,
  l'IA choisit parmi les 1 500 noms les plus critiques ; le commentaire le dit.
- Runners Linux x64 avec Docker (ceux de GitHub conviennent). Ni macOS, ni Windows, ni ARM.
- Sur GitHub Enterprise Server, le rapport HTML peut ne pas être joint ; le commentaire reste complet.
- **Pull requests venant d'un fork.** Un fork est une copie de votre dépôt dans un autre compte
  GitHub. Ce cas existe seulement quand des personnes proposent des changements depuis leur propre
  copie, comme dans les projets publics. Si votre équipe travaille directement dans le dépôt, cela ne
  vous concerne pas. Par sécurité, GitHub n'y laisse pas Impalink commenter ni lire votre licence : le
  résultat reste dans le résumé de l'exécution, et au-delà de 25 programmes ces demandes ne sont pas
  analysées.

## Aide

Un bogue, un lien manquant ou une proposition de l'IA erronée ? [Ouvrez une issue](https://github.com/k-dalli/impalink/issues)
ou écrivez à licences@impalink.com, en français ou en anglais. Les issues sont publiques : n'y
collez ni votre code, ni les noms de vos tables, ni votre clé de licence.

## Licence

[Licence d'utilisation d'Impalink](LICENSE) : gratuit jusqu'à 25 programmes par dépôt, payant
au-delà. Ce dépôt contient l'Action et sa documentation. Le moteur est fourni compilé, dans
l'image `ghcr.io/k-dalli/impalink` ; son code source n'est pas public.
