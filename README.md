# Bandji3D

Bandji3D est une bibliothèque 3D pour **STL / 3MF / OBJ** avec aperçu rapide, miniatures, cache automatique et détection de doublons.

## Fonctionnalités
- 📁 Gestion de dossiers (couleur par dossier)
- 🔎 Recherche + filtres : STL / 3MF / OBJ / ZIP / RAR
- 🧊 Miniatures 3MF (si présentes dans le fichier)
- 🧩 Miniatures générées STL/OBJ + cache disque
- 📦 Prévisualisation ZIP/RAR (extraction temporaire)
- 🔁 Détection de doublons + suppression guidée
- 🧩 Ouvrir dans un slicer (choix auto ou sélection d’un .exe)
- 🎥 Viewer 3D : reset caméra, auto-rotation, stats

## Cache & miniatures
Bandji3D stocke son cache dans :
`%LOCALAPPDATA%\Bandji3D\`
(dossier `mesh_cache` + `thumbs`)

## Dépendances
Python 3.x + PySide6, trimesh, pyvista, pyvistaqt, numpy…
