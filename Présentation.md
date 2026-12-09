---
marp: true
theme: gaia
_class: lead
paginate: true
backgroundColor: #fff
backgroundImage: url('https://marp.app/assets/hero-background.svg')
footer: "UE4 — Travail collaboratif Git — CFPT — 09.12.2026"
---

<!-- _class: lead -->

# Travail collaboratif Git en binôme

## Projet : Découverte de l'Albanie

Kerian (propriétaire) · Josué Voeffray (contributeur)

09.12.2026

---

## Plan

1. Introduction
2. Démonstration du site
3. Vue GitHub
4. Processus Git
5. Difficultés et solutions
6. Conclusion

---

## 1. Introduction — le binôme

| Membre | GitHub | Rôle sur ce projet |
|---|---|---|
| Kerian | `kerianAvanchet` | **Propriétaire** du dépôt |
| Josué Voeffray | `7jok` | **Contributeur** |

- Lieu touristique : **l'Albanie** (capitale : Tirana)
- Choix de Kerian : il y passe ses vacances chaque été

<!-- Dire : "Kerian a créé le site seul, puis Josué a été invité comme collaborateur pour ajouter 2 pages." -->

---

## 2. Démonstration — le site en ligne

**https://kerianavanchet.github.io/Pr-sentation-Albanie-AOUT/**

Pages créées par le propriétaire (Kerian) :

- Accueil (`index.html`)
- Nourriture albanaise (`nourriture.html`)
- Habitants (`habitant.html`)
- Villes (`Ville.html`)

<!-- Ouvrir le site, cliquer sur chaque lien du menu. -->

---

![bg right:40%](image/Aeroport-Tirana.jpg)

## Nouvelle page 1 : Comment venir

`Html/comment-venir.html` — par Josué

- **Avion** : easyJet Genève - Tirana, 2 h
- **Train + ferry** : Genève - Bari, puis ferry - Durrës, 24 h
- **Voiture** : 1 900 km, 21 h 30
- **Bus** : FlixBus, 30 à 32 h

---

![bg right:40%](image/hotel-1.jpg)

## Nouvelle page 2 : Hébergements

`Html/hebergements.html` — par Josué

1. Maritim Hotel Plaza — 5 étoiles, dès 136 €
2. Tirana International — 4 étoiles, 80 à 120 €
3. Trip'n'Hostel — auberge, dès 10 €
4. Camping Tirana — 15 à 25 €

---

## 3. Vue GitHub — les auteurs

Onglet **Commits** du dépôt `Pr-sentation-Albanie-AOUT`

| Auteur | Commits | Travail |
|---|---|---|
| `kerian` (propriétaire) | 35 | Création du site + validations |
| `7jok` (contributeur) | 18 | Pages *comment venir* et *hébergements* |

<!-- Montrer en direct : github.com/kerianAvanchet/Pr-sentation-Albanie-AOUT/commits -->

---

## 3. Vue GitHub — 3 commits significatifs

1. `03ddd70` — **7jok** : *ajout page comment-venir.html et hebergements.html*
2. `a25ff30` — **7jok** : *ajout de tout les comment venir*
3. `8e0c97a` — **kerian** : *Approuve ajout page comment-venir.html et hebergements.html*

→ Chaque ajout du contributeur est suivi d'un commit « Approuve » du propriétaire.

---

## 4. Processus Git — cloner

1. Kerian invite Josué : **Settings - Collaborators - Add people**
2. Josué accepte l'invitation (e-mail GitHub)
3. Josué récupère le projet :

```bash
git clone https://github.com/kerianAvanchet/Pr-sentation-Albanie-AOUT.git
```

---

## 4. Processus Git — synchroniser et valider

**Contributeur (Josué)**

```bash
git pull                     # récupérer la dernière version
git add .
git commit -m "ajout page comment-venir.html et hebergements.html"
git push
```

**Propriétaire (Kerian)**
- `git pull` → vérifie les pages dans le navigateur
- commit « Approuve … » - `git push`

---

## 5. Difficulté 1 : `git pull` refusé

![w:900](image/Présentation/probleme-git-pull.png)

- **Cause** : un fichier `PROGRESSION.md` local, non suivi par Git, portait le même nom qu'un fichier du dépôt
- **Solution** : renommer le fichier local, puis relancer `git pull`

---

## 5. Difficulté 2 : respecter le CSS existant

- **Problème** : les nouvelles listes (`<ul>`) affichaient des puces, alors que le reste du site n'en a pas
- **Solution** : ajout d'une règle dans `Css/style.css` (commit `8048f8d`)

```css
ul {
    list-style-type: none;
}
```

---

## 6. Conclusion

**Ce que nous avons appris**
- Inviter un collaborateur, cloner, `pull`, `commit`, `push`
- Toujours faire `git pull` avant de commencer

**Avantages du travail collaboratif avec Git**
- Chacun travaille sur le même projet sans s'envoyer de fichiers
- L'historique montre qui a fait quoi, et quand
- On peut revenir à une version précédente en cas d'erreur

---

<!-- _class: lead -->

https://github.com/kerianAvanchet/Pr-sentation-Albanie-AOUT