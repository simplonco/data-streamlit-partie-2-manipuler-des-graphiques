---
title: "Streamlit partie 2 - Manipuler des graphiques"
description: "Crée des dashboards avec Streamlit : affichage de données et graphiques Matplotlib, Seaborn, Plotly et Streamlit."
show_toc: true
---

Dans cette partie nous allons explorer quelques méthodes de gestion et d'affichage de données dans Streamlit. Prêt pour créer ton 1er Dashboard ?

![](images/dashboard-streamlit.png)

## Objectifs

À la fin de cette ressource, tu seras capable de :

- ✅ Manipuler des données avec Streamlit
- ✅ Créer un dashboard avec Streamlit

## Pré-requis

Avoir validé les ressources suivantes :

[Voir la ressource "Streamlit partie 1 - Les bases"](https://simplonco.github.io/data-streamlit-partie-1-les-bases/)

[Voir la ressource "Matplotlib introduction"](https://simplonco.github.io/data-matplotlib-introduction/)

[Voir la ressource "Seaborn - Analyse de corrélation"](https://simplonco.github.io/data-seaborn-analyse-de-correlation/)

[Voir la ressource "Plotly Express: Interactive charts"](https://simplonco.github.io/data-plotly-express-interactive-charts/)

## Installer les bibliothèques de graphiques

Dans le terminal de VS Code, active l'environnement virtuel de ton projet (comme dans la partie 1), puis installe Matplotlib, Seaborn et Plotly :

```bash
pip install matplotlib seaborn plotly
```

Pandas est déjà installé avec Streamlit.

## Manipuler des données avec Streamlit

Streamlit permet de facilement lire des données et de les afficher dans tes applications web. Tu trouveras ces fonctions 👉[ici](https://docs.streamlit.io/develop/api-reference/data)👈.

Voyons les principales fonctions :

- [st.dataframe()](https://docs.streamlit.io/develop/api-reference/data/st.dataframe) : Elle prend un objet DataFrame en argument et l'affiche dans un format tabulaire clair et lisible.
- [st.table()](https://docs.streamlit.io/develop/api-reference/data/st.table) : Elle prend une structure de données compatible (liste de listes, NumPy array, DataFrame) et l'affiche dans une table HTML.
- [st.json()](https://docs.streamlit.io/develop/api-reference/data/st.json) : Elle prend un objet JSON en argument et l'affiche dans un format clair et indenté, facilitant sa lecture et sa compréhension.
- [st.metric()](https://docs.streamlit.io/develop/api-reference/data/st.metric) : Elle affiche un indicateur visuel clair et concis pour une métrique importante, comme la progression d'un processus, la performance d'un système ou la valeur d'un KPI.

Les fonctions suivantes sont un peu plus évoluées. Lis la documentation pour mieux savoir t'en servir :

- [st.data_editor()](https://docs.streamlit.io/develop/api-reference/data/st.data_editor) : Elle prend un objet DataFrame ou une liste de listes comme argument et affiche un éditeur de données interactif. Les utilisateurs peuvent visualiser, modifier et enregistrer les données directement dans l'application.
- [st.column_config](https://docs.streamlit.io/develop/api-reference/data/st.column_config) : Ce n'est pas une fonction d'affichage. Ce module regroupe des classes (`NumberColumn`, `TextColumn`…) à passer via le paramètre `column_config` de `st.dataframe()` ou `st.data_editor()` pour configurer l'affichage de chaque colonne (libellé, format, largeur…).

## Créer des graphiques avec Streamlit

Streamlit offre plusieurs options pour créer des visualisations de données attrayantes et interactives dans tes applications web. Voici les étapes générales pour créer un graphique avec Streamlit :

1. Importer les bibliothèques nécessaires
2. Préparer tes données
3. Créer la figure du graphique
4. Afficher le graphique avec Streamlit

### Afficher un graphique avec Matplotlib

```python
import streamlit as st
import matplotlib.pyplot as plt

# Données d'exemple
x = [1, 2, 3, 4, 5]
y = [3, 5, 7, 2, 1]

# Création de la figure du graphique
fig, ax = plt.subplots()
ax.plot(x, y)
ax.set_xlabel("Axe X")
ax.set_ylabel("Axe Y")
ax.set_title("Graphique linéaire")

# Affichage du graphique avec Streamlit
st.pyplot(fig)
```

Pourquoi créer la figure avec `fig, ax = plt.subplots()` puis la passer à `st.pyplot(fig)` ? Souviens-toi : à chaque interaction, Streamlit réexécute tout ton script. Si tu dessines sur la figure « courante » de Matplotlib (`plt.gcf()`), les tracés risquent de s'empiler d'une exécution à l'autre. En créant une nouvelle figure à chaque exécution, tu repars toujours d'un graphique vide.
{:.alert-info}

### Afficher un graphique avec Seaborn

Le module Seaborn, que tu connais déjà, propose de nombreux jeux de données intégrés. Ces datasets sont très pratiques pour s'entraîner à la visualisation de données. Ici, nous allons utiliser le dataset "Iris".

```python
import streamlit as st
import seaborn as sns
import matplotlib.pyplot as plt

# Charger le dataset Iris
data = sns.load_dataset('iris')

# Créer la figure, puis le barplot sur ses axes
fig, ax = plt.subplots()
sns.barplot(x='species', y='sepal_length', data=data, ax=ax)

# Afficher le graphique avec Streamlit
st.pyplot(fig)
```

### Afficher un graphique avec Plotly

```python
import streamlit as st
import seaborn as sns
import plotly.express as px

iris = sns.load_dataset("iris")
fig = px.scatter(
    iris,
    x="sepal_width",
    y="sepal_length",
    color="species",
    size="petal_length",
    hover_data=["petal_width"])

st.plotly_chart(fig)
```

### Afficher un graphique avec Streamlit

Il est également possible de créer des graphiques avec des fonctions propres à Streamlit. Les voici :

- [st.area_chart()](https://docs.streamlit.io/develop/api-reference/charts/st.area_chart) : Cette fonction permet de créer un **graphique à aires pour visualiser des données continues qui changent au fil du temps**. Elle est particulièrement utile pour représenter des tendances, des cumuls ou des distributions de données.
- [st.bar_chart()](https://docs.streamlit.io/develop/api-reference/charts/st.bar_chart) : Cette fonction permet de créer un **graphique à barres pour comparer des valeurs catégorielles ou numériques**. Elle est utile pour visualiser des distributions de données, des comparaisons entre groupes ou des progressions temporelles.
- [st.line_chart()](https://docs.streamlit.io/develop/api-reference/charts/st.line_chart) : Cette fonction permet de créer un **graphique linéaire pour visualiser des relations entre des variables continues**. Elle est utile pour montrer des tendances, des corrélations ou des progressions temporelles.
- [st.map()](https://docs.streamlit.io/develop/api-reference/charts/st.map) : Cette fonction permet de créer une **carte pour visualiser des données géographiques**. Elle est utile pour afficher la distribution de données sur une carte, les tendances régionales ou les comparaisons géographiques. Elle se base sur la latitude et la longitude : ton DataFrame doit contenir des colonnes `lat` et `lon` (ou tu indiques les noms de tes colonnes avec les paramètres `latitude=` et `longitude=`).
- [st.scatter_chart()](https://docs.streamlit.io/develop/api-reference/charts/st.scatter_chart) : Cette fonction permet de créer un **diagramme à nuages de points** pour visualiser la relation entre deux variables continues. Elle est utile pour identifier des tendances, des regroupements, des valeurs aberrantes et des corrélations.

## Challenge

Voici un exemple de résultat attendu pour cet exercice :

![](images/challenge-resultat-attendu.png)

Crée une application Streamlit dans laquelle l'utilisateur pourra sélectionner un des datasets du module [seaborn](https://github.com/mwaskom/seaborn-data) (ici "flights.csv"), une colonne X et une colonne Y, et un graphique Streamlit parmi ces 3 ci-dessous :

- scatter_chart
- bar_chart
- line_chart

Il y aura également une case à cocher qui, une fois cochée, affiche la matrice de corrélation des données numériques.

Quelques indications :

- `sns.get_dataset_names()` renvoie la liste des noms des datasets de Seaborn, et `sns.load_dataset(nom)` charge l'un d'eux dans un DataFrame. Ces deux fonctions ont besoin d'une connexion internet.
- Calcule la matrice de corrélation avec `df.corr(numeric_only=True)` : certains datasets (comme flights) contiennent des colonnes de texte, et sans ce paramètre Pandas renvoie une erreur.
- Affiche-la avec `sns.heatmap`, sur une figure créée avec `fig, ax = plt.subplots()` puis affichée avec `st.pyplot(fig)`.

### Critères de réussite

- La matrice de corrélation s'affiche ou se masque avec la case à cocher.
- Le graphique change selon les colonnes et le type choisis.

---

[Voir la solution](solution){:.alert-info}
