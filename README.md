# TP 7. Fine-tuning multimodal de Qwen pour les factures

Le notebook compare Qwen2.5-VL-3B-Instruct avant et après un entraînement supervisé avec LoRA. À partir d'une image de facture, le modèle extrait les coordonnées, les dates, les lignes d'articles et les montants dans un objet JSON.

## Lancer le notebook

Placer le fichier `factures.zip` fourni avec le TP à côté du notebook. Le code le décompresse au premier lancement. Pour Windows et un GPU Intel compatible, les commandes ci-dessous installent les dépendances dans un environnement Python 3.12.

```powershell
uv venv --python 3.12
uv pip install --index-url https://download.pytorch.org/whl/xpu torch==2.9.1 torchvision==0.24.1
uv pip install -r requirements.txt
.\.venv\Scripts\jupyter-lab.exe
```

Sur un autre matériel, installer la version de [PyTorch adaptée au périphérique](https://pytorch.org/get-started/locally/), puis les dépendances de `requirements.txt`. Ouvrir `tp7_factures.ipynb`, sélectionner le noyau de cet environnement et exécuter les cellules dans l'ordre. Le premier lancement télécharge le [modèle Qwen](https://huggingface.co/Qwen/Qwen2.5-VL-3B-Instruct).

Pour vérifier le parcours sur un petit échantillon, définir `$env:TP7_RAPIDE = "1"` avant de démarrer Jupyter. Le notebook écrit alors dans `resultats_essai/`. Le mode complet utilise 240 factures d'entraînement, 30 de validation et 30 de test après déduplication.

## Fichiers du TP

- [Notebook](tp7_factures.ipynb)
- [Compte rendu](compte_rendu.md)
- [Nouvelles factures fictives et leurs annotations](exemples/)
- [Courbes et tableau de référence de l'enseignant](reference_enseignant/)

Le notebook enregistre les courbes, le tableau comparatif et les prédictions dans le dossier des résultats. Les notebooks de départ et le jeu de données ont été fournis par le Pr. Mohamed Youssfi (ENSET Mohammedia).
