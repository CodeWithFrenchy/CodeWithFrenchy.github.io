---
title: "Développeur à l'ère de l'IA : un métier en pleine transformation"
date: 2026-11-30 19:00:00 -0500
categories: [intelligence-artificielle, developpement]
tags: [intelligence-artificielle, github-copilot, claude-code, agents-ia, architecture-logicielle, devex, releve, bonnes-pratiques]
---

Si l'intelligence artificielle est capable d'écrire du code à notre place, pourquoi devrions-nous encore apprendre à programmer?

Cette question est particulièrement pertinente pour les étudiants qui commencent aujourd'hui une formation en informatique. En préparant une présentation destinée à des étudiants de première année au collégial, j'ai pris le temps de réfléchir à l'évolution de notre métier, aux attentes des employeurs et à la manière dont nous devrions préparer la relève.

Depuis que j'ai commencé à programmer en 2008, j'ai connu plusieurs transformations technologiques. Celle que nous vivons actuellement avec l'intelligence artificielle générative me semble toutefois différente, puisqu'elle touche directement la manière dont nous réalisons notre travail.

## L'informatique n'en est pas à sa première transformation

Lorsque j'ai commencé à programmer, les applications de bureau sous Windows occupaient encore une place importante dans mon environnement. La popularisation du Web, des appareils mobiles et du développement multiplateforme a progressivement modifié nos façons de concevoir les applications.

L'infonuagique a ensuite changé notre rapport à l'infrastructure. Les conteneurs ont facilité la portabilité des applications, tandis que les pratiques DevOps ont contribué à industrialiser la compilation, les essais et les déploiements.

Ces transformations se sont chevauchées. Elles n'ont pas toutes eu la même portée, mais chacune a demandé aux professionnels de revoir certaines de leurs habitudes et d'acquérir de nouvelles compétences.

L'intelligence artificielle s'inscrit dans cette continuité. Ce qui la distingue, à mon avis, est sa capacité à intervenir dans le travail intellectuel du développeur, ainsi que la rapidité avec laquelle ses capacités évoluent.

Les technologies que j'utilisais au début de ma carrière ne sont plus nécessairement celles que j'utilise aujourd'hui. Les connaissances acquises au fil des années me permettent néanmoins de comprendre et d'adopter les suivantes. C'est aussi ce que devrait permettre une formation en informatique.

## Du développeur à l'orchestrateur

Dans mon utilisation quotidienne des assistants de programmation, autour de 2024, certaines tâches relativement simples nécessitaient encore de nombreuses interventions. Deux ans plus tard, je peux confier à un agent des modifications qui touchent plusieurs fichiers d'un projet, lui demander d'exécuter les essais et de corriger certaines erreurs rencontrées en cours de réalisation.

