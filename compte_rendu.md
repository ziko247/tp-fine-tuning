# Compte rendu du TP 7

## Préparation des données

Le but du TP est de transformer une image de facture en JSON avec Qwen2.5-VL-3B-Instruct. Le JSON contient le numéro de facture, les dates, les coordonnées, les articles et les montants. Une fois les deux lignes dupliquées retirées du fichier d'entraînement, le jeu fourni contient 240 factures pour apprendre, 30 pour la validation et 30 pour le test. Le notebook a vérifié que chaque fichier image existe et qu'aucune image n'apparaît dans deux jeux.

L'entraînement prévu dure deux époques. Chaque lot contient une image et les gradients de quatre lots sont cumulés avant la mise à jour des poids. Le taux d'apprentissage monte d'abord jusqu'à `0,0001`, puis diminue. Les adaptateurs LoRA de rang 8 visent les projections `q_proj` et `v_proj`. Avec `alpha=16`, leur correction est multipliée par 2. Le checkpoint est choisi selon la perte de validation.

## Résultats de référence de l'enseignant

Ces mesures proviennent des sorties enregistrées dans le notebook du Pr. Mohamed Youssfi sur 30 factures de test. La préparation des données et les contrôles du score ont été exécutés sur ce PC. Le téléchargement du modèle a été interrompu plusieurs fois et le fine-tuning local reste à valider.

| Métrique | Avant | Après | Gain en points |
| --- | ---: | ---: | ---: |
| JSON strict | 100,00 % | 100,00 % | 0,00 |
| Champs exacts | 98,47 % | 99,75 % | 1,29 |
| Factures exactes | 63,33 % | 93,33 % | 30,00 |
| Numéros exacts | 100,00 % | 100,00 % | 0,00 |
| Totaux TTC exacts | 100,00 % | 100,00 % | 0,00 |
| Lignes d'articles exactes | 73,33 % | 93,33 % | 20,00 |

Dans cet essai, 19 factures sur 30 sont entièrement correctes avant l'entraînement, puis 28 sur 30 après. La hausse de 20 points sur les lignes indique que les articles profitent aussi de l'entraînement. Le numéro et le total TTC étaient déjà au maximum sur ce jeu.

Le code de référence cherchait un objet JSON dans la réponse. Il pouvait donc ignorer une réponse sans objet ou accepter un objet entouré de texte. Le notebook de ce dépôt vérifie la réponse entière et compte un zéro pour chaque réponse invalide. Cette différence peut modifier les scores.

[Historique de référence](reference_enseignant/historique.png) · [Graphique comparatif](reference_enseignant/comparaison.png) · [Tableau CSV](reference_enseignant/comparaison.csv)

## Lecture des courbes de référence

La perte d'entraînement passe de 0,0579 à environ 0,0016 entre les premières et les dernières mesures. La perte de validation baisse de 0,004124 à 0,002431. Le meilleur checkpoint est celui de la deuxième époque, à l'étape 120. Sur les deux époques observées, les deux pertes baissent. Quelques mesures de validation supplémentaires seraient utiles pour juger ce qui se passe au-delà.

Le taux d'apprentissage augmente au démarrage, puis décroît jusqu'à la fin. La norme du gradient baisse dans l'ensemble, avec quelques remontées. Le graphique permet de repérer ces variations à côté de la perte et du taux d'apprentissage.

## Factures supplémentaires et améliorations

Trois factures fictives ont été créées avec une mise en page distincte et des valeurs vérifiées. Leurs annotations se trouvent dans [`exemples/references.json`](exemples/references.json). Les prédictions sur ces trois images restent à produire avec le modèle rechargé.

Pour améliorer l'extraction, on peut ajouter des modèles de facture variés, des photos inclinées et des montants avec différents séparateurs. Un contrôle de schéma JSON permettrait de repérer les champs manquants. Pour les montants, on peut aussi vérifier que la somme des lignes correspond au total HT et que le total HT ajouté à la TVA donne le TTC.

## Techniques vues dans le TP

Le SFT entraîne le modèle avec l'image, le prompt et le JSON attendu. Un fine-tuning complet met à jour ses poids. LoRA entraîne des adaptateurs et gèle les poids de base. QLoRA ajoute une quantification 4 bits des poids gelés pour économiser de la mémoire pendant l'entraînement. La quantification seule réduit la précision des poids. La distillation utilise les réponses, les probabilités ou les représentations d'un grand modèle pour entraîner un élève plus petit.
