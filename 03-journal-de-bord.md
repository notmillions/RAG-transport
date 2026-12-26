# RAG design des transports · Journal de bord

**Décision de clôture · 26 décembre 2026.** Le registre demandait de retrouver le corpus et de contrôler trois questions avec leurs sources. Ce journal distingue les résultats consignés dans le rapport, les sorties fournies au fil des échanges et les contrôles réalisés lors du bilan. Le projet est clos comme prototype RAG documenté, reproduction partielle.

[Plan global](README.md) · [Post-mortem](02-post-mortem.md)

## Chronologie

| Date | Décision ou essai | Trace |
|---|---|---|
| 23 mars | Examiner comment faire répondre un petit modèle sur l’ordinateur. | Une sortie d’Ollama mentionne Qwen 3.5 0.8B. Le porteur demande ensuite comment utiliser LM Studio. Ne pas confondre la liste des modèles d’Ollama avec la configuration du serveur final. |
| 30 mars | Choisir le design des transports en commun et structurer le contenu du cours. | Début du fil principal et cadrage d’un rapport sur la manière de concilier contraintes techniques et expérience des usagers. |
| 2 avril · démarrage | Tester la compréhension du modèle et la spécialisation par instructions avant de charger le corpus. | La branche de travail précise que les documents ne sont pas encore déposés. Un refus à cette étape ne valide pas la recherche documentaire. |
| 2 avril · recherche | Examiner la sortie du découpage de la section 2.2 et les classements par mots-clés. | Une réponse confond les exemples du confort et les catégories principales. Les échanges conduisent à retravailler le découpage et les instructions de précision. |
| 2 avril · interface | Relier la maquette réalisée avec Stitch au chatbot. | Le porteur demande la connexion du frontend. Le rapport reproduit un appel React vers l’API Python. |
| 5 avril | Préparer le compte rendu avec les extraits de code, les essais du petit modèle et les limites. | Le rapport joint porte la mention avril 2026. Il récapitule quatre cas de test. |
| Revue Vision | Le porteur désigne RAG-transport comme destination. | Le dépôt est vide au contrôle. L’ancien lien GitHub proposé par le registre ne permet pas de confirmer une version. |
| 26 décembre · clôture | Archiver le rapport et les trois documents de synthèse dans le dépôt désigné. | Publication vérifiée dans RAG-transport. Le tableau des identifiants de conversation reste local. |

## Trois questions demandées au registre

### 1 · Quels sont les quatre piliers du design des transports en commun ?

**Réponse attendue.** Accessibilité, lisibilité, confort, efficacité opérationnelle.

**Contrôle effectué.** Relecture des fragments collés dans le fil principal, dans le message qui commence par « Tous les chunks ». Chaque extrait ci-dessous vient de la section 2.2 de `design-transports-en-commun.md`.

| Fragment | Extrait de la version intermédiaire |
|---|---|
| 12 | « premier pilier est l'accessibilité » |
| 13 | « deuxième pilier est la lisibilité » |
| 14 | « troisième pilier est le confort » |
| 15 | « quatrième pilier est l'efficacité opérationnelle » |

**Verdict.** Contenu vérifié sur quatre extraits. Dans le fil, la dernière réponse correcte visible finit par un champ de source vide. Le rapport (p. 13) indique le fragment 12. La correspondance avec le découpage final reste à confirmer.

### 2 · Quelle est la vitesse commerciale de la ligne 14 du métro de Paris ?

**Résultat du rapport, p. 13.** Environ 40 km/h, fragment 33. Cette valeur est la réponse rapportée pour l’exercice. La transcription retrouvée s’interrompt avant le fragment 33. La valeur n’a donc pas été validée à partir du texte source.

**À rejouer.** Afficher le passage, contrôler la mention de la ligne 14, la vitesse commerciale et l’unité. Distinguer vitesse commerciale et vitesse maximale.

### 3 · Qu’est-ce que le RAG appliqué aux transports ?

**Résultat du rapport, p. 13.** Le modèle associe recherche documentaire et génération pour aider à la maintenance, à la planification et à l’information des voyageurs. La référence annoncée est le fragment 38. Ce fragment manque dans les extraits retrouvés.

**À rejouer.** Repérer la définition et vérifier chaque exemple dans les passages transmis. Si une application est ajoutée par le modèle, la distinguer d’un exemple explicitement fourni.

### Contrôle complémentaire · Information absente

La page 14 indique un refus à propos de la couleur exacte des sièges de la ligne 14. Pour valider ce résultat, vérifier d’abord que le corpus entier ne contient pas la réponse, puis répéter la question et une paraphrase. Un résultat de recherche vide sur une seule formulation ne suffit pas pour conclure à l’absence du fait.

**Résultat du bilan :** une réponse recoupée sur trois, deux références uniquement attestées par le rapport et aucun nouvel appel au modèle. Ce bilan porte sur les preuves accessibles aujourd’hui, pas sur le taux de réussite du prototype d’avril.

## Pièces et état de conservation

- Rapport joint de 16 pages : copie locale vérifiée, pages 4–6 pour le modèle, 7–12 pour l’architecture et 13–16 pour les tests, les corrections et les limites. Le PDF décrit le projet. Le Markdown de spécialisation constitue une pièce distincte. Le [rapport PDF](sources/ADC_Isaac_BATHILY.pdf) est archivé dans le dépôt.
- Dossier de travail attendu : `transport-rag/` avec `scripts/rag.py`, `scripts/chatbot.py`, `scripts/api.py`, `prompts/specialization_prompt.json`, `data/raw/design-transports-en-commun.md` et le client web. Des extraits sont visibles dans le rapport. L’arborescence originale n’a pas été retrouvée.
- Recherche effectuée dans Documents, Téléchargements, Bureau et Workspaces, y compris les index ZIP accessibles. Recherche par noms de fichiers et recherche textuelle dans les scripts et documents. Le serveur local au port 1234 ne répondait pas lors du contrôle.
- Destination [RAG-transport](https://github.com/notmillions/RAG-transport), publique et accessible en écriture. Elle était vide lors du premier contrôle; le rapport et les trois documents sont maintenant publiés. Les identifiants de conversation restent dans `Sources locales/Conversations.tsv` sur le Mac.
- Le rapport présente Vercel et Railway et utilise une adresse d’exemple. Une URL de démonstration vérifiée et la version du modèle distant restent à trouver.

## Application des modules cognitifs Vision

| Document | Modules et résultat |
|---|---|
| Plan global | M01 et M04 déterminent qui doit pouvoir vérifier une réponse. M03 et M08 retracent la chaîne documentaire. M05 et M14 placent la récupération des fichiers avant une reprise de l’interface. |
| Post-mortem | M02 critique la référence unique. M06 et M07 tirent une leçon des réponses contradictoires. M13 propose une comparaison à paramètres constants. M16 suit les conséquences d’un changement de découpage sur les citations. |
| Journal de bord | M09 recoupe le PDF et les fils. M10 et M12 contrôlent les trois questions. M11 conserve les preuves et identifiants en local. M15 formule le statut et les conditions de clôture. |
