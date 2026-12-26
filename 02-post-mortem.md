# RAG design des transports · Retour d’expérience

**Constat central.** Retrouver le bon chapitre et citer un numéro de fragment peuvent encore conduire à une réponse inexacte. La vérification utile consiste à relier chaque affirmation au passage qui la justifie.

## Le cas des quatre piliers

Le 2 avril, le terminal signale quatre fragments pertinents. Une réponse propose accessibilité, confort, sécurité et propreté. La transcription du document montre que la sécurité et la propreté appartiennent à la description du confort. En relisant la section 2.2, on retrouve la structure suivante :

| Fragment de la trace intermédiaire | Notion introduite |
|---|---|
| 12 | Accessibilité |
| 13 | Lisibilité |
| 14 | Confort |
| 15 | Efficacité opérationnelle |

Une réponse ultérieure restitue la bonne liste. Le champ « Source » de la transcription fournie est vide. Le rapport final cite le fragment 12. Le découpage ayant changé entre les essais, ce numéro peut désigner un passage différent dans la version finale. Il faut retrouver la version exacte avant de certifier la citation.

## Les cinq pourquoi

1. **Pourquoi la liste était-elle fausse ?** Le modèle a traité des exemples comme des catégories.
2. **Pourquoi pouvait-il les confondre ?** Les exemples apparaissaient près des définitions et certains extraits commençaient au milieu d’une phrase.
3. **Pourquoi la hiérarchie était-elle difficile à lire ?** Les premières coupures séparaient le titre, les définitions et les éléments secondaires.
4. **Pourquoi quatre résultats ne suffisent-ils pas ?** Le classement lexical peut fournir quatre passages proches qui omettent une partie de la liste.
5. **Pourquoi le contrôle reste-t-il incomplet ?** La trace disponible ne relie pas chaque réponse à la version du corpus, aux extraits effectivement injectés et à la configuration du modèle.

Le rapport décrit deux corrections pertinentes : découper selon les titres Markdown et demander au modèle de distinguer les concepts de leurs composants. Les deux changements ont été discutés au cours de la même période. On ne peut pas attribuer à l’un seul le progrès constaté.

## Analyse des défaillances (AMDEC)

| Défaillance | Conséquence | Contrôle proposé |
|---|---|---|
| Une liste est coupée au milieu | Deux piliers disparaissent de la réponse. | Conserver le titre de section et relire les paragraphes adjacents quand une énumération est détectée. |
| Une question emploie un synonyme | Une recherche exacte peut ignorer le passage utile. | Reposer la question avec « repérage » à la place de « lisibilité » et comparer les passages. |
| Une valeur plausible apparaît sans preuve | Le lecteur confond une donnée du corpus avec une donnée actuelle. | Conserver l’unité et la phrase d’origine. Refuser une précision supérieure à celle du document. |
| Le modèle remplit la rubrique Source sans justification | Un numéro donne une impression de fiabilité. | Vérifier que le numéro fait partie des résultats transmis et que le passage soutient réellement la réponse. |
| La page web se charge alors que le modèle est indisponible | L’utilisateur peut prendre une panne pour un manque de données. | Distinguer une erreur réseau, un moteur sans résultat et un refus documentaire. |

## Ce qu’on peut réutiliser

Pour déterminer si la recherche améliore les réponses, garder fixes la version du modèle et les paramètres de génération. Pour chaque question, comparer le modèle seul, le modèle avec les seules consignes, puis le modèle avec consignes et extraits. Compter séparément la présence de la preuve dans les quatre premiers extraits, l’exactitude de la réponse et la validité de la citation.

**Décision à retenir.** Avant d’ajouter une recherche vectorielle, tester si le passage nécessaire est déjà dans le contexte. Si le texte est présent mais mal exploité, travailler la hiérarchie du contenu et la règle de réponse. Si le passage manque, comparer les stratégies de recherche.

[Plan global](README.md) · [Journal et questions de contrôle](03-journal-de-bord.md)
