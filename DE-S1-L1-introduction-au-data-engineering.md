# Data Engineering — Semaine 1, Leçon 1 : Introduction au Data Engineering

**Séance 1 (mercredi) : théorie et démonstrations** · Durée : 1 h 30 à 2 h · Niveau : débutant

> Cette leçon contient des termes anglais techniques, repérés en **gras anglais**. Ce sont les mots que tu entendras en entreprise avec des anglophones. Un glossaire et quelques phrases de travail sont en fin de leçon.

---

## 1. Objectifs d'apprentissage

À la fin de cette leçon, tu dois être capable de :

1. Définir le **Data Engineering** avec tes propres mots.
2. Distinguer un **Data Engineer**, un **Data Analyst** et un **Data Scientist**.
3. Décrire le **cycle de vie des données** (*data lifecycle*).
4. Classer des sources de données (structurées, semi-structurées, non structurées).
5. Dessiner l'architecture générale d'un système de données.
6. Expliquer ce qu'est un **data pipeline** et ce qui fait qu'il est « professionnel ».
7. Situer les outils de la formation dans l'écosystème.

**Prérequis** (revus dans la séance de rappel) : clé primaire / clé étrangère, différence CSV / JSON, idée générale d'un pipeline, lecture d'un fichier CSV en Python.

---

## 2. Qu'est-ce que le Data Engineering ?

### Définition

Le **Data Engineering** est la discipline qui **conçoit, construit et maintient les systèmes** qui collectent, transportent, transforment, stockent et mettent à disposition les données, de façon **fiable**, **automatique** et **à l'échelle**.

### Analogie

Pense au réseau d'eau d'une ville. Les **Data Engineers** construisent et entretiennent les captages, les canalisations et les stations de traitement. Les analystes et les scientifiques des données sont ceux qui *utilisent* l'eau. Si les tuyaux fuient ou si l'eau est sale, personne ne peut travailler correctement.

On résume souvent cette idée par : **« garbage in, garbage out »** (des données mauvaises en entrée donnent des résultats mauvais en sortie).

### Cas réel

Une boutique en ligne a ses commandes dans une base PostgreSQL, ses paiements chez un prestataire accessible par **API**, et ses visites dans des fichiers de **logs**. Le directeur veut, chaque matin, un tableau de bord des ventes par région. Quelqu'un doit :

- aller chercher les données aux trois endroits,
- les nettoyer et les relier,
- les stocker au bon format,
- les mettre à disposition,
- et faire tout ça **tous les jours, sans intervention, même si une source tombe en panne**.

Ce « quelqu'un » est le Data Engineer.

---

## 3. Data Engineer, Data Analyst, Data Scientist

| | **Data Engineer** | **Data Analyst** | **Data Scientist** |
|---|---|---|---|
| Question centrale | Comment faire arriver des données fiables, au bon endroit, au bon moment ? | Que disent les données sur ce qui s'est passé ? | Que peut-on *prédire* ou *automatiser* avec les données ? |
| Livrables | **Pipelines**, bases, infrastructure de données | Rapports, **dashboards** | Modèles statistiques et de machine learning |
| Outils typiques | Python, SQL, Airflow, Spark, Docker | SQL, outils de BI, tableurs | Python, statistiques, bibliothèques de ML |
| Dépend de | Les sources de données | Le travail du Data Engineer | Le travail du Data Engineer |

**À retenir** : un analyste ou un scientifique ne peut travailler que sur des données déjà disponibles et propres. Le Data Engineer est en **amont** : sans lui, les autres n'ont rien (ou presque rien) à analyser.

---

## 4. Le cycle de vie des données (*data lifecycle*)

```
 Génération  ->  Collecte  ->  Stockage  ->  Transformation  ->  Exploitation
 (generation)    (ingestion)   (storage)     (transformation)    (serving)
```