Des outils comme [GitHub Copilot](https://docs.github.com/fr/copilot) et [Claude Code](https://code.claude.com/docs/en/overview) permettent de déléguer une partie croissante du processus de développement. Certaines tâches simples ou intermédiaires peuvent être exécutées de manière autonome lorsque le contexte et les exigences sont suffisamment bien définis.

Dans ce type de processus, le développeur doit notamment :

- Comprendre le besoin et déterminer les contraintes de la solution.
- Décomposer le travail et fournir le contexte nécessaire à l'agent.
- Réviser les modifications et vérifier leur intégration dans le système existant.
- S'assurer que les essais couvrent les comportements attendus.
- Prendre les décisions techniques et assumer la qualité du livrable.

Cette évolution me rappelle celle des analystes d'essais avec l'automatisation des tests. Leur travail n'a pas disparu, mais une partie de son exécution a été déléguée à des outils. La conception des scénarios et la compréhension des règles métier sont demeurées essentielles.

Le développement logiciel connaît maintenant une transformation comparable. Dans certains contextes, nous écrivons moins de code et consacrons davantage de temps à orienter, superviser et valider sa production. L'écriture de code demeure une compétence nécessaire, même lorsqu'elle représente une part moins importante de notre quotidien.

## Le paradoxe des développeurs juniors

Le marché du travail en informatique au Québec a changé au cours des dernières années. Les perspectives d'emploi des développeurs et programmeurs de logiciels sont qualifiées de modérées pour la période 2025-2027 par le [Guichet-Emplois du gouvernement du Canada](https://qc.jobbank.gc.ca/marketreport/outlook-occupation/22531/QC).

Il serait toutefois réducteur d'attribuer l'ensemble des difficultés actuelles à l'intelligence artificielle. Les ajustements d'effectifs après la pandémie, l'incertitude économique, les arbitrages budgétaires et les reports de projets, notamment dans le secteur public, font également partie du contexte. Il est difficile d'isoler la contribution respective de ces facteurs.

L'intelligence artificielle soulève néanmoins un enjeu particulier pour la relève. Plusieurs tâches qui étaient traditionnellement confiées à des développeurs juniors peuvent maintenant être réalisées, au moins en partie, par des agents.

Du point de vue économique, un agent peut travailler en continu et exécuter certaines tâches à un coût marginal relativement faible. Il faut cependant considérer les coûts de licence, de consommation, d'infrastructure, de supervision et de correction. La comparaison avec un employé ne peut donc pas se limiter au prix d'un abonnement.

Le problème est que pour bien orienter ces agents, il faut déjà comprendre le développement logiciel. Or, une partie de cette compréhension s'acquiert précisément en réalisant les tâches que nous cherchons maintenant à automatiser.

Dans le cadre d'une réflexion à laquelle je participe sur la refonte d'un examen d'embauche, les notions d'architecture et de conception logicielle prennent davantage de place. Il devient important de savoir expliquer ses choix, comprendre comment une fonctionnalité s'intègre dans un système et reconnaître les limites d'une solution proposée.

Les entreprises devront trouver un équilibre entre les gains de productivité à court terme et le développement de leur relève. Le mentorat, les revues de code et la progression des responsabilités demeurent des investissements nécessaires.

Si nous réduisons trop les occasions d'apprentissage offertes aux juniors aujourd'hui, où trouverons-nous nos développeurs seniors dans dix ans?

## Les fondamentaux deviennent encore plus importants

Le risque pour une personne qui commence à apprendre la programmation est de vouloir maîtriser l'intelligence artificielle avant d'avoir développé sa propre méthodologie de résolution de problèmes.

Comprendre les algorithmes, les structures de données, les bases de données, les tests automatisés et le débogage demeure essentiel. Il faut aussi apprendre à lire du code, à formuler des hypothèses et à vérifier le comportement d'une application.

Prenons une règle simple : un étudiant réussit un examen s'il obtient une note de 60 % ou plus. Une implémentation pourrait ressembler à ceci :

```csharp
public static bool AReussi(int note) => note > 60;
```

Le code compile et produit le résultat attendu pour plusieurs valeurs. Il comporte pourtant une erreur pour une note de 60 %. L'opérateur devrait être `>=` plutôt que `>`. Des essais couvrant les valeurs 59, 60 et 61 permettraient de mettre en évidence cette erreur.

Cet exemple volontairement simple illustre le problème de la confiance accordée au code généré. Sans comprendre la règle métier et le fonctionnement du code, il est difficile de savoir si la solution est correcte.

En architecture logicielle, les décisions sont rarement aussi simples. Le choix d'une solution dépend notamment du budget, de l'environnement technologique existant, des compétences de l'équipe, des exigences de sécurité et des contraintes organisationnelles. Une proposition de l'IA peut être techniquement valide sans être adaptée au projet.

C'est d'ailleurs pour cette raison que la réponse d'un architecte commence si souvent par « Ça dépend ».

## Apprendre les concepts plutôt que toutes les fonctionnalités

Les outils d'intelligence artificielle évoluent à un rythme qui rend pratiquement impossible le suivi de chacune de leurs nouveautés. Même en consacrant du temps à la veille technologique, je dois faire des choix sur ce que j'approfondis.

Pour un développeur, il est plus pertinent de comprendre les concepts qui se retrouvent dans plusieurs outils :

| Concept | Utilité |
| --- | --- |
| Prompt | Formuler une demande et préciser le résultat attendu. |
| Contexte | Fournir les informations nécessaires à la compréhension du problème. |
| Instructions | Définir les conventions et les contraintes à respecter. |
| Skills | Rendre réutilisables des connaissances ou des méthodes spécialisées. |
| Agents | Déléguer des tâches qui nécessitent plusieurs étapes et l'utilisation d'outils. |
| Jetons | Comprendre les limites de contexte et certains coûts de consommation. |

Les implémentations varient d'un produit à l'autre. Les compétences acquises en structurant une demande, en préparant un contexte et en évaluant les résultats demeurent toutefois transférables.

## L'intelligence artificielle comme deuxième regard

Une utilisation que j'apprécie particulièrement dans mon quotidien est la revue de code assistée par l'IA. J'ai notamment des skills qui permettent d'orienter mes outils vers certains aspects de la qualité logicielle.

Il m'arrive de demander à Copilot de réviser une implémentation en portant une attention particulière aux règles métier, aux cas limites, à la performance ou à la sécurité. Certaines recommandations mettent en évidence des situations que je n'avais pas considérées. D'autres reposent sur des hypothèses qui ne correspondent pas à la réalité du système.

C'est à moi de déterminer lesquelles sont pertinentes et de les valider. Cette utilisation est particulièrement pratique à 16 h 49, lorsque je souhaite obtenir un deuxième regard sans déranger un collègue à quelques minutes de la fin de sa journée. Elle ne remplace pas pour autant les échanges avec l'équipe ni les revues de code humaines.

## Savoir quand ne pas utiliser l'IA

Les modèles génératifs ne garantissent ni un résultat identique ni un résultat correct à chaque exécution. Lorsqu'un outil spécialisé permet d'effectuer une opération de manière prévisible, il est souvent préférable de l'utiliser.

| Tâche | Outil à privilégier |
| --- | --- |
| Renommer une classe | Refactoring de l'IDE |
| Formater du code | Formateur automatique |
| Vérifier la compilation | Compilateur |
| Valider un comportement | Tests automatisés |
| Détecter certaines vulnérabilités connues | Analyseur de sécurité |
| Explorer une approche ou réviser une solution | Assistant IA et jugement humain |

Il est inutile de faire modifier manuellement toutes les références d'une classe par un agent si l'IDE propose déjà une opération de renommage qui tient compte de la structure du code.

Il faut également conserver la capacité de travailler lorsque les services d'IA sont indisponibles, que les quotas sont atteints ou que le résultat proposé ne répond pas au besoin.

## Votre code, votre responsabilité

L'utilisation de l'intelligence artificielle en entreprise soulève des enjeux de confidentialité, de sécurité et de responsabilité professionnelle.

Nous devons respecter les règles de l'organisation, utiliser les outils autorisés, limiter les permissions des agents et éviter de transmettre des renseignements personnels, des secrets ou du code confidentiel à des services qui ne sont pas approuvés pour les recevoir. La provenance et les licences du code méritent également notre attention lorsque la situation l'exige.

Le code que nous livrons doit faire l'objet de la même validation, peu importe qu'il ait été écrit par un humain ou généré par un agent. La responsabilité juridique dépend du contexte, mais en tant que professionnel, je dois être en mesure d'expliquer les décisions prises et de signaler les risques identifiés.

> Vous pouvez déléguer la rédaction du code. Vous ne pouvez pas déléguer votre responsabilité professionnelle.

## L'IA transforme également l'expérience développeur

L'accélération de la production du code déplace certains goulots d'étranglement du processus de développement. Lorsqu'un agent modifie une application rapidement, il doit tout de même attendre sa compilation et l'exécution des essais avant de pouvoir analyser les résultats et poursuivre son travail.

Les optimisations de l'expérience développeur (DevEx) prennent alors une nouvelle dimension. Des compilations plus rapides, des essais ciblés, des messages d'erreur exploitables et des journaux moins bruyants peuvent améliorer les boucles de rétroaction autant pour les développeurs que pour les agents.

Une sortie de commande inutilement volumineuse peut aussi occuper une partie importante du contexte du modèle et augmenter la consommation de jetons. Il ne s'agit pas de supprimer les informations nécessaires au diagnostic, mais de mieux structurer les résultats et de ne transmettre que les informations pertinentes à la tâche.

C'est un aspect que j'ai notamment retenu de ma veille autour de [.NET Conf](https://www.dotnetconf.net/). L'adoption de l'IA nous amène aussi à revoir l'environnement dans lequel nous développons les logiciels.

## Comment se préparer à cette nouvelle réalité?

Je ne peux pas prédire à quoi ressemblera le marché de l'emploi lorsque les étudiants qui commencent aujourd'hui leur DEC termineront leur formation. La disponibilité de l'électricité, des centres de données et des puces, les coûts d'exploitation ainsi que la rentabilité des fournisseurs d'IA pourraient influencer l'évolution et l'accessibilité de ces outils.

Une correction du marché est possible, sans pour autant remettre en question toutes les transformations déjà amorcées. Il est préférable d'investir dans des compétences qui demeureront utiles, peu importe les outils disponibles dans quelques années.

Pour une personne qui commence sa formation, je privilégierais une progression en trois étapes :

1. Apprendre à programmer et à résoudre des problèmes de manière autonome. Lorsque les enseignants autorisent l'IA, lui demander des indices ou des explications plutôt que systématiquement une solution complète.
2. Expérimenter avec l'IA à mesure que les connaissances se consolident. Comparer des solutions, réviser du code, écrire des essais et vérifier les résultats proposés.
3. Apprendre à orchestrer des agents dans des projets plus complets, en définissant des instructions et des critères de réussite, puis en validant le travail produit.

Je recommande également de réaliser des projets personnels, de se familiariser avec Git et d'entretenir une petite routine de veille technologique. Suivre une ou deux sources de qualité et prendre le temps de comprendre certaines nouveautés peut déjà faire une différence.

Les étudiants admissibles peuvent notamment profiter du [GitHub Student Developer Pack](https://education.github.com/pack) et de [GitHub Copilot Student](https://docs.github.com/fr/copilot/how-tos/copilot-on-github/set-up-copilot/enable-copilot/set-up-for-students), offert gratuitement aux étudiants dont le statut est vérifié, selon les conditions et les limites applicables.

## Conclusion

Je demeure convaincu qu'il est pertinent de choisir une carrière en informatique. Le marché sera peut-être plus exigeant pour les prochaines cohortes, mais celles-ci auront également accès à des outils dont nous aurions rêvé lorsque nous étions étudiants.

Il faudra apprendre à utiliser ces outils sans leur déléguer notre capacité à réfléchir. Les entreprises devront, de leur côté, continuer à créer des occasions pour la relève d'acquérir l'expérience nécessaire à l'exercice de ce métier.

L'intelligence artificielle représente une vague importante dans notre industrie. Nous ne pourrons probablement pas l'empêcher d'arriver, mais nous pouvons apprendre à naviguer dessus plutôt que de nous laisser submerger.

N'apprenez pas seulement à utiliser l'intelligence artificielle. Apprenez à devenir le développeur capable de la diriger.
