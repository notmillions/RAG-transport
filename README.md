# RAG design des transports · Plan global et PRD

**Vision 2026 · Projet 06 · Dossier de clôture**

**Statut : prototype RAG documenté, reproduction partielle.** Le rapport décrit quatre essais. Dans les échanges du 2 avril, on peut suivre un échec, lire une partie du corpus et retrouver une réponse corrigée. Le code original et la version complète du corpus n’ont pas été retrouvés; le prototype ne peut donc pas être relancé avec les éléments disponibles.

[Post-mortem](02-post-mortem.md) · [Journal de bord et contrôles](03-journal-de-bord.md) · [Rapport PDF](sources/ADC_Isaac_BATHILY.pdf) · [Dépôt GitHub](https://github.com/notmillions/RAG-transport)

## Problème et solution

Une question sur les quatre piliers du design peut recevoir une liste convaincante et fausse. Lors d’un essai, le chatbot a placé la sécurité et la propreté au même niveau que le confort. Dans le document étudié, ces deux notions servent à décrire le confort. Pour un étudiant qui doit justifier sa réponse, la différence est décisive.

L’idée consiste à rechercher les passages utiles avant de répondre, puis à demander au modèle de formuler une réponse, une justification et une référence. Les documents fournissent le vocabulaire du cours. Les instructions fixent le comportement attendu lorsque la preuve manque.

## Cahier des charges du prototype

**Utilisateur principal.** Un étudiant qui prépare un compte rendu et veut vérifier une réponse dans le document de spécialisation. Le sujet porte sur les compromis entre contraintes techniques, accessibilité, confort et performance du système de transport.

| Besoin | Comportement attendu | Comment décider si le résultat est utilisable |
|---|---|---|
| Retrouver une liste | Restituer les concepts de même niveau. | Les quatre piliers sont présents, sans ajout. Chaque terme a un passage justificatif. |
| Extraire une valeur | Garder le contexte, l’unité et l’approximation. | La valeur est reliée au bon indicateur et au bon cas d’étude. |
| Expliquer un mécanisme | Présenter le principe puis ses applications. | Chaque exemple est appuyé par un extrait consultable. |
| Réagir à une lacune | Signaler que les passages fournis ne permettent pas de répondre. | Aucun détail supposé ne vient compléter la réponse. |

## Architecture décrite dans le rapport

| Étape | Fonction et pièce attendue | Preuve retrouvée |
|---|---|---|
| 1. Modèle local | Qwen chargé dans LM Studio, API compatible OpenAI sur le port 1234. | Le rapport mentionne Qwen 0.8B. Un fil de démarrage cite aussi Ollama. La version finale du modèle reste à identifier. |
| 2. Corpus | Charger le Markdown et les PDF, puis découper par sections et paragraphes. | Le rapport décrit 49 fragments pour `design-transports-en-commun.md`. Une trace antérieure montre les numéros 0 à 19, avec la fin du 19 tronquée. |
| 3. Recherche | Dans `scripts/rag.py`, relever les mots de quatre caractères ou plus, classer les passages et en retenir jusqu’à quatre. | Des essais annoncent quatre passages trouvés. Le code intégral du classement manque. |
| 4. Génération | Injecter les passages et les consignes JSON dans la requête du chatbot. | Le rapport montre des extraits de code et le format attendu. Les conversations montrent plusieurs révisions. |
| 5. Interface | Le client React/Vite envoie une question à `POST /api/chat`. Le serveur Python interroge le modèle. | Le rapport reproduit le code de l’appel. L’intégration web complète reste à rejouer. |

Le corpus documentaire distingue les quatre piliers, les flux, la vitesse commerciale et des cas de transport, dont la ligne 14 et Curitiba. La recherche décrite s’appuie sur les mots du texte. Le registre ne fournit aucun résultat d’entraînement des poids du modèle.

## Décision de clôture

Clôturer le projet comme **prototype RAG documenté, reproduction partielle**. Le rapport et les traces établissent davantage qu’un simple échange avec un modèle générique. La partie qui reste vérifiable aujourd’hui est la comparaison de la réponse avec les extraits retrouvés. Le code et le corpus complets manquent, donc cette archive n’est pas une version exécutable. Une démo publique exigerait un point d’accès opérationnel au modèle. Une application distante ne peut pas appeler le serveur local du Mac à travers sa propre adresse localhost.

Le rapport PDF et les trois documents de clôture sont archivés dans ce dépôt. Le tableau d’identifiants des conversations reste dans les sources locales et n’est pas publié.

## Sprints en cas de reprise

| Sprint | Priorité | Condition de sortie |
|---|---|---|
| 1 · Retrouver la version | Récupérer le dossier `transport-rag`, le Markdown complet, les instructions JSON et le nom du modèle chargé. | Un manifeste relie une révision du code à une empreinte du corpus et à la configuration de génération. |
| 2 · Contrôler les sources | Réindexer le document, conserver les passages renvoyés et rejouer les trois questions du journal. | Pour chacune, un lecteur peut retrouver chaque fait dans les passages effectivement transmis. |
| 3 · Tester les limites | Ajouter les cas de refus, des paraphrases et des questions contenant plusieurs faits. | Comparer les erreurs avec et sans recherche, à modèle identique. |
| 4 · Rejouer l’interface | Contrôler le trajet navigateur → serveur → modèle et le retour des références. | Un tiers peut lancer la démo, inspecter un passage et reconnaître une indisponibilité du serveur. |

Ces sprints sont des propositions. Le critère de sortie de l’archive technique est une démonstration reproductible des sources et des limites, conformément à la ligne 06.