| Étape | Ce qui se passe | Exemple |
|---|---|---|
| **Generation** | Les données sont produites par une application, un capteur, un utilisateur | Un client passe une commande |
| **Ingestion** | On récupère la donnée là où elle est produite | Un script lit les nouvelles commandes chaque nuit |
| **Storage** | On la conserve dans un système adapté | Dans PostgreSQL ou dans des fichiers Parquet |
| **Transformation** | On nettoie, on corrige, on enrichit, on agrège | Suppression des doublons, calcul des ventes par mois |
| **Serving** | On met le résultat à disposition | Un dashboard, une API, un jeu de données pour un modèle |

Autour de tout ça, des préoccupations **transversales** : la **sécurité**, la **qualité** des données, l'**orchestration** (planifier et enchaîner les tâches), la **supervision** (logs, alertes).

---

## 5. Les sources de données

### Par structure

| Type | Définition | Exemples |
|---|---|---|
| **Structured** (structurées) | Lignes et colonnes avec un schéma fixe | Table SQL, fichier CSV |
| **Semi-structured** (semi-structurées) | Organisées, mais flexibles ou imbriquées | JSON, XML |
| **Unstructured** (non structurées) | Pas de schéma exploitable directement | Images, audio, PDF scannés, texte libre |

### Par origine

