# Contexte
Ce projet Java/Spark génère plusieurs rapports quotidiens : lecture de fichiers Avro sur Azure, transformations, écriture du résultat. Il sera orchestré par Airflow.
Je veux une base de tests commune à tous les rapports, avec peu de tests mais utiles. Premier rapport à couvrir : [NOM_DU_RAPPORT].

# Étape 1 : état des lieux (ne modifie aucun fichier)
1. Lis le pom.xml, les tests existants et le code de [NOM_DU_RAPPORT], ainsi qu'un autre rapport pour comparer.
2. Dis-moi ce qui existe déjà : framework de test, classes de base, jeux de données, contrôles de données.
3. Pour chaque élément ci-dessous, indique : à réutiliser, à adapter ou à créer.
4. Propose la liste des fichiers à créer ou modifier, et signale tout refactoring nécessaire pour lancer le pipeline sans Azure.
Puis ARRÊTE-TOI et attends ma validation.

# Étape 2 : tests exécutés au build

## A. Classe de test commune
Mets en place, ou adapte si elle existe, une classe abstraite (ex. AbstractReportTest) qui gère :
- une SparkSession locale partagée, avec un fuseau horaire fixe
- la lecture des entrées de test et l'exécution du vrai code du rapport
- la comparaison avec le résultat attendu
Chaque rapport fournit seulement : ses entrées, sa sortie attendue, son schéma, ses clés, ses champs obligatoires et sa date de traitement.
Ajouter un rapport ne doit pas demander de recopier cette logique.

## B. Test de bout en bout (un par rapport)
- Entrées : 20 à 50 lignes fictives, dans un format texte lisible, converties avec le même schéma que les Avro réels. Couvre les cas nominaux, les nulls, les jointures sans correspondance et les principales branches métier.
- Sortie attendue : CSV ou JSON versionné dans Git, trié par clé, avec un ordre de colonnes stable. Distingue null et chaîne vide.
- La comparaison ne dépend pas de l'ordre des lignes et détecte les doublons. Compare les montants en BigDecimal, sans arrondi caché.
- Neutralise les valeurs variables (date du jour, UUID) en les injectant, pas en ignorant les colonnes.
- Message d'erreur clair : clé, colonne, valeur attendue, valeur reçue, commande de régénération.
- Régénération uniquement avec -DupdateGolden=true. Elle doit être refusée en CI.

## C. Test du schéma de sortie
Vérifie les noms, types et ordre des colonnes par rapport à un schéma attendu, déclaré explicitement et non déduit du code testé.

## D. Tests unitaires des règles métier complexes
Teste uniquement ces champs, selon la logique actuellement implémentée :
- [CHAMP_1]
- [CHAMP_2]
- [CHAMP_3]
Pour chaque champ :
- résume d'abord en une phrase la règle trouvée dans le code
- écris 2 à 4 cas, dont le null et le cas par défaut
- si la logique semble incorrecte ou ambiguë, signale-le-moi, ne la corrige pas
Si un placeholder [CHAMP_X] n'est pas remplacé, n'invente pas : propose-moi les champs à la logique la plus complexe et attends mon choix.

# Étape 3 : contrôles exécutés à chaque run
À faire seulement après ma validation de l'étape 2. Crée ou adapte un composant commun, configurable par rapport.
- Avant traitement, BLOQUANT : données du jour présentes et non vides, colonnes attendues présentes et du bon type. Exemple : « colonne X : attendu decimal, reçu string ».
- Après traitement et avant écriture finale, BLOQUANT : clé unique, champs obligatoires non nuls.
- ALERTE seulement : écart de volume ou de totaux par rapport au run précédent, avec un seuil configurable. Si l'historique n'est pas disponible, propose une solution sans l'implémenter.
- Logge le nombre de lignes aux étapes clés, en limitant les actions Spark coûteuses.
- Une erreur bloquante doit terminer le job avec un code de sortie non nul, pour qu'Airflow le voie en échec.
Ajoute un test pour chaque type de contrôle, pas pour chaque colonne.

# Règles
- Ne change pas la logique métier. Si un refactoring est nécessaire, garde-le minimal et explique-le.
- Aucune donnée réelle de production, aucun secret, aucun accès à Azure dans les tests.
- Ne teste ni les champs copiés 1 pour 1, ni Spark lui-même.
- Réutilise les dépendances et conventions du projet. Demande-moi avant d'ajouter une dépendance.
- Ne désactive et n'affaiblis jamais un test pour le faire passer.

# À la fin de chaque étape
Lance les tests et donne-moi le résultat réel, les fichiers modifiés, les points douteux, et la marche à suivre pour ajouter un nouveau rapport.
