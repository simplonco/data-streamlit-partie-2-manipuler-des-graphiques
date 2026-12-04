---
title: "Streamlit partie 2 - Manipuler des graphiques - Solution"
description: "Solution du challenge : un dashboard Streamlit qui affiche un dataset Seaborn, un graphique au choix et sa matrice de corrélation."
show_toc: true
parent: "Streamlit partie 2 - Manipuler des graphiques"
---

Voici une solution possible du challenge. Ce n'est pas la seule : si ton application se comporte comme dans l'exemple, ton code est tout aussi valable !

## Le code de l'application

Dans le dossier de ton projet, avec ton environnement virtuel activé et Matplotlib, Seaborn et Plotly installés, crée un fichier `app.py` :

```python
import streamlit as st
import seaborn as sns
import matplotlib.pyplot as plt

st.title("Manipulation de données et création de graphiques")

# 1. Choix du dataset parmi ceux de Seaborn
datasets = sns.get_dataset_names()
nom_dataset = st.selectbox("Quel dataset veux-tu utiliser ?", datasets)

df = sns.load_dataset(nom_dataset)
st.dataframe(df)

# 2. Choix des colonnes X et Y
colonne_x = st.selectbox("Choisis la colonne X", df.columns)
colonne_y = st.selectbox("Choisis la colonne Y", df.columns)

# 3. Choix du type de graphique
type_graphique = st.selectbox(
    "Quel graphique veux-tu utiliser ?",
    ["scatter_chart", "bar_chart", "line_chart"],
)

if type_graphique == "scatter_chart":
    st.scatter_chart(df, x=colonne_x, y=colonne_y)
elif type_graphique == "bar_chart":
    st.bar_chart(df, x=colonne_x, y=colonne_y)
else:
    st.line_chart(df, x=colonne_x, y=colonne_y)

# 4. Matrice de corrélation affichée seulement si la case est cochée
if st.checkbox("Afficher la matrice de corrélation"):
    st.subheader("Ma matrice de corrélation")
    correlation = df.corr(numeric_only=True)

    fig, ax = plt.subplots()
    sns.heatmap(correlation, annot=True, cmap="coolwarm", ax=ax)
    st.pyplot(fig)
```

Lance l'application depuis le dossier du projet :

```bash
streamlit run app.py
```

`sns.get_dataset_names()` et `sns.load_dataset()` téléchargent les données depuis internet : ton ordinateur doit être connecté.
{:.alert-warning}

## Explications

- **Le choix du dataset** : `sns.get_dataset_names()` renvoie la liste des noms des datasets de Seaborn. On la passe à `st.selectbox`, puis on charge le dataset choisi avec `sns.load_dataset()` et on l'affiche avec `st.dataframe()`. Pour retrouver l'exemple du challenge, choisis `flights` dans le menu.
- **Le choix des colonnes** : `df.columns` contient les noms des colonnes du dataset choisi. Comme Streamlit réexécute tout le script à chaque interaction, ces deux menus se mettent à jour automatiquement quand tu changes de dataset.
- **Le choix du graphique** : un `if` / `elif` / `else` appelle la bonne fonction Streamlit. Les trois fonctions s'utilisent de la même manière : le DataFrame, puis les noms des colonnes à mettre en X (`x=`) et en Y (`y=`).
- **La matrice de corrélation** : `st.checkbox()` renvoie `True` quand la case est cochée. Tout ce qui est dans le `if` ne s'affiche donc que dans ce cas. `df.corr(numeric_only=True)` ne garde que les colonnes numériques (sinon Pandas renvoie une erreur sur les colonnes de texte, comme `month` dans flights). La heatmap est dessinée sur une nouvelle figure (`fig, ax = plt.subplots()`) affichée avec `st.pyplot(fig)`.

Certaines combinaisons de colonnes donnent des graphiques peu lisibles (par exemple une colonne de texte en Y) : c'est normal, c'est à l'utilisateur de choisir des colonnes qui ont du sens ensemble.
{:.alert-info}