- **Bases de données applicatives** (celles qui font tourner une application).
- **APIs** (par exemple une API météo ou de paiement).
- **Fichiers** (CSV, JSON, Excel déposés par un partenaire).
- **Logs** (journaux de serveurs, d'applications).
- **Capteurs** et objets connectés (**IoT**).
- **Flux d'événements** (clics, messages envoyés en continu).

### Deux modes d'arrivée

- **Batch** : on traite des données par paquets, à intervalles réguliers (toutes les nuits, par exemple).
- **Streaming** : on traite les données au fur et à mesure qu'elles arrivent.

Nous reviendrons en détail sur cette différence en semaines 4 et 7. Pour l'instant, retiens simplement qu'il en existe deux.

---

## 6. Architecture générale d'un système de données

```
 SOURCES               INGESTION          STOCKAGE            TRANSFORMATION        EXPLOITATION
 -----------           ---------          --------            --------------        ------------
 Base de l'app  --\                      +-----------+                              Tableau de bord
 API externe    ----> Scripts / outils ->| Zone brute|-> Nettoyage, jointures ->    API / export
 Fichiers CSV   --/   d'extraction       | (raw)     |   agrégations                Modèle de ML
 Logs, capteurs                          +-----------+   -> Zone propre (clean)

      ^----------------- ORCHESTRATION (planifier, enchaîner, relancer) ------------------^
      ^----------------- MONITORING (logs, alertes, qualité des données) ------------------^
```

Idée importante : on **garde souvent les données brutes** (*raw data*) intactes, puis on construit des versions nettoyées à côté. Ainsi, si une transformation est fausse, on peut la refaire sans avoir perdu la donnée d'origine.

**Conséquence d'architecture** : séparer les étapes rend le système plus facile à tester, à réparer et à faire évoluer. Mais ça ajoute aussi des composants à maintenir. Un bon ingénieur choisit la **complexité utile**, pas la complexité maximale.

---

## 7. Qu'est-ce qu'un data pipeline ?

Un **data pipeline** est une **chaîne automatisée d'étapes** qui déplace et transforme des données d'une source vers une destination.

### Ce qui distingue un pipeline « professionnel »

| Propriété | Question à se poser |
|---|---|
| **Reliability** (fiabilité) | Que se passe-t-il si une étape échoue ? |
| **Idempotence** | Si je relance le pipeline, obtiens-je le même résultat sans doublons ? |
| **Observability** (observabilité) | Puis-je voir ce qui s'est passé grâce aux logs ? |
| **Scalability** | Continue-t-il à marcher si les données sont 100 fois plus nombreuses ? |
| **Maintainability** | Quelqu'un d'autre peut-il le lire, le tester et le modifier ? |

On ne construit pas tout ça dès la semaine 1, mais **tu dois savoir que ces exigences existent**, car elles guident chaque choix du programme.

### Liens avec le reste de ton parcours

| Technologie | Rôle dans un pipeline |
|---|---|
| **Python** | Écrire l'extraction et la transformation (ta fonction sur le CSV en est une mini-version) |
| **SQL** / PostgreSQL | Interroger et stocker les données |
| **Linux** | Faire tourner les scripts sur un serveur, les planifier, lire les logs |
| **Git** / GitHub | Versionner le code du pipeline |
| **Docker** | Rendre l'environnement reproductible |

---

## 8. Démonstration : un mini-pipeline

Crée un fichier `ventes.csv` :

```
id,produit,montant
1, Savon ,500
2,Riz,1200
2,Riz,1200
3,Huile,900
```

Il contient volontairement un **doublon** (la ligne 2 apparaît deux fois) et un produit mal formaté (`" Savon "`).

Voici un pipeline **ETL** minimal (*Extract, Transform, Load*), avec uniquement la bibliothèque standard de Python :

```python
import csv
import sqlite3


def extract(chemin):
    """Lit le fichier CSV et renvoie une liste de dictionnaires."""
    with open(chemin, newline="", encoding="utf-8") as f:
        return list(csv.DictReader(f))


def transform(lignes):
    """Supprime les doublons et nettoie les valeurs."""
    deja_vus = set()
    propres = []
    for ligne in lignes:
        if ligne["id"] in deja_vus:
            continue  # doublon : on l'ignore
        deja_vus.add(ligne["id"])
        propres.append(
            (int(ligne["id"]), ligne["produit"].strip().lower(), float(ligne["montant"]))
        )
    return propres


def load(lignes, chemin_base):
    """Insère les lignes nettoyées dans une base SQLite."""
    with sqlite3.connect(chemin_base) as conn:
        conn.execute(
            "CREATE TABLE IF NOT EXISTS ventes "
            "(id INTEGER PRIMARY KEY, produit TEXT, montant REAL)"
        )
        conn.executemany("INSERT INTO ventes VALUES (?, ?, ?)", lignes)


if __name__ == "__main__":
    brutes = extract("ventes.csv")
    propres = transform(brutes)
    load(propres, "ventes.db")
    print(f"{len(propres)} lignes chargées")
```

**Ce que tu dois observer** :

- Lance le script une première fois : il affiche `3 lignes chargées`.
- Les trois fonctions correspondent exactement aux trois lettres de **ETL**.
- La fonction `extract` charge tout le fichier en mémoire (`list(...)`) : acceptable ici, mais problématique pour un très gros fichier. Tu connais déjà la raison.

**Documentation à consulter** (apprendre à chercher fait partie de la formation) : documentation officielle Python, modules `csv` et `sqlite3`.

---

## 9. L'écosystème, vu de loin

| Catégorie | Technologies (étudiées dans ce programme) |
|---|---|
| Langages | Python, SQL |
| Traitement de données | Pandas, NumPy, PySpark |
| Stockage | PostgreSQL, MongoDB, Parquet, **data warehouse**, **data lake** |
| Orchestration | Apache Airflow |
| Big Data | Hadoop, HDFS, Apache Spark |
| Streaming | Apache Kafka |
| Infrastructure | Linux, Docker, Docker Compose |
| Outils professionnels | Git, GitHub, tests, logs, documentation |

Nous n'allons pas tout survoler : nous allons **maîtriser les outils essentiels** un par un. Cette carte sert seulement à te situer.

---

## 10. Exercices

Écris tes réponses toi-même. **Les corrections ne sont pas fournies** : je les analyserai quand tu me les enverras.

**Exercice 1 : définition**
Définis le Data Engineering en deux phrases avec tes propres mots. Puis explique en une phrase ce qui le distingue du travail d'un Data Analyst.

**Exercice 2 : qui fait quoi ?**
Pour chaque tâche, indique si elle revient plutôt au Data Engineer, au Data Analyst ou au Data Scientist, et justifie en une phrase :
- a) Construire un modèle qui prédit quels clients vont partir.
- b) Écrire le script qui charge les ventes dans la base chaque nuit.
- c) Créer un tableau de bord qui montre les ventes par mois.

**Exercice 3 : classer des sources**
Pour chacune de ces sources, indique son type (structurée, semi-structurée ou non structurée) et le mode d'arrivée le plus probable (batch ou streaming) :
- a) Une table `clients` dans PostgreSQL.
- b) La réponse JSON d'une API météo.
- c) Un fichier de logs d'un serveur web.
- d) Des mesures envoyées chaque seconde par un capteur de température.
- e) Des factures PDF scannées.

**Exercice 4 : architecture**
Pour une boutique en ligne, dessine en texte (comme au paragraphe 6) un système de données avec : au moins trois sources, une étape d'ingestion, un stockage, une transformation et une exploitation. Indique sur chaque flèche si c'est du batch ou du streaming.

**Exercice 5 : lire du code**
Pour le script du paragraphe 8 :
1. Explique ce que fait chaque fonction.
2. Que se passe-t-il quand tu **lances le script une deuxième fois** ? Exécute-le pour vérifier, et colle le message obtenu.
3. Explique avec tes mots pourquoi (indice : pense à la clé primaire).
4. Cette propriété est le contraire de l'**idempotence**. Sans écrire de code, propose une idée pour la corriger.

**Exercice 6 : penser en ingénieur**
Imagine que ton pipeline tourne chaque nuit en production. Liste **trois choses** qui peuvent mal se passer, et ce que tu mettrais en place pour chacune.

---

## 11. Évaluation (séance 2, samedi)

La séance du samedi comprendra :

- un test théorique (définitions, rôles, cycle de vie, sources),
- une partie pratique sur le script du paragraphe 8,
- un problème d'architecture à résoudre,
- une note sur 100, une analyse de tes lacunes et des recommandations.

**Seuil de validation : 80/100.** En dessous, des exercices de consolidation sont prévus avant de passer à la semaine suivante.

---

## 12. Glossaire anglais / français

| Anglais | Français |
|---|---|
| data pipeline | chaîne de traitement de données |
| ingestion | collecte / ingestion |
| batch | traitement par lots |
| streaming | traitement en flux continu |
| raw data | données brutes |
| schema | schéma (structure d'une table ou d'un fichier) |
| data warehouse | entrepôt de données |
| data lake | lac de données |
| ETL (*Extract, Transform, Load*) | extraire, transformer, charger |
| source / sink | source / destination |
| orchestration | planification et enchaînement des tâches |
| idempotent | qui donne le même résultat si on le relance |
| dashboard | tableau de bord |
| stakeholder | partie prenante (la personne qui a besoin des données) |

## 13. Phrases utiles au travail

- *"I'm a data engineer. I build and maintain the data pipelines."*
- *"The pipeline failed last night because the source API was down."*
- *"We load the raw data first, then we clean it."*
- *"Is the job idempotent? Can I safely re-run it?"*
- *"Who is the stakeholder for this dashboard?"*

À toi : choisis-en deux et reformule-les avec tes propres mots, à l'oral si possible.

---

## 14. À retenir

1. Le Data Engineer construit et maintient les systèmes qui rendent les données **disponibles, fiables et utilisables**.
2. Il travaille **en amont** de l'analyste et du scientifique des données.
3. Le cycle de vie : génération, collecte, stockage, transformation, exploitation.
4. Un pipeline professionnel doit être **fiable, idempotent, observable, scalable et maintenable**.
5. Chaque étape (extraction, transformation, chargement) peut échouer : c'est ce qu'on apprend à anticiper.
