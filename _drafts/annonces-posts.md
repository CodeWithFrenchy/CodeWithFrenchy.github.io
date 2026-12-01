---
title: Page qui contient les annonces de mes posts
date: 2023-01-01 20:00:00 -0400
categories: []
tags: []
---

> 💡 Attention : Ne pas oublier de mettre les publications les plus récentes en premier.

## Template à utiliser

### Titre

Version Linkedin :

---



""

---

Version Twitter : 

---



---

## Annonces

### Validation asynchrone avec DataAnnotations dans .NET 11

Version Linkedin :

---



""

---

Version Twitter : 

---



---

### Faut-il abstraire les mappings dans les tests unitaires

Version Linkedin :

---

🧪 AutoMapper : pourquoi simuler vos mappings dans vos tests unitaires ?
(English version available below)

La présence d'une interface IMapper dans le constructeur d'un service justifie-t-elle sa simulation dans les tests unitaires ?

À mon avis, non. Abstraire une dépendance et décider de la simuler sont deux décisions distinctes.

Pour une transformation rapide, déterministe et sans effet de bord, je privilégie le véritable mapper. Simuler son résultat risque de masquer des erreurs dans le comportement de votre application.

Dans mon nouvel article, je présente mes recommandations :

• Valider globalement la configuration AutoMapper avec AssertConfigurationIsValid().
• Conserver les véritables profils de mapping dans les tests.
• Vérifier les valeurs produites par les transformations importantes.
• Simuler les dépendances externes plutôt que les transformations en mémoire.
• Compléter la couverture des projections ProjectTo avec des tests d'intégration.
• Appliquer les mêmes principes à Mapperly et aux mappings manuels.

La validation de configuration constitue également un mécanisme de rétroaction intéressant pour les agents IA qui modifient vos modèles et vos DTO.

Une configuration valide ne garantit pas une transformation correcte. Vos tests doivent couvrir ces deux aspects.

📖 Mon article : https://codewithfrenchy.com/posts/abstraire-mapping-tests-unitaires/

------------------------------

🧪 AutoMapper: Why mock your mappings in unit tests?

Does having an IMapper interface in a service constructor justify mocking it in unit tests?

In my opinion, no. Abstracting a dependency and deciding to mock it are two separate decisions.

For fast, deterministic, side-effect-free transformations, I prefer keeping the real mapper. Mocking its output risks hiding errors in your application's behavior.

In my latest article, I share my recommendations:

• Validate the entire AutoMapper configuration with AssertConfigurationIsValid().
• Keep real mapping profiles in your tests.
• Verify the values produced by important transformations.
• Mock external dependencies rather than in-memory transformations.
• Complement ProjectTo coverage with integration tests.
• Apply the same principles to Mapperly and manual mappings.

Configuration validation also provides a useful feedback mechanism for AI agents modifying your models and DTOs.

A valid configuration does not guarantee a correct transformation. Your tests should cover both aspects.

📖 My article : https://codewithfrenchy.com/posts/abstraire-mapping-tests-unitaires/

#CodeWithFrenchy #DotNet #CSharp #AutoMapper #Mapperly #UnitTesting #XUnit #SoftwareTesting #SoftwareArchitecture #BestPractices #AIAgents

"2026-11-30-Abstraire les mappings en tests unitaires.png"

---

Version Twitter : 

---

🧪 Pourquoi simuler AutoMapper dans vos tests unitaires ?

Privilégiez le vrai mapper, validez sa configuration et vérifiez les transformations. Une configuration valide ne garantit pas un mapping correct.

📖 https://codewithfrenchy.com/posts/abstraire-mapping-tests-unitaires/

#CodeWithFrenchy #DotNet #AutoMapper

---

### Ce que les .NET Conf Community Days 2026 nous apprennent

Version Linkedin :

---

🚀 .NET Conf Community Days 2026 : au-delà des nouveautés de .NET 11 !
(English version available below)

Après les annonces de .NET Conf, les Community Days des 12 et 13 novembre ont donné la parole aux développeurs pour partager leurs expériences concrètes.

J'ai pris le temps d'analyser plusieurs conférences et de rassembler les principaux enseignements dans un nouvel article sur mon blogue CodeWithFrenchy.

Les sujets à retenir :

• IA et agents : fournir le bon contexte, encadrer les accès et valider les résultats.
• Modernisation : migrer progressivement de WebForms vers Blazor et éviter la surarchitecture.
• Infrastructure : comparer Pulumi en C# avec les modules Bicep et Terraform.
• Observabilité : uniformiser les métriques et les traces avec OpenTelemetry.
• C# 15 et .NET 11 : améliorer la modélisation avec les types union et les hiérarchies fermées.
• Tests et architecture : combiner FsCheck, Verify, Clean Architecture et modularité selon les besoins.

Ce qui ressort de ces conférences, c'est l'importance d'adapter les choix techniques aux contraintes réelles des projets.

Les nouveautés sont intéressantes, mais leur valeur dépend de la manière dont elles répondent à vos besoins.

📖 Article original : https://codewithfrenchy.com/posts/dotnet-conf-community-days-2026/

------------------------------

🚀 .NET Conf Community Days 2026: Beyond the .NET 11 announcements!

Following .NET Conf, the November 12-13 Community Days brought developers together to share practical experiences.

I've reviewed several sessions and gathered their main lessons in a new article on my CodeWithFrenchy blog.

Key takeaways:

• AI and agents: Provide relevant context, enforce access boundaries, and validate results.
• Modernization: Migrate incrementally from WebForms to Blazor and avoid unnecessary architectural complexity.
• Infrastructure: Compare C# with Pulumi against reusable Bicep and Terraform modules.
• Observability: Standardize metrics and traces with OpenTelemetry.
• C# 15 and .NET 11: Improve modeling with union types and closed hierarchies.
• Testing and architecture: Apply FsCheck, Verify, Clean Architecture, and modularity where appropriate.

The recurring theme is the importance of adapting technical decisions to real project constraints.

New features matter, but their value depends on how well they address your needs.

📖 Original article : https://codewithfrenchy.com/posts/dotnet-conf-community-days-2026/

#CodeWithFrenchy #DotNetConf #DotNet11 #CSharp15 #Azure #AI #OpenTelemetry #IaC #SoftwareArchitecture #DevOps

"2026-11-22-dotnet-conf-community-days-2026.png"

---

Version Twitter : 

---

🚀 .NET Conf Community Days 2026 : au-delà de .NET 11 !

IA, modernisation, OpenTelemetry, C# 15, IaC et architecture : j'ai rassemblé les enseignements des conférences et leurs applications concrètes.

📖 Mon article : https://codewithfrenchy.com/posts/dotnet-conf-community-days-2026/

#CodeWithFrenchy

---

### Microsoft Ignite 2026 : de Copilot aux agents d’entreprise

Version Linkedin :

---

🚀 Microsoft Ignite 2026 : Copilot et les agents IA prennent une nouvelle dimension !
(English version available below)

Microsoft Ignite 2026 se termine aujourd'hui avec de nombreuses annonces !

Cette année, Microsoft a insisté sur l'intégration des agents IA dans les entreprises, avec une attention portée aux données, à la sécurité et à la gouvernance.

Je reviens sur les principales annonces dans mon nouvel article.

Les nouveautés à retenir :

• Microsoft Copilot : Workspaces, Autopilot et Copilot Code pour automatiser les tâches.
• Microsoft IQ : un contexte organisationnel partagé entre Copilot et les agents.
• Microsoft Foundry : évaluation et surveillance des agents en production.
• Azure : Agent Grid, Agent Sandbox, Cobalt 200 et Azure Catalyst.
• Données : Azure HorizonDB et conteneurs Azure SQL Database.
• Agent 365 : gouvernance, identités, permissions et suivi des coûts.
• Microsoft Perception : agents spécialisés en cybersécurité.

Certaines fonctionnalités sont disponibles, d'autres restent en aperçu ou réservées au programme Frontier.

Mon point de vue : Microsoft souhaite faire des agents IA des composants des systèmes d'entreprise.

Leur adoption devra reposer sur des besoins concrets, des résultats mesurables et des contrôles adaptés.

L'expertise humaine demeure indispensable.

📖 Mon article : https://codewithfrenchy.com/posts/microsoft-ignite-2026/

------------------------------

🚀 Microsoft Ignite 2026: Copilot and AI agents are entering a new phase!

Microsoft Ignite 2026 wraps up today with plenty of announcements!

Microsoft emphasized integrating AI agents into enterprise workflows, focusing on data, security, and governance.

I review the major announcements in my latest article.

Key highlights:

• Microsoft Copilot: Workspaces, Autopilot, and Copilot Code for task automation.
• Microsoft IQ: Shared organizational context for Copilot and agents.
• Microsoft Foundry: Agent evaluation and production monitoring.
• Azure: Agent Grid, Agent Sandbox, Cobalt 200, and Azure Catalyst.
• Data: Azure HorizonDB and Azure SQL Database containers.
• Agent 365: Governance, identities, permissions, and cost management.
• Microsoft Perception: Specialized cybersecurity agents.

Some capabilities are available, while others remain in preview or limited to Frontier.

My takeaway: Microsoft is positioning AI agents as components of enterprise systems.

Adoption must be driven by concrete needs, measurable outcomes, and appropriate controls.

Human expertise remains essential.

📖 My article : https://codewithfrenchy.com/posts/microsoft-ignite-2026/

#CodeWithFrenchy #MicrosoftIgnite #Ignite2026 #MicrosoftCopilot #AIAgents #Azure #MicrosoftFoundry #Cybersecurity #CloudComputing #AI

"2026-11-20-microsoft-ignite-2026.png"

---

Version Twitter : 

---

🚀 Microsoft Ignite 2026 : les agents IA au cœur des annonces !

Copilot, Microsoft IQ, Foundry, Azure et Agent 365 : les nouveautés pour intégrer et gouverner l'IA en entreprise.

Je résume les annonces à retenir !

📖 https://codewithfrenchy.com/posts/microsoft-ignite-2026/

#CodeWithFrenchy

---

### Aspire 17 - un tableau de bord repensé et des changements à planifier

Version Linkedin :

---

🚀 Aspire 17 : un tableau de bord repensé et des changements à anticiper !
(English version available below)

Aspire 17.0 est disponible depuis le 17 novembre 2026 !

Cette nouvelle version améliore l'expérience de développement, l'observabilité et les outils d'orchestration, tout en apportant plusieurs changements à prévoir avant une mise à niveau.

Dans mon nouvel article, je reviens sur les principales nouveautés :

• Tableau de bord repensé : vue centralisée des ressources, métriques, traces et performances.
• CLI amélioré : complétion des commandes, gestion des secrets et intégration des agents IA.
• Go : prise en charge des AppHost Go, toujours en aperçu.
• Kubernetes : stabilisation des intégrations et améliorations pour AKS.
• Intégrations Azure : nouveautés pour Microsoft Entra ID, API Management et Microsoft Foundry.
• Visual Studio Code : nouveaux outils pour faciliter le diagnostic et le débogage.

⚠️ Quelques changements méritent votre attention :

• .NET 10 devient la version minimale pour les AppHost.
• AddProject et Aspire.AppHost.Sdk sont désormais dépréciés.
• Certains packages clients sont retirés ou remplacés.
• AKS adopte de nouvelles identités gérées et le niveau Standard par défaut, avec des coûts associés.

Mon conseil : prenez le temps de vérifier les changements incompatibles avant de mettre à jour vos projets.

📖 Mon article : https://codewithfrenchy.com/posts/aspire-17/

------------------------------

🚀 Aspire 17: A redesigned dashboard and important migration changes!

Aspire 17.0 has been available since November 17, 2026!

This release improves the developer experience, observability, and orchestration tools while introducing changes worth reviewing before upgrading.

In my latest article, I cover the key updates:

• Redesigned dashboard: Centralized resource monitoring, metrics, traces, and performance insights.
• Improved CLI: Command completion, secret management, and AI coding agent integration.
• Go: Support for Go AppHosts, still in preview.
• Kubernetes: Stable integrations and AKS improvements.
• Azure integrations: Updates for Microsoft Entra ID, API Management, and Microsoft Foundry.
• Visual Studio Code: New debugging and diagnostic tools.

⚠️ Important migration considerations:

• .NET 10 is now the minimum supported version for AppHosts.
• AddProject and Aspire.AppHost.Sdk are deprecated.
• Some client packages have been removed or replaced.
• AKS introduces new managed identities and defaults to the Standard tier, with associated costs.

My recommendation: review the breaking changes before upgrading your existing projects.

📖 My article : https://codewithfrenchy.com/posts/aspire-17/

#CodeWithFrenchy #Aspire #DotNet #DotNet10 #Azure #AKS #Kubernetes #DevOps #Observability #CloudNative

"2026-11-20-aspire-17.png"

---

Version Twitter : 

---

🚀 Aspire 17 est disponible !

Tableau de bord repensé, CLI amélioré, AppHost Go et Kubernetes stabilisé.

⚠️ Attention aux changements incompatibles avant la migration, notamment pour .NET et AKS !

📖 https://codewithfrenchy.com/posts/aspire-17/

#CodeWithFrenchy

---

### 🔐 Agents IA : leur donner plus d'autonomie sans compromettre votre sécurité !

Version Linkedin :

---

🔐 Agents IA : leur donner plus d'autonomie sans compromettre votre sécurité !
(English version available below)

Vous confiez à GitHub Copilot ou à un autre agent IA la modernisation d'une application .NET ?

L'agent analyse votre code, modifie des fichiers, installe des dépendances et exécute des commandes.

Mais à quelles ressources a-t-il réellement accès ?

À la .NET Conf 2026, Microsoft a présenté différentes approches pour isoler les agents de développement.

Dans mon nouvel article, je compare trois solutions :

• GitHub Copilot CLI : restrictions locales sur les commandes et les accès.
• Docker Sandboxes : isolation dans une microVM locale.
• Azure Container Apps Sandboxes : exécution isolée dans Azure.

J'aborde également les mesures à prévoir :

• Limiter les accès aux fichiers, aux secrets et au réseau.
• Contrôler les permissions des outils MCP.
• Séparer les identités de développement et de publication.
• Vérifier les changements dans un pipeline CI indépendant.
• Encadrer la durée de vie et les coûts des environnements.

Un point important : approuver une commande ne signifie pas limiter ce qu'elle est autorisée à faire.

Mon point de vue : l'autonomie des agents doit s'accompagner de véritables contrôles techniques, indépendants des instructions fournies à l'IA.

📖 Mon article : https://codewithfrenchy.com/posts/agents-developpement-isolation-acces/

------------------------------

🔐 AI Coding Agents: More autonomy without compromising security!

Are you using GitHub Copilot or another AI agent to modernize a .NET application?

The agent analyzes code, modifies files, restores dependencies, and executes commands.

But what resources can it actually access?

At .NET Conf 2026, Microsoft presented different approaches to isolating development agents.

In my latest article, I compare three options:

• GitHub Copilot CLI: Local restrictions on commands and access.
• Docker Sandboxes: Isolation inside a local microVM.
• Azure Container Apps Sandboxes: Isolated execution in Azure.

I also cover practical security measures:

• Restrict access to files, secrets, and network destinations.
• Control permissions granted to MCP tools.
• Separate development and publishing identities.
• Validate changes through an independent CI pipeline.
• Manage sandbox lifecycles and costs.

An important distinction: approving a command doesn't restrict what that command is allowed to access.

My takeaway: greater agent autonomy requires enforceable technical boundaries, not simply instructions telling AI what it should or shouldn't do.

📖 My article : https://codewithfrenchy.com/posts/agents-developpement-isolation-acces/

#CodeWithFrenchy #AI #AIAgents #GitHubCopilot #DotNet #Azure #AzureContainerApps #Docker #MCP #DevSecOps #Security

"2026-11-17-agents-developpement-isolation-acces.png"

---

Version Twitter : 

---

🔐 Agents IA : autonomie ne signifie pas sécurité !

GitHub Copilot CLI, Docker Sandboxes et Azure Container Apps : comment isoler vos agents et limiter leurs accès aux fichiers, secrets et réseaux ?

📖 https://codewithfrenchy.com/posts/agents-developpement-isolation-acces/

#CodeWithFrenchy

---


### 🚀 Aspire : démarrez, observez et diagnostiquez toute votre application !

Version Linkedin :

---

🚀 .Aspire : démarrez, observez et diagnostiquez toute votre application !
(English version available below)

Votre application fonctionne avec une API, une interface, une base de données et un worker ?

Vous connaissez alors les défis du démarrage local et du diagnostic lorsqu'un problème touche plusieurs composants.

À la .NET Conf 2026, Microsoft a présenté les évolutions d'Aspire pour simplifier ces opérations.

Dans mon nouvel article, je prends l'exemple d'une application de gestion de commandes avec ASP.NET Core, Blazor, PostgreSQL et un worker .NET.

Les points à retenir :

• Centraliser les dépendances et le démarrage avec AppHost.
• Gérer les connexions et l'initialisation de la base de données.
• Observer les journaux, traces et métriques avec OpenTelemetry.
• Diagnostiquer un traitement asynchrone entre une API et un worker.
• Donner aux agents IA accès aux observations avec Aspire CLI et MCP.
• Valider les correctifs avec des tests d'intégration xUnit.

Un exemple concret : votre API retourne HTTP 202, mais la commande reste en attente. Aspire aide à retrouver où le traitement a échoué.

Mon point de vue : un agent IA qui modifie du code doit aussi être capable de vérifier le comportement de l'application complète.

La compilation réussie ne suffit pas. Il faut confirmer le résultat métier.

📖 Mon article : https://codewithfrenchy.com/posts/aspire-demarrer-observer-diagnostiquer/

------------------------------

🚀 Aspire: Start, observe, and diagnose your entire application!

Does your application include an API, a frontend, a database, and a background worker?

Then you know how challenging local setup and troubleshooting can become when issues span multiple components.

At .NET Conf 2026, Microsoft presented Aspire improvements designed to simplify these workflows.

In my latest article, I walk through an order management application built with ASP.NET Core, Blazor, PostgreSQL, and a .NET worker.

Key takeaways:

• Centralize dependencies and startup with AppHost.
• Manage service connections and database initialization.
• Observe logs, traces, and metrics with OpenTelemetry.
• Diagnose asynchronous processing across an API and a worker.
• Give AI agents access to runtime observations through Aspire CLI and MCP.
• Validate fixes with xUnit integration tests.

A practical example: your API returns HTTP 202, but the order remains pending. Aspire helps identify where processing failed.

My takeaway: AI agents should verify the behavior of the entire application, not simply modify code.

A successful build isn't enough. The expected business outcome must also be confirmed.

📖 My article : https://codewithfrenchy.com/posts/aspire-demarrer-observer-diagnostiquer/

#CodeWithFrenchy #DotNet #Aspire #AspNetCore #OpenTelemetry #Observability #MCP #AI #DevOps

"2026-11-17-aspire-demarrer-observer-diagnostiquer.png"

---

Version Twitter : 

---

🚀 Aspire : simplifiez le diagnostic de vos applications !

API, worker, PostgreSQL et Blazor : centralisez le démarrage et suivez vos traitements avec OpenTelemetry.

Et donnez aux agents IA les moyens de vérifier leurs correctifs !

📖 https://codewithfrenchy.com/posts/aspire-demarrer-observer-diagnostiquer/

#CodeWithFrenchy

---

### ⚡ .NET 11 : et si vos compilations devenaient beaucoup plus rapides ?

Version Linkedin :

---

⚡ .NET 11 : et si vos compilations devenaient beaucoup plus rapides ?
(English version available below)

Vous modifiez quelques lignes de C#, lancez un test et attendez plusieurs secondes avant d'obtenir un résultat ?

Le problème ne vient pas toujours du compilateur. MSBuild, les caches, les dépendances et les copies de fichiers contribuent aussi au temps d'attente.

À la .NET Conf 2026, Microsoft a présenté des améliorations intéressantes avec MSBuild multithread et C# Dev Kit 11.

Quelques chiffres publiés sur une solution Aspire de 407 projets :

• Chargement complet : de 84,1 à 3 secondes.
• Build sans modification : de 34,4 à 0,88 seconde.
• Build après modification : de 36,1 à 2,1 secondes.
• Mémoire du serveur Dev Kit : de 2 072 à 316 Mo.

Dans mon nouvel article, je présente :

• Le fonctionnement de MSBuild multithread et son option expérimentale -mt.
• Les nouveaux mécanismes de cache et de compilation incrémentale.
• Une méthode de comparaison reproductible avec PowerShell et les journaux MSBuild.
• Les différences entre les gains sur un poste de développement et dans un pipeline CI/CD.

Ces chiffres proviennent des scénarios mesurés par Microsoft. Vos résultats dépendront de votre solution et de votre environnement.

Mon point de vue : avant d'ajouter des ressources à vos agents de compilation, mesurez où se trouve réellement le temps perdu.

📖 Mon article : https://codewithfrenchy.com/posts/compilation-dotnet-msbuild-csharp-devkit/

------------------------------

⚡ .NET 11: What if your builds could become significantly faster?

You change a few lines of C#, run a test, and wait several seconds before getting a result.

The compiler isn't always the bottleneck. MSBuild, caching, dependencies, and output copying also contribute to build times.

At .NET Conf 2026, Microsoft presented improvements involving multithreaded MSBuild and C# Dev Kit 11.

Some published results on a 407-project Aspire solution:

• Full solution load: 84.1 to 3 seconds.
• No-change build: 34.4 to 0.88 seconds.
• Build after a code change: 36.1 to 2.1 seconds.
• Dev Kit server memory: 2,072 to 316 MB.

In my latest article, I cover:

• How multithreaded MSBuild works and its experimental -mt option.
• Project caching and incremental build improvements.
• A reproducible benchmarking approach using PowerShell and MSBuild logs.
• Why developer workstations and CI/CD pipelines benefit differently.

These results come from Microsoft's benchmarks. Your results will depend on your solution and environment.

My takeaway: before adding more resources to your build agents, measure where the time is actually being spent.

📖 My article : https://codewithfrenchy.com/posts/compilation-dotnet-msbuild-csharp-devkit/

#CodeWithFrenchy #DotNet #DotNet11 #MSBuild #CSharp #CSharpDevKit #BuildPerformance #DevOps #CICD

"2026-11-17-compilation-dotnet-msbuild-csharp-devkit.png"

---

Version Twitter : 

---

⚡ .NET 11 : des compilations beaucoup plus rapides !

MSBuild multithread et C# Dev Kit 11 réduisent les temps d'attente.

Découvrez les gains annoncés et comment les mesurer sur vos projets.

📖 https://codewithfrenchy.com/posts/compilation-dotnet-msbuild-csharp-devkit/

#CodeWithFrenchy

---

### 🚀 EF Core 11 : vos requêtes SQL sont-elles réellement plus performantes ?

Version Linkedin :

---

🚀 EF Core 11 : vos requêtes SQL sont-elles réellement plus performantes ?
(English version available below)

Une nouvelle version d'Entity Framework Core apporte des optimisations intéressantes. Mais un SQL plus court ne signifie pas nécessairement une requête plus rapide !

À la .NET Conf 2026, Microsoft a présenté plusieurs améliorations d'EF Core 11 concernant les requêtes LINQ, SQL Server et les outils de migration.

Dans mon nouvel article, je présente les points à retenir :

• La suppression de certaines jointures inutiles dans les requêtes fractionnées.
• Les nouvelles traductions JSON avec JSON_CONTAINS et JSON_PATH_EXISTS.
• Le support des index sur les propriétés des types complexes.
• Les nouveautés de dotnet ef, notamment le fichier dotnet-ef.json.
• Les changements de compatibilité SQL Server à surveiller.
• Une méthode pour comparer les plans d'exécution, les lectures logiques et le temps CPU.

Je propose également une démarche pour comparer EF Core 10 et EF Core 11 dans des conditions reproductibles.

Mon point de vue : une optimisation ne se confirme pas en regardant uniquement le SQL généré.

Il faut mesurer le travail réellement effectué par SQL Server et vérifier les résultats métier avant de conclure à un gain.

📖 Mon article : https://codewithfrenchy.com/posts/ef-core-11-evaluer-gains-requetes/

------------------------------

🚀 EF Core 11: Are your SQL queries actually faster?

A new Entity Framework Core release brings interesting optimizations. But shorter SQL doesn't necessarily mean faster queries!

At .NET Conf 2026, Microsoft introduced several EF Core 11 improvements targeting LINQ queries, SQL Server, and migration tooling.

In my latest article, I cover:

• Removing unnecessary joins from certain split queries.
• New JSON translations with JSON_CONTAINS and JSON_PATH_EXISTS.
• Index support for complex type properties.
• dotnet ef improvements, including dotnet-ef.json.
• SQL Server compatibility changes to watch for.
• Comparing execution plans, logical reads, and CPU time.

I also share a reproducible approach to comparing EF Core 10 and EF Core 11.

My takeaway: generated SQL alone isn't enough to confirm a performance improvement.

Measure the actual work performed by SQL Server and validate business results before claiming a performance gain.

📖 My article : https://codewithfrenchy.com/posts/ef-core-11-evaluer-gains-requetes/

#CodeWithFrenchy #DotNet #DotNet11 #EFCore #EFCore11 #SQLServer #LINQ #Performance #DatabaseOptimization

"2026-11-17-ef-core-11-evaluer-gains-requetes.png"

---

Version Twitter : 

---

🚀 EF Core 11 : vos requêtes sont-elles vraiment plus rapides ?

Jointures optimisées, nouvelles fonctions JSON et index améliorés.

Je vous montre comment mesurer les gains réels avec SQL Server.

📖 https://codewithfrenchy.com/posts/ef-core-11-evaluer-gains-requetes/

#CodeWithFrenchy

---

### 🤖 Moderniser une application .NET avec GitHub Copilot : jusqu'où laisser l'IA intervenir ?

Version Linkedin :

---

🤖 Moderniser une application .NET avec GitHub Copilot : jusqu'où laisser l'IA intervenir ?
(English version available below)

Migrer une application .NET Framework vers .NET 11 représente bien davantage qu'une mise à jour de packages.

Entre les dépendances historiques, les règles métier, l'authentification et les intégrations, chaque transformation comporte des risques.

À la .NET Conf 2026, Microsoft a présenté les capacités de GitHub Copilot pour accompagner la modernisation des applications .NET.

Dans mon nouvel article, je propose une démarche concrète :

• Évaluer une application existante et ses dépendances avec Copilot.
• Structurer un plan de migration avant de modifier le code.
• Migrer progressivement de Web Forms vers ASP.NET Core et Blazor.
• Conserver temporairement EF6 lorsque les contraintes le justifient.
• Valider les règles métier avec des tests de caractérisation.
• Préparer la coexistence, le déploiement et le retour arrière.

Mon point de vue : l'IA accélère les transformations techniques, mais les décisions d'architecture et la validation des comportements demeurent sous la responsabilité de l'équipe.

Une migration réussie ne se limite pas à une compilation sans erreur. L'application doit conserver ses comportements attendus et fonctionner correctement en production.

📖 Mon article : https://codewithfrenchy.com/posts/moderniser-dotnet-github-copilot/

------------------------------

🤖 Modernizing a .NET application with GitHub Copilot: How much should AI handle?

Migrating a .NET Framework application to .NET 11 involves much more than updating packages.

Legacy dependencies, business rules, authentication, and integrations all introduce migration risks.

At .NET Conf 2026, Microsoft demonstrated how GitHub Copilot supports .NET application modernization.

In my latest article, I share a practical approach:

• Assess existing applications and dependencies with Copilot.
• Build a migration plan before changing code.
• Gradually migrate Web Forms to ASP.NET Core and Blazor.
• Keep EF6 temporarily when technical constraints justify it.
• Protect business behavior through characterization tests.
• Plan coexistence, deployment, and rollback strategies.

My takeaway: AI accelerates technical transformations, but architecture decisions and behavioral validation remain the team's responsibility.

A successful migration goes beyond a clean build. The application must preserve expected behavior and operate reliably in production.

📖 My article : https://codewithfrenchy.com/posts/moderniser-dotnet-github-copilot/

#CodeWithFrenchy #DotNet #DotNet11 #GitHubCopilot #AppModernization #AspNetCore #Blazor #LegacyModernization #AI

"2026-11-17-moderniser-dotnet-github-copilot.png"

---

Version Twitter : 

---

🤖 Moderniser .NET avec GitHub Copilot !

De Web Forms à ASP.NET Core, l'IA accélère la migration.

Mais les règles métier, les tests et les décisions d'architecture restent essentiels.

📖 https://codewithfrenchy.com/posts/moderniser-dotnet-github-copilot/

#CodeWithFrenchy

---

### ⚡ .NET 11 : Runtime Async promet moins d'allocations et de meilleures performances !

Version Linkedin :

---

⚡ .NET 11 : Runtime Async promet moins d'allocations et de meilleures performances !
(English version available below)

Avec async et await, nous écrivons du code asynchrone depuis des années. Mais chaque niveau d'une chaîne d'appels entraîne un coût d'exécution.

Runtime Async, une fonctionnalité en préversion de .NET 11, vise à réduire ce coût sans modifier notre façon d'écrire du code C#.

Dans mon nouvel article, je présente les points à retenir :

• Le fonctionnement de Runtime Async et ses différences avec les machines à états classiques.
• La réduction des allocations et du coût de propagation des exceptions.
• Les résultats publiés par Microsoft, dont un scénario passant de 144 à 0 octet alloué.
• L'activation avec Features=runtime-async=on.
• Une démarche de comparaison avec BenchmarkDotNet, k6 et dotnet-counters.
• Les effets sur les piles d'exécution et le diagnostic.

Attention aux benchmarks ! Un gain important sur une méthode isolée ne garantit pas une amélioration équivalente sur une API complète.

Mon approche : comparer les deux modes sous .NET 11, mesurer les allocations, le CPU et les latences, puis valider les résultats sur une charge représentative.

📖 Mon article : https://codewithfrenchy.com/posts/runtime-async-dotnet11/

------------------------------

⚡ .NET 11: Runtime Async targets fewer allocations and better performance!

We've been writing asynchronous C# code with async and await for years. But every layer in an asynchronous call chain introduces execution overhead.

Runtime Async, a preview feature in .NET 11, aims to reduce that overhead without changing how we write asynchronous code.

In my latest article, I cover:

• How Runtime Async differs from traditional compiler-generated state machines.
• Reduced allocations and exception propagation overhead.
• Microsoft's published benchmarks, including a scenario dropping from 144 to 0 allocated bytes.
• Enabling the feature with Features=runtime-async=on.
• Comparing performance with BenchmarkDotNet, k6, and dotnet-counters.
• Improvements to execution stacks and diagnostics.

One important consideration: impressive microbenchmark results don't automatically translate into equivalent API performance gains.

My approach: compare both compilation modes on .NET 11, measure allocations, CPU, and latency, then validate the results under representative workloads.

📖 My article : https://codewithfrenchy.com/posts/runtime-async-dotnet11/

#CodeWithFrenchy #DotNet #DotNet11 #CSharp #RuntimeAsync #Performance #BenchmarkDotNet #AsyncAwait #K6

"2026-11-17-runtime-async-dotnet11.png"

---

Version Twitter : 

---

⚡ .NET 11 : Runtime Async réduit le coût de async/await !

Moins d'allocations, une propagation des exceptions optimisée et des diagnostics améliorés.

Je présente les gains et comment les mesurer avec BenchmarkDotNet et k6.

📖 https://codewithfrenchy.com/posts/runtime-async-dotnet11/

#CodeWithFrenchy

---

### NuGet : vos dépendances et vos pipelines de publication sont-ils suffisamment sécurisés ?

Version Linkedin :

---

🔐 NuGet : vos dépendances et vos pipelines de publication sont-ils suffisamment sécurisés ?
(English version available below)

Ajouter une dépendance NuGet est simple. Mais savez-vous ce qu'elle introduit dans votre application et quels risques elle représente pour votre chaîne de livraison ?

Avec l'arrivée des agents IA, les dépendances sont ajoutées et mises à jour plus rapidement. La sécurité de notre chaîne d'approvisionnement logicielle mérite une attention particulière.

Dans mon nouvel article, inspiré de la .NET Conf 2026, je présente plusieurs pratiques concrètes :

• Retarder l'adoption des nouvelles versions avec minPublishAgeHours.
• Contrôler les sources de paquets avec Package Source Mapping.
• Détecter les vulnérabilités directes et transitives avec NuGet Audit.
• Verrouiller les dépendances avec packages.lock.json.
• Comprendre les risques liés aux scripts et aux tâches MSBuild.
• Sécuriser la publication avec Trusted Publishing et OpenID Connect (OIDC).

Je présente également une approche pour séparer la validation et la publication dans vos pipelines CI/CD.

Mon constat : sécuriser NuGet ne consiste pas uniquement à analyser les vulnérabilités. Il faut protéger tout le parcours du paquet, de sa sélection jusqu'à sa distribution.

📖 Mon article : https://codewithfrenchy.com/posts/securiser-nuget-pipelines-publication/

------------------------------

🔐 NuGet: Are your dependencies and publishing pipelines secure enough?

Adding a NuGet dependency is easy. But do you know what it introduces into your application and the risks it brings to your software supply chain?

With AI agents accelerating dependency updates, supply chain security deserves more attention.

In my latest article, inspired by .NET Conf 2026, I cover practical measures:

• Delay adoption of newly published packages with minPublishAgeHours.
• Restrict package sources using Package Source Mapping.
• Detect direct and transitive vulnerabilities with NuGet Audit.
• Lock dependency resolution with packages.lock.json.
• Understand the risks of package scripts and MSBuild tasks.
• Secure package publishing through Trusted Publishing and OpenID Connect (OIDC).

I also explain how to separate validation and publishing responsibilities in CI/CD pipelines.

My takeaway: NuGet security goes beyond vulnerability scanning. It requires protecting the entire package lifecycle, from dependency selection to distribution.

📖 My article : https://codewithfrenchy.com/posts/securiser-nuget-pipelines-publication/

#CodeWithFrenchy #DotNet #NuGet #DevSecOps #CICD #SupplyChainSecurity #OIDC #GitHubActions #SoftwareSecurity

"2026-11-17-securiser-nuget-pipelines-publication.png"

---

Version Twitter : 

---

🔐 NuGet : vos dépendances sont-elles sécurisées ?

Dans mon article : audit des vulnérabilités, contrôle des sources, délais d'adoption et Trusted Publishing pour protéger vos pipelines CI/CD.

📖 https://codewithfrenchy.com/posts/securiser-nuget-pipelines-publication/

#CodeWithFrenchy

---

### 🔐 C# 15 et .NET 11 : de nouvelles règles pour sécuriser les API unsafe !

Version Linkedin :

---

🔐 C# 15 et .NET 11 : de nouvelles règles pour sécuriser les API unsafe !
(English version available below)

Une méthode C# reçoit une adresse mémoire avec nint et une longueur avec int. Aucun pointeur dans sa signature, mais les risques de sécurité mémoire sont bien présents.

Avec C# 15 et .NET 11, de nouvelles règles en préversion visent à rendre les obligations de sécurité mémoire explicites pour les appelants.

Dans mon nouvel article, je présente les points à retenir :

• La nouvelle signification du modificateur unsafe sur les API.
• La distinction entre un contrat unsafe et une opération effectuée dans un contexte unsafe.
• La documentation des obligations avec la balise XML safety.
• La protection des consommateurs avec une façade ReadOnlySpan<byte>.
• Les implications pour l'interopérabilité native et les bibliothèques existantes.
• La validation des contrats avec des tests de compilation.

Un point important : le compilateur signale les obligations de sécurité, mais ne garantit pas la validité d'une adresse mémoire.

L'objectif est de rendre ces responsabilités visibles, vérifiables et plus faciles à examiner lors des revues de code.

📖 Mon article : https://codewithfrenchy.com/posts/securite-memoire-csharp-api-unsafe/

------------------------------

🔐 C# 15 and .NET 11: New memory safety rules for unsafe APIs!

A C# method accepts a memory address through nint and a length through int. No pointer appears in its signature, yet memory safety risks still exist.

C# 15 and .NET 11 introduce preview rules that make memory safety obligations explicit for API callers.

In my latest article, I cover:

• The updated meaning of unsafe on API declarations.
• The distinction between unsafe contracts and unsafe operations.
• Documenting safety requirements with the XML safety tag.
• Protecting consumers through a ReadOnlySpan<byte> wrapper.
• Native interoperability and compatibility considerations.
• Validating API contracts through compilation tests.

An important distinction: the compiler makes safety obligations visible, but it cannot guarantee that a memory address is valid.

The goal is to make these responsibilities explicit, verifiable, and easier to review.

📖 My article : https://codewithfrenchy.com/posts/securite-memoire-csharp-api-unsafe/

#CodeWithFrenchy #DotNet #DotNet11 #CSharp #CSharp15 #MemorySafety #Interop #SoftwareSecurity

"2026-11-17-securite-memoire-csharp-api-unsafe.png"

---

Version Twitter : 

---

🔐 C# 15 et .NET 11 renforcent les contrats des API unsafe !

Au programme : sécurité mémoire, interopérabilité native et validation des obligations à la compilation.

📖 https://codewithfrenchy.com/posts/securite-memoire-csharp-api-unsafe/

#CodeWithFrenchy

---

### 🤖 Skills .NET : vos agents IA connaissent-ils vraiment vos pratiques ?

Version Linkedin :

---

🤖 Skills .NET : vos agents IA connaissent-ils vraiment vos pratiques ?
(English version available below)

GitHub Copilot et Claude Code connaissent C#, mais leurs recommandations ne respectent pas toujours les conventions de votre projet ou les versions de vos bibliothèques.

Les Agent Skills apportent une réponse intéressante : fournir aux agents des procédures et des connaissances adaptées aux tâches à accomplir.

Dans mon nouvel article, je présente :

• La différence entre les instructions du dépôt, les Agent Skills et les outils MCP.
• Un exemple de skill pour analyser les performances d'une requête EF Core.
• Le dépôt dotnet/skills et ses compétences spécialisées pour .NET.
• La distribution de skills dans les packages NuGet, en lien avec les versions des bibliothèques.
• Une méthode pour mesurer leur efficacité : qualité des résultats, temps, jetons consommés et effort de révision.

Mon point de vue : ajouter des instructions à un agent ne garantit pas de meilleurs résultats.

Avant d'adopter un skill dans votre équipe, comparez son apport sur des tâches réelles, avec et sans celui-ci.

📖 Mon article : https://codewithfrenchy.com/posts/skills-dotnet-agents/

------------------------------

🤖 .NET Agent Skills: Do your AI agents really understand your development practices?

GitHub Copilot and Claude Code understand C#, but their recommendations don't always align with your project's conventions or library versions.

Agent Skills help provide task-specific procedures and technical knowledge.

In my latest article, I cover:

• The differences between repository instructions, Agent Skills, and MCP tools.
• A practical EF Core query review skill.
• The dotnet/skills repository and its specialized .NET capabilities.
• Distributing version-specific skills through NuGet packages.
• Evaluating effectiveness through quality, execution time, token consumption, and human review effort.

My takeaway: giving agents more instructions doesn't automatically improve their output.

Measure the actual benefits on representative tasks before adopting a skill across your team.

📖 My article : https://codewithfrenchy.com/posts/skills-dotnet-agents/

#CodeWithFrenchy #DotNet #GitHubCopilot #ClaudeCode #AgentSkills #MCP #NuGet #EFCore #AI

"2026-11-17-skills-dotnet-agents.png"

---

Version Twitter : 

---

🤖 Vos agents IA respectent-ils vos pratiques .NET ?

Les Agent Skills apportent des procédures adaptées à vos projets.

Au programme : EF Core, MCP, NuGet et mesure des gains réels.

📖 https://codewithfrenchy.com/posts/skills-dotnet-agents/

#CodeWithFrenchy

---

### 🧪 Tests générés par l'IA : un pipeline vert ne garantit pas la qualité !

Version Linkedin :

---

🧪 Tests générés par l'IA : un pipeline vert ne garantit pas la qualité !
(English version available below)

GitHub Copilot et les agents IA accélèrent la rédaction des tests unitaires. Mais est-ce que leurs assertions détectent réellement les régressions métier ?

Un test qui vérifie uniquement qu'un résultat existe ne garantit pas son exactitude.

Dans mon nouvel article, je présente un exemple concret de calcul de commande pour aborder plusieurs pratiques :

• Vérifier des résultats attendus précis, plutôt que des conditions trop permissives.
• Tester les valeurs limites, notamment les seuils métier.
• Introduire volontairement des erreurs pour évaluer les assertions avec le mutation testing.
• Encadrer les agents IA avec des règles métier indépendantes de l'implémentation.
• Tirer parti de Microsoft.Testing.Platform pour l'exécution et le diagnostic des tests.

Mon constat : la qualité d'une suite de tests ne se mesure pas uniquement au nombre de tests réussis ou au pourcentage de couverture.

Ce qui compte, c'est sa capacité à détecter une erreur avant sa mise en production.

📖 Mon article : https://codewithfrenchy.com/posts/tests-generes-ia-assertions/

------------------------------

🧪 AI-generated tests: a green pipeline doesn't guarantee quality!

GitHub Copilot and AI agents accelerate unit test generation. But do their assertions actually catch business regressions?

A test that only checks whether a result exists doesn't guarantee correctness.

In my latest article, I walk through an order calculation example to highlight several practices:

• Assert precise expected results instead of relying on weak conditions.
• Test boundary values around business rules.
• Introduce intentional defects to evaluate assertions through mutation testing.
• Guide AI agents with business requirements independent of the implementation.
• Leverage Microsoft.Testing.Platform for test execution and diagnostics.

My takeaway: test quality isn't measured solely by passing test counts or code coverage.

What matters is whether your tests catch defects before production.

📖 My article : https://codewithfrenchy.com/posts/tests-generes-ia-assertions/

#CodeWithFrenchy #DotNet #UnitTesting #GitHubCopilot #AI #MutationTesting #xUnit #SoftwareQuality

"2026-11-17-tests-generes-ia-assertions.png"

---

Version Twitter : 

---

🧪 Tests générés par l'IA : un pipeline vert suffit-il ?

Des assertions trop faibles laissent passer des erreurs métier.

Je parle de tests aux limites, de mutation testing et de qualité des assertions.

📖 https://codewithfrenchy.com/posts/tests-generes-ia-assertions/

#CodeWithFrenchy

---

### C# : des outils internes sans fichier .csproj, même avec plusieurs fichiers !

Version Linkedin :

---

🛠️ C# : des outils internes sans fichier .csproj, même avec plusieurs fichiers !
(English version available below)

Besoin de valider un CSV, d'analyser un export ou d'automatiser un traitement ponctuel ?

Les applications C# basées sur des fichiers offrent une approche intéressante pour développer des utilitaires internes sans démarrer avec un projet traditionnel.

Dans mon nouvel article, je présente un exemple concret : un validateur CSV qui génère un rapport JSON.

Les points à retenir :

• `#:include` : répartir le code entre plusieurs fichiers C#.
• `#:package` : déclarer les dépendances NuGet directement dans le code.
• `dotnet run --file` : exécuter l'outil sans fichier .csproj.
• `dotnet format` : appliquer les conventions de votre équipe.
• CI/CD : valider les données avec des codes de sortie et un rapport JSON structuré.
• `dotnet project convert` : passer à un projet classique lorsque les besoins évoluent.

J'aborde également la gestion des dépendances, les tests, la distribution et les limites de cette approche.

Mon objectif : montrer comment garder un outil simple à démarrer, sans négliger sa maintenabilité.

📖 Mon article : https://codewithfrenchy.com/posts/applications-csharp-fichiers-outils-internes/

------------------------------

🛠️ C#: Build internal tools without a .csproj file, even across multiple files!

Need to validate CSV files, inspect exports, or automate occasional tasks?

C# file-based applications offer a practical approach to building internal utilities without starting with a traditional project.

In my latest article, I walk through a CSV validator that generates a structured JSON report.

Key takeaways:

• `#:include`: organize code across multiple C# files.
• `#:package`: declare NuGet dependencies directly in source files.
• `dotnet run --file`: execute tools without a .csproj file.
• `dotnet format`: enforce team coding conventions.
• CI/CD: validate data through exit codes and structured JSON reports.
• `dotnet project convert`: transition to a traditional project as requirements grow.

I also cover dependency management, testing, distribution, and architectural trade-offs.

The goal is simple: keep internal tools easy to start while maintaining a clear path toward long-term maintainability.

📖 My article : https://codewithfrenchy.com/posts/applications-csharp-fichiers-outils-internes/

#CodeWithFrenchy #DotNet #CSharp #DotNet11 #DevOps #CICD #NuGet #DeveloperTools

"2026-11-17-applications-csharp-fichiers-outils-internes.png"

---

Version Twitter : 

---

🛠️ C# sans .csproj !

Avec .NET 11 : plusieurs fichiers, NuGet et CI/CD.

Exemple concret : un validateur CSV.

📖 https://codewithfrenchy.com/posts/applications-csharp-fichiers-outils-internes/

#CodeWithFrenchy

---

### .NET Conf 2026 : ce que je retiens après plusieurs heures de conférences !

Version Linkedin :

---

🚀 .NET Conf 2026 : ce que je retiens après plusieurs heures de conférences !
(English version available below)

Du 10 au 13 novembre, la .NET Conf 2026 accompagnait le lancement de .NET 11.

Après avoir suivi plusieurs sessions, j'ai regroupé dans un nouvel article les annonces qui me semblent les plus pertinentes pour nos applications et nos équipes de développement.

Quelques sujets à retenir :

• .NET 11 et C# 15 : contrats plus expressifs, Runtime Async et optimisations du runtime.
• Performance : C# Dev Kit passe de 36,1 à 2,1 secondes pour une compilation incrémentale sur la solution Aspire de 407 projets, selon les mesures de Microsoft.
• Visual Studio et Copilot : nouveaux outils, choix de modèles et skills adaptés à .NET.
• EF Core 11 : améliorations LINQ, JSON et nouvelles capacités de recherche vectorielle.
• ASP.NET Core et Blazor : validation asynchrone, OpenAPI 3.2 et gestion des sessions.
• Aspire et Azure : observabilité, orchestration et environnements isolés pour les agents.
• Sécurité : dépendances NuGet, Trusted Publishing et cryptographie post-quantique.

Mon constat : les gains les plus intéressants concernent autant les outils et les processus de développement que les nouvelles fonctionnalités du framework.

Cet article constitue une vue d'ensemble. Je reviendrai sur plusieurs sujets dans de prochaines publications avec des exemples concrets.

📖 Mon article : https://codewithfrenchy.com/posts/dotnet-conf-2026/

------------------------------

🚀 .NET Conf 2026: My key takeaways after hours of technical sessions!

.NET Conf 2026 took place from November 10 to 13, alongside the launch of .NET 11.

After watching several sessions, I published a new article covering the announcements I consider most relevant for development teams and enterprise applications.

Key highlights:

• .NET 11 and C# 15: expressive contracts, Runtime Async, and runtime optimizations.
• Performance: C# Dev Kit reduced incremental build time from 36.1 to 2.1 seconds on the 407-project Aspire solution in Microsoft's benchmarks.
• Visual Studio and Copilot: improved tooling, model flexibility, and .NET-specific agent skills.
• EF Core 11: LINQ and JSON improvements, plus new vector search capabilities.
• ASP.NET Core and Blazor: asynchronous validation, OpenAPI 3.2, and session management.
• Aspire and Azure: observability, orchestration, and isolated agent environments.
• Security: NuGet dependencies, Trusted Publishing, and post-quantum cryptography.

My main takeaway: some of the most meaningful improvements target development workflows and tooling rather than framework features alone.

This article provides an overview. I'll cover several topics in greater detail in upcoming posts, with practical examples.

📖 My article : https://codewithfrenchy.com/posts/dotnet-conf-2026/

#CodeWithFrenchy #DotNet #DotNet11 #CSharp #DotNetConf #VisualStudio #GitHubCopilot #EFCore #Aspire #Azure

"2026-11-17-dotnet-conf-2026.png"

---

Version Twitter : 

---

🗄️ Azure SQL Database en local dans VS Code !

L'extension MSSQL v1.48 arrive avec 3 nouveautés en Preview :

• Conteneur Azure SQL sans abonnement
• Déploiement local vers Azure
• Analyse des performances avec Query Store

📖 https://devblogs.microsoft.com/azure-sql/vscode-mssql-november2026/

---

### ASP.NET Core : normaliser une liste de codes avant de la valider

Version Linkedin :

---

🧹 .NET : normaliser vos listes de codes sans masquer les erreurs !
(English version available below)

Je viens de publier un nouvel article sur CodeWithFrenchy !

Dans une API ASP.NET Core, les codes reçus ne respectent pas toujours le format attendu : espaces, minuscules, valeurs nulles ou doublons.

Comment uniformiser ces données sans compromettre leur validation ?

Dans cet article, j'aborde :

• Trim() et ToUpperInvariant() : harmoniser les codes avant leur traitement.
• Nullabilité : protéger les collections et leurs éléments, même avec IReadOnlyList<string>.
• FluentValidation : vérifier les valeurs vides, les longueurs et les doublons.
• Doublons : les détecter après normalisation pour comparer des valeurs cohérentes.
• Contrat API : éviter de supprimer silencieusement les entrées invalides.
• Architecture : normaliser lors du passage du DTO à la commande, puis valider avant l'enregistrement.

Ma recommandation : normalisez les différences de représentation acceptées par votre contrat, mais laissez la validation signaler les données invalides.

📖 Mon article : https://codewithfrenchy.com/posts/normaliser-liste-codes-avant-validation/

------------------------------

🧹 .NET: Normalize code lists without hiding validation errors!

I've just published a new article on CodeWithFrenchy!

In ASP.NET Core APIs, incoming codes don't always match the expected format: whitespace, lowercase values, null entries, or duplicates.

How should you normalize these values while preserving validation?

In this article, I cover:

• Trim() and ToUpperInvariant(): standardize codes before processing.
• Nullability: handle null collections and elements, even with IReadOnlyList<string>.
• FluentValidation: reject empty values, invalid lengths, and duplicates.
• Duplicates: detect them after normalization for consistent comparisons.
• API contracts: avoid silently removing invalid entries.
• Architecture: normalize when mapping DTOs to commands, then validate before persistence.

My recommendation: normalize representation differences allowed by your contract, while keeping validation responsible for rejecting invalid data.

📖 My article : https://codewithfrenchy.com/posts/normaliser-liste-codes-avant-validation/

#CodeWithFrenchy #DotNet #CSharp #ASPNETCore #FluentValidation #CleanCode #API #SoftwareArchitecture

"2026-11-15-normaliser-liste-codes-avant-validation.png"

---

Version Twitter : 

---

🧹 .NET : normaliser vos codes sans masquer les erreurs !

Trim(), ToUpperInvariant(), valeurs nulles et doublons.

Dans mon nouvel article, je présente les bonnes pratiques avec ASP.NET Core et FluentValidation.

📖 https://codewithfrenchy.com/posts/normaliser-liste-codes-avant-validation/

#CodeWithFrenchy

---

### GC.SuppressFinalize dans les tests : quand peut-on l’omettre ?

Version Linkedin :

---

🧹 GC.SuppressFinalize dans vos tests .NET : est-ce vraiment nécessaire ?
(English version available below)

Je viens de publier un nouvel article sur CodeWithFrenchy !

Dans les classes de tests qui implémentent IDisposable, on retrouve régulièrement GC.SuppressFinalize(this) à la fin de Dispose().

Mais cet appel est-il toujours pertinent ?

Dans cet article, j'aborde :

• Dispose() : libérer explicitement les ressources détenues par une classe.
• GC.SuppressFinalize() : comprendre son rôle réel et ses limites.
• sealed : pourquoi une classe scellée sans finaliseur dans sa hiérarchie n'a pas besoin de cet appel.
• xUnit : simplifier le nettoyage des ressources dans les classes de tests.
• Héritage : comprendre les situations où GC.SuppressFinalize() conserve son utilité.
• Analyseurs .NET : distinguer les recommandations CA1816 et CA1063.

Ma recommandation : privilégiez les classes de tests sealed lorsque l'héritage n'est pas prévu.

Si aucun finaliseur n'existe dans leur hiérarchie, conservez simplement le nettoyage des ressources nécessaires dans Dispose().

L'objectif est d'améliorer la lisibilité du code, sans prétendre obtenir un gain de performance.

📖 Mon article : https://codewithfrenchy.com/posts/gc-suppressfinalize-tests-quand/

------------------------------

🧹 GC.SuppressFinalize in .NET tests: do you really need it?

I've just published a new article on CodeWithFrenchy!

In test classes implementing IDisposable, it's common to find GC.SuppressFinalize(this) at the end of Dispose().

But is this call always necessary?

In this article, I cover:

• Dispose(): explicitly release resources owned by a class.
• GC.SuppressFinalize(): understand its actual purpose and limitations.
• sealed: why a sealed class without a finalizer in its inheritance hierarchy doesn't need this call.
• xUnit: simplify resource cleanup in test classes.
• Inheritance: identify when GC.SuppressFinalize() remains relevant.
• .NET analyzers: understand the recommendations behind CA1816 and CA1063.

My recommendation: prefer sealed test classes when inheritance isn't required.

If no finalizer exists in their inheritance hierarchy, keep Dispose() focused on releasing owned resources.

The goal is cleaner, more readable code without claiming unproven performance improvements.

📖 My article : https://codewithfrenchy.com/posts/gc-suppressfinalize-tests-quand/

#CodeWithFrenchy #DotNet #CSharp #UnitTesting #xUnit #GarbageCollection #CleanCode #SoftwareEngineering

"2026-11-15-gc-suppressfinalize-tests-quand.png"

---

Version Twitter : 

---

🧹 GC.SuppressFinalize(this) est-il nécessaire dans vos tests .NET ?

Dans mon nouvel article, j'explique pourquoi cet appel est superflu dans une classe de tests sealed sans finaliseur dans sa hiérarchie.

📖 https://codewithfrenchy.com/posts/gc-suppressfinalize-tests-quand/

#CodeWithFrenchy

---

### EF Core : Any() ou Count > 0 pour vérifier l’existence d’éléments ?

Version Linkedin :

---

⚡ EF Core : Any() ou Count > 0, lequel privilégier ?
(English version available below)

Je viens de publier un nouvel article sur CodeWithFrenchy !

Dans vos requêtes EF Core, vous avez sûrement déjà rencontré ces deux approches pour vérifier l'existence d'éléments.

Mais est-ce réellement une question de performance ?

Dans cet article, j'aborde :

• Any() : exprimer directement une condition d'existence dans une requête LINQ.
• Count > 0 : comprendre sa traduction SQL et les optimisations introduites avec EF Core 9.
• EXISTS vs COUNT : distinguer l'intention du code et le plan d'exécution SQL.
• AnyAsync() : vérifier une existence sans charger inutilement des entités.
• Collections en mémoire : privilégier Count, Length ou IsEmpty selon le type.
• Performance : examiner le SQL avec ToQueryString() et mesurer avant d'affirmer un gain.

Ma recommandation : privilégiez Any() pour les conditions d'existence dans EF Core.

Depuis EF Core 9, certaines expressions Count > 0 sont déjà transformées en EXISTS. Le principal avantage d'Any() demeure alors la lisibilité et la clarté de l'intention.

📖 Mon article : https://codewithfrenchy.com/posts/any-ou-count-ef-core/

------------------------------

⚡ EF Core: Any() or Count > 0, which should you choose?

I've just published a new article on CodeWithFrenchy!

When checking whether related entities exist in EF Core, both approaches are common.

But is one always faster?

In this article, I cover:

• Any(): express existence checks directly in LINQ queries.
• Count > 0: understand SQL translation and optimizations introduced in EF Core 9.
• EXISTS vs COUNT: distinguish code intent from SQL execution plans.
• AnyAsync(): check existence without loading unnecessary entities.
• In-memory collections: prefer Count, Length, or IsEmpty when appropriate.
• Performance: inspect generated SQL with ToQueryString() and benchmark before claiming improvements.

My recommendation: prefer Any() for existence checks in EF Core.

Since EF Core 9, certain Count > 0 expressions are already optimized into EXISTS. In those cases, Any() primarily improves readability and communicates intent.

📖 My article : https://codewithfrenchy.com/posts/any-ou-count-ef-core/

#CodeWithFrenchy #DotNet #EFCore #CSharp #LINQ #SQLServer #Performance #CleanCode

"2026-11-15-any-ou-count-ef-core.png"

---

Version Twitter : 

---

⚡ EF Core : Any() ou Count > 0 ?

Dans mon nouvel article, j'explique pourquoi privilégier Any() pour vérifier l'existence d'éléments, tout en tenant compte des optimisations introduites avec EF Core 9.

📖 https://codewithfrenchy.com/posts/any-ou-count-ef-core/

#CodeWithFrenchy

---

### dotnetup : simplifier la gestion des SDK et des runtimes .NET

Version Linkedin :

---

🛠️ dotnetup : simplifier la gestion des SDK et runtimes .NET !

(English version available below)

Je viens de publier un nouvel article sur CodeWithFrenchy !

Lorsque vous travaillez sur plusieurs projets .NET, maintenir différentes versions du SDK devient rapidement une tâche récurrente.

Avec dotnetup, Microsoft propose un nouvel outil pour faciliter cette gestion.

Dans cet article, j'aborde :

• Installation : gérer plusieurs SDK et runtimes .NET sur Windows, Linux et macOS.
• Versionnement : suivre une branche .NET ou conserver une version précise.
• global.json : installer le SDK attendu par un dépôt et respecter sa politique de version.
• Maintenance : actualiser les installations et nettoyer les composants inutilisés.
• Isolation : tester de nouvelles versions sans perturber les installations existantes.
• DevOps : comprendre les possibilités et les limites actuelles pour les environnements de compilation.

⚠️ dotnetup est encore en préversion publique.

Je recommande de commencer avec un dépôt pilote et le mode d'environnement none afin de préserver les installations .NET existantes.

L'objectif est simple : réduire le temps consacré à la maintenance des environnements de développement et améliorer leur cohérence.

📖 Mon article : https://codewithfrenchy.com/posts/dotnetup/

------------------------------

🛠️ dotnetup: simplifying .NET SDK and runtime management!

I've just published a new article on CodeWithFrenchy!

Working across multiple .NET projects often means maintaining several SDK versions and keeping development environments consistent.

Microsoft introduces dotnetup to simplify this process.

In this article, I cover:

• Installation: manage multiple .NET SDKs and runtimes across Windows, Linux, and macOS.
• Version management: track a .NET release channel or pin an exact version.
• global.json: install the SDK required by a repository and respect its version policy.
• Maintenance: update installations and remove unused components.
• Isolation: evaluate newer SDKs without disrupting existing installations.
• DevOps: understand current capabilities and limitations for build environments.

⚠️ dotnetup is still in public preview.

I recommend starting with a pilot repository and the none environment mode to preserve existing .NET installations.

The goal is straightforward: spend less time maintaining development environments and more time improving applications.

📖 My article : https://codewithfrenchy.com/posts/dotnetup/

#CodeWithFrenchy #DotNet #DotNetUp #CSharp #DevOps #DeveloperExperience #SDK #SoftwareModernization

"2026-11-15-dotnetup.png"

---

Version Twitter : 

---

🛠️ dotnetup : Microsoft simplifie la gestion des SDK et runtimes .NET !

Dans mon nouvel article, je présente cet outil en préversion, son intégration avec global.json et les précautions à prendre avant son adoption.

📖 https://codewithfrenchy.com/posts/dotnetup/

#CodeWithFrenchy

---

### Saga et Transactional Outbox

Version Linkedin :

---

🔄 Saga et Transactional Outbox : comment gérer les échecs dans une architecture distribuée ?
(English version available below)

Je viens de publier un nouvel article sur CodeWithFrenchy !

Lorsqu'une opération traverse plusieurs services, une transaction SQL locale ne garantit plus la cohérence du processus complet.

Une commande enregistrée sans notification, un paiement confirmé dont la réponse se perd ou un message traité deux fois sont des scénarios à anticiper.

Dans cet article, j'aborde :
• Transactional Outbox : enregistrer les modifications métier et les messages dans une même transaction locale.
• Inbox et idempotence : éviter les effets métier répétés lors des redélivraisons.
• Saga : coordonner les étapes, les attentes et les compensations d'un processus distribué.
• Orchestration et chorégraphie : comprendre les compromis entre ces deux approches.
• Résultats incertains : distinguer un timeout d'un échec métier confirmé.
• Exploitation : surveiller les messages bloqués, gérer les reprises et tester les scénarios de panne.

J'aborde également les implications pour EF Core, Azure Service Bus, MassTransit et NServiceBus.

L'objectif : vous aider à choisir les bons mécanismes selon vos invariants métier, sans ajouter inutilement de la complexité à votre architecture.

📖 Mon article : https://codewithfrenchy.com/posts/saga-transaction-outbox/

------------------------------

🔄 Saga and Transactional Outbox: handling failures in distributed architectures!

I've just published a new article on CodeWithFrenchy!

When an operation spans multiple services, a local SQL transaction no longer guarantees consistency across the entire business process.

A saved order without notification, a successful payment with a lost response, or a message processed twice are all scenarios worth addressing.

In this article, I cover:
• Transactional Outbox: persist business changes and outgoing messages in the same local transaction.
• Inbox and idempotency: prevent duplicate business effects during message redelivery.
• Saga: coordinate distributed steps, pending operations, and compensations.
• Orchestration vs. choreography: understand the tradeoffs between both approaches.
• Uncertain outcomes: distinguish timeouts from confirmed business failures.
• Operations: monitor stuck messages, manage recovery, and test failure scenarios.

I also discuss practical considerations for EF Core, Azure Service Bus, MassTransit, and NServiceBus.

The goal: help you select the right mechanisms based on business invariants without introducing unnecessary architectural complexity.

📖 My article : https://codewithfrenchy.com/posts/saga-transaction-outbox/

#CodeWithFrenchy #DotNet #DistributedSystems #Microservices #SagaPattern #TransactionalOutbox #EventDrivenArchitecture #AzureServiceBus #EFCore

"2026-11-15-Saga et Outbox cohérence distribuée.png"

---

Version Twitter : 

---

🔄 Saga et Transactional Outbox : comment garantir la cohérence dans une architecture distribuée ?

Dans mon nouvel article, j'aborde les transactions locales, l'idempotence, les compensations et la gestion des pannes avec .NET.

📖 https://codewithfrenchy.com/posts/saga-transaction-outbox/

#CodeWithFrenchy

---

### GitHub Copilot : du premier prompt aux agents dans un projet .NET

Version Linkedin :

---

🤖 GitHub Copilot : passez du simple prompt aux agents IA dans vos projets .NET !
(English version available below)

Vous travaillez avec GitHub Copilot, mais tirez-vous pleinement profit de ses fonctionnalités ?

Je viens de publier un nouvel article sur CodeWithFrenchy pour vous accompagner, des premières suggestions de code jusqu'aux agents personnalisés et aux intégrations MCP.

Au programme :
• Prompts : fournir le bon contexte, définir les contraintes et les résultats attendus.
• Modes Ask, Plan et Agent : choisir le bon niveau d'assistance selon la tâche.
• Instructions : standardiser les conventions de votre projet avec `copilot-instructions.md`.
• Prompt files et Skills : structurer vos demandes et procédures réutilisables.
• Agents personnalisés : définir des rôles spécialisés avec des outils adaptés.
• MCP : connecter Copilot à des services et ressources externes.
• Sécurité et validation : encadrer les permissions, protéger les secrets et vérifier les changements.

Le tout avec un exemple concret d'API ASP.NET Core, Entity Framework Core et des tests xUnit.

L'objectif est simple : vous aider à intégrer GitHub Copilot dans votre quotidien avec une méthode reproductible, sans perdre le contrôle sur la qualité du code livré.

📖 Mon article : https://codewithfrenchy.com/posts/github-copilot-prompt-aux-agents/

------------------------------

🤖 GitHub Copilot: Go from simple prompts to AI agents in your .NET projects!

Are you working with GitHub Copilot but not taking full advantage of its capabilities?

I've just published a new article on CodeWithFrenchy covering everything from inline code suggestions to custom agents and MCP integrations.

What you'll learn:
• Prompts: provide relevant context, constraints, and acceptance criteria.
• Ask, Plan, and Agent modes: choose the right level of assistance.
• Instructions: standardize project conventions with `copilot-instructions.md`.
• Prompt files and Skills: organize reusable requests and procedures.
• Custom agents: define specialized roles with appropriate tools.
• MCP: connect Copilot to external services and resources.
• Security and validation: manage permissions, protect secrets, and verify changes.

The article follows a practical ASP.NET Core example with Entity Framework Core and xUnit tests.

The goal is to help you integrate GitHub Copilot into your development workflow with a repeatable approach while maintaining control over code quality.

📖 My article : https://codewithfrenchy.com/posts/github-copilot-prompt-aux-agents/

#CodeWithFrenchy #GitHubCopilot #DotNet #CSharp #ASPNETCore #EFCore #AI #AIAgents #AgentSkills #MCP #SoftwareEngineering

"2026-11-04-github-copilot-prompt-aux-agents.png"

---

Version Twitter : 

---

🤖 GitHub Copilot : du prompt aux agents IA !

Apprenez à maîtriser les prompts, instructions, Skills, agents personnalisés et MCP avec des exemples concrets en .NET.

📖 https://codewithfrenchy.com/posts/github-copilot-prompt-aux-agents/

#CodeWithFrenchy #GitHubCopilot

---

### GitHub Copilot : comprendre les jetons pour mieux maîtriser ses coûts

Version Linkedin :

---

💰 GitHub Copilot : comprenez-vous réellement ce qui consomme vos crédits IA ?
(English version available below)

Vous envoyez une seule demande à GitHub Copilot. Pourtant, derrière cette interaction, votre agent effectue parfois des dizaines d'opérations.

Et chacune influence votre consommation de jetons !

Je viens de publier un nouvel article sur CodeWithFrenchy pour mieux comprendre les mécanismes derrière cette consommation et apprendre à maîtriser les coûts sans sacrifier la qualité.

Au programme :
• Jetons, fenêtre de contexte et crédits IA : comprendre leurs différences.
• Cache : comprendre son fonctionnement et son influence sur les coûts.
• Prompts : réduire les recherches inutiles avec des instructions précises.
• Conversations et sous-agents : éviter de transporter du contexte inutile.
• Modèles : choisir selon la difficulté et le coût réel du travail accompli.
• Mesures : suivre la consommation et évaluer la qualité des résultats.

J'accompagne ces explications d'exemples concrets en .NET, avec quelques parallèles avec Claude Code.

Mon objectif : vous aider à obtenir des résultats fiables, avec une consommation plus prévisible.

Car le bon indicateur n'est pas le nombre de jetons consommés, mais le coût d'un travail correctement terminé !

📖 Mon article : https://codewithfrenchy.com/posts/github-copilot-comprendre-jetons/

------------------------------

💰 GitHub Copilot: Do you really understand what's consuming your AI credits?

You send a single request to GitHub Copilot. Behind that interaction, your agent may perform dozens of operations.

And each one contributes to token consumption!

I've just published a new article on CodeWithFrenchy explaining how token consumption works and how to manage costs without compromising code quality.

What you'll learn:
• Tokens, context windows, and AI credits: understand the differences.
• Caching: understand how it works and affects costs.
• Prompts: reduce unnecessary exploration with precise instructions.
• Conversations and subagents: avoid carrying irrelevant context.
• Models: choose based on task difficulty and total completion cost.
• Metrics: monitor consumption and evaluate result quality.

The article includes practical .NET examples and comparisons with Claude Code.

My goal is to help you achieve reliable results with more predictable AI spending.

Because the metric that matters isn't how many tokens you consume. It's the cost of 
completing the task correctly!

📖 My article : https://codewithfrenchy.com/posts/github-copilot-comprendre-jetons/

#CodeWithFrenchy #GitHubCopilot #AI #AIAgents #DotNet #CSharp #ClaudeCode #TokenOptimization #FinOps #SoftwareEngineering


"2026-11-04-github-copilot-comprendre-jetons.png"

---

Version Twitter : 

---

💰 GitHub Copilot : où passent vos crédits IA ?

Jetons, cache, contexte, prompts et choix du modèle : apprenez à maîtriser vos coûts sans sacrifier la qualité.

Des exemples concrets en .NET !

📖 https://codewithfrenchy.com/posts/github-copilot-comprendre-jetons/

#CodeWithFrenchy

---

### .NET 11 : nouveautés, performances et évolution du langage C#

Version Linkedin :

---

🚀 .NET 11 arrive : voici les nouveautés à surveiller !
(English version available below)

Je viens de publier mon nouvel article consacré à .NET 11, dont la sortie est prévue le 10 novembre 2026.

Un tour d'horizon des nouveautés, basé sur la Release Candidate 2, avec des exemples C# et une attention particulière aux applications d'entreprise.

Au programme :
• C# 15 : types union, hiérarchies fermées et nouvelles expressions de collection.
• Runtime : optimisations du JIT et Runtime Async en préversion.
• ASP.NET Core : validation asynchrone et OpenAPI 3.2.
• EF Core 11 : FullJoin, types complexes et optimisation du SQL généré.
• Blazor : virtualisation, formulaires et gestion des circuits.
• SDK : améliorations des tests, de NuGet et des pipelines de livraison.

J'aborde également les performances, les changements incompatibles et les étapes pour préparer une migration.

Un point important : .NET 11 est une version STS, avec deux ans de support prévus. 

L'adoption doit répondre à des besoins concrets, et non à la seule disponibilité des nouveautés.

📖 Mon article : https://codewithfrenchy.com/posts/dotnet11/

---

🚀 .NET 11 is coming: here's what developers should know!

I've just published my latest article covering .NET 11, scheduled for release on November 10, 2026.

A detailed overview based on Release Candidate 2, with practical C# examples and a focus on enterprise applications.

Key highlights:
• C# 15: union types, closed hierarchies, and enhanced collection expressions.
• Runtime: JIT optimizations and Runtime Async in preview.
• ASP.NET Core: asynchronous validation and OpenAPI 3.2.
• EF Core 11: FullJoin, complex types, and SQL generation improvements.
• Blazor: virtualization, forms, and circuit management.
• SDK: improvements to testing, NuGet, and delivery pipelines.

I also cover performance, breaking changes, and practical steps for preparing a migration.

One important consideration: .NET 11 is an STS release with two years of planned support. Adoption should be driven by measurable benefits and project requirements.

📖 My article : https://codewithfrenchy.com/posts/dotnet11/

#CodeWithFrenchy #DotNet11 #CSharp15 #ASPNETCore #EFCore #Blazor #DotNet #SoftwareArchitecture #DevOps

"2026-11-01-Nouveautés et performances de .NET 11.png"

---

Version Twitter : 

---

🚀 .NET 11 arrive le 10 novembre !

Mon nouvel article fait le tour des nouveautés :
• C# 15 : unions et hiérarchies fermées
• Runtime Async et performances
• ASP.NET Core, EF Core 11 et Blazor

https://codewithfrenchy.com/posts/dotnet11/

#CodeWithFrenchy

---

### GitHub Universe 2026 : les agents s’installent dans toute la chaîne de livraison

Version Linkedin :

---

🚀 GitHub Universe 2026 : les agents IA prennent une nouvelle dimension !
(English version available below)

Je viens de publier mon retour sur GitHub Universe 2026, après avoir suivi les deux keynotes et analysé les principales annonces.

Une tendance se confirme : GitHub veut aller bien au-delà de la génération de code. L'objectif est désormais de coordonner plusieurs agents IA à travers toute la chaîne de livraison logicielle.

Voici les annonces qui ont retenu mon attention :
• Copilot Projects : coordination d'agents sur plusieurs dépôts.
• Copilot Fusion : sélection et orchestration des modèles selon la tâche.
• Memory et Dreaming : gestion et amélioration du contexte des agents.
• Copilot Automations : automatisation des tâches récurrentes avec contrôle des coûts.
• Code Review Max : révision approfondie des changements par plusieurs agents.
• Sécurité : nouvelles capacités d'analyse IA et de protection des dépôts.
• GitHub Enterprise : évolution des licences Copilot et de la facturation à la consommation.

Dans mon article, je reviens également sur les limites, les coûts et les implications pour les équipes de développement.

Mon constat : multiplier les agents ne garantit pas une meilleure productivité. La qualité des tests, la gouvernance et la validation humaine demeurent déterminantes.

📖 Mon article : https://codewithfrenchy.com/posts/github-universe-2026/

---

🚀 GitHub Universe 2026: AI agents are entering a new era!

I've just published my recap of GitHub Universe 2026, covering both keynotes and the major announcements.

One trend is clear: GitHub is moving beyond code generation toward coordinating multiple AI agents across the software delivery lifecycle.

Here are the highlights that caught my attention:
• Copilot Projects: coordinate agents across multiple repositories.
• Copilot Fusion: select and orchestrate models based on the task.
• Memory and Dreaming: maintain and improve agent context.
• Copilot Automations: automate recurring tasks with cost controls.
• Code Review Max: deeper code reviews powered by multiple agents.
• Security: new AI-powered scanning and repository protection capabilities.
• GitHub Enterprise: changes to Copilot licensing and consumption-based pricing.

My article also covers the limitations, costs, and practical implications for development teams.

My takeaway: more agents don't automatically mean better productivity. Reliable tests, governance, and human oversight remain essential.

📖 My article : https://codewithfrenchy.com/posts/github-universe-2026/

#CodeWithFrenchy #GitHubUniverse #GitHubCopilot #AI #AgenticAI #DevOps #DevSecOps #SoftwareArchitecture #DevEx

"2026-10-30-github-universe-2026.png"

---

Version Twitter : 

---

🚀 GitHub Universe 2026 : les agents IA transforment le développement logiciel !

Copilot Projects, Fusion, Automations, Memory, sécurité et nouveaux modèles de tarification.

Mon analyse des annonces et de leurs impacts sur les équipes :
https://codewithfrenchy.com/posts/github-universe-2026/

#CodeWithFrenchy

---

## Annonces

### MediatR : IMediator ou ISender dans un contrôleur ASP.NET Core ?

Version Linkedin :

---

🧠 MediatR : IMediator ou ISender ? Une petite crampe au cerveau qui mène à une meilleure pratique !
(English version available below)

En fin de journée, alors que je travaillais sur un contrôleur ASP.NET Core, j'ai eu un doute : quelle interface MediatR devrais-je injecter ?

En consultant un contrôleur existant, je tombe sur IMediator. Pourtant, celui-ci appelle uniquement Send().

Pourquoi ne pas privilégier ISender ?

J'en ai profité pour rédiger un article sur le sujet.

Les points à retenir :

• ISender : pour envoyer des commandes et des requêtes avec Send().
• IPublisher : pour publier des notifications avec Publish().
• IMediator : pour accéder aux deux capacités.
• SOLID : privilégiez une interface qui expose uniquement les responsabilités nécessaires.
• Pipeline : avec la configuration standard de MediatR, remplacer IMediator par ISender conserve les handlers et les comportements existants.

Le gain n'est pas une amélioration de performance, mais une dépendance plus précise et une intention plus claire.

Et surtout, une leçon qui dépasse MediatR : ne reprenez pas automatiquement le code existant sans vérifier s'il correspond réellement à votre besoin.

Comme quoi, même avec un cerveau à 3 % de batterie, une petite revue de code improvisée réserve parfois de bonnes surprises ! 😅

📖 Mon article : https://codewithfrenchy.com/posts/mediatr-isender-ou-imediator/

------------------------------

🧠 MediatR: IMediator or ISender? A small brain freeze that led to a better practice!

At the end of a long day, while working on an ASP.NET Core controller, I had a moment of doubt: which MediatR interface should I inject?

I checked an existing controller and found IMediator. But it was only calling Send().

Why not use ISender instead?

That small observation inspired my latest blog post.

Key takeaways:

• ISender: send commands and queries through Send().
• IPublisher: publish notifications through Publish().
• IMediator: expose both capabilities.
• SOLID: depend only on the capabilities your class actually needs.
• Pipeline: with standard MediatR registration, switching from IMediator to ISender preserves existing handlers and pipeline behaviors.

The benefit isn't performance. It's a more precise dependency and clearer intent.

And there's a broader lesson here: don't blindly copy existing code without checking whether it fits your actual requirements.

Apparently, even a brain running at 3% battery can still catch something during an unexpected code review! 😅

📖 Original article : https://codewithfrenchy.com/posts/mediatr-isender-ou-imediator/

#CodeWithFrenchy #DotNet #ASPNetCore #MediatR #CSharp #SOLID #CleanCode #SoftwareArchitecture #CodeReview #DevEx

"2026-10-26-mediatr-isender-ou-imediator.png"

---

Version Twitter : 

---

🧠 MediatR : IMediator ou ISender ?

Une dépendance plus précise, conforme à SOLID, sans changer le pipeline MediatR standard.

📖 Article original : https://codewithfrenchy.com/posts/mediatr-isender-ou-imediator/

#CodeWithFrenchy

---

### Coreutils pour Windows

Version Linkedin :

---

🪟 Coreutils pour Windows : retrouvez vos commandes Unix directement dans votre terminal !
(English version available below)

Vous développez avec .NET sous Windows, mais vous travaillez aussi avec des conteneurs Linux ou des pipelines CI/CD ?

Dans mon nouvel article sur CodeWithFrenchy, je présente Coreutils pour Windows, un projet maintenu par Microsoft et basé sur des outils réimplémentés en Rust.

L'objectif : retrouver vos commandes Unix familières sans passer systématiquement par WSL.

Au programme :

• Installation de Coreutils avec WinGet.
• Gestion des conflits entre les commandes Unix et les alias PowerShell.
• Consultation des journaux applicatifs avec tail.
• Recherche dans les journaux avec grep.
• Vérification de l'intégrité des artefacts avec sha256sum.
• Comparaison des usages de Coreutils, PowerShell et WSL.

Je partage également quelques précautions pour garder des scripts fiables et reproductibles, particulièrement dans les environnements automatisés.

À mon avis, Coreutils représente un excellent complément à PowerShell pour les développeurs .NET travaillant sur plusieurs systèmes d'exploitation.

📖 Mon nouvel article : https://codewithfrenchy.com/posts/introduction-coreutils/

------------------------------

🪟 Coreutils for Windows: Bring familiar Unix commands directly to your terminal!

Developing .NET applications on Windows while also working with Linux containers or CI/CD pipelines?

In my latest CodeWithFrenchy article, I introduce Coreutils for Windows, a Microsoft-maintained project built on utilities reimplemented in Rust.

The goal: access familiar Unix commands without always relying on WSL.

What you'll learn:

• Install Coreutils using WinGet.
• Handle conflicts between Unix commands and PowerShell aliases.
• Inspect application logs with tail.
• Search logs using grep.
• Verify artifact integrity with sha256sum.
• Understand when to choose Coreutils, PowerShell, or WSL.

I also cover practical considerations for keeping scripts reliable and reproducible, especially in automated environments.

I believe Coreutils is an excellent addition to PowerShell for .NET developers working across multiple operating systems.

📖 My latest article : https://codewithfrenchy.com/posts/introduction-coreutils/

#CodeWithFrenchy #DotNet #Windows #Linux #Coreutils #Rust #PowerShell #WSL #DevEx #CLI #DevOps


"2026-10-21-introduction-coreutils.png"

---

Version Twitter : 

---

🪟 Coreutils débarque sur Windows !

Retrouvez vos commandes Unix favorites directement dans votre terminal : grep, tail, ls et sha256sum.

Dans mon nouvel article, je présente leur installation et des exemples concrets pour .NET.

📖 https://codewithfrenchy.com/posts/introduction-coreutils/

#CodeWithFrenchy

---

### .NET 11 : nouveautés, performances et évolution du langage C#

Version Linkedin :

---

🚀 .NET 11 arrive bientôt, voici les nouveautés qui retiennent mon attention !
(English version available below)

À quelques jours de la sortie prévue de .NET 11, j'ai préparé mon tour d'horizon des nouveautés pour le backend, les API, les données et Blazor.

Et C# 15 occupe une bonne partie de l'article.

Parmi les sujets abordés :

• Les types union pour mieux représenter les résultats métier.
• Les hiérarchies fermées pour encadrer les états et le pattern matching.
• Runtime Async et l'évolution de l'exécution de async/await.
• La validation asynchrone avec DataAnnotations et les Minimal APIs.
• OpenAPI 3.2 et la méthode HTTP QUERY.
• FullJoin et les nouveautés de System.Text.Json.
• Les améliorations d'EF Core 11 et du SQL généré.
• Les nouveautés Blazor autour des formulaires, de la virtualisation et des circuits.
• Les performances du runtime, avec plusieurs travaux analysés par Stephen Toub.
• Les points à vérifier avant de migrer une application vers .NET 11.

Mon objectif n'était pas de dresser une simple liste. J'ai voulu regarder où ces nouveautés apportent une valeur concrète dans nos applications et où leur adoption mérite davantage de réflexion.

📖 Article original : https://codewithfrenchy.com/posts/dotnet11

------------------------------

🚀 .NET 11 is coming soon, here are the features that caught my attention!

With the .NET 11 release approaching, I've prepared my overview of what's new for backend development, APIs, data, and Blazor.

And C# 15 gets a significant part of the article.

Topics include:

• Union types for expressing business results.
• Closed hierarchies for states and pattern matching.
• Runtime Async and the evolution of async/await execution.
• Async validation with DataAnnotations and Minimal APIs.
• OpenAPI 3.2 and the HTTP QUERY method.
• FullJoin and System.Text.Json improvements.
• EF Core 11 and generated SQL improvements.
• Blazor updates for forms, virtualization, and circuits.
• Runtime performance improvements, including work analyzed by Stephen Toub.
• What to validate before migrating an application to .NET 11.

My goal wasn't to provide another feature checklist. I wanted to look at where these changes bring concrete value to our applications and where adoption deserves more consideration.

📖 Original article : https://codewithfrenchy.com/posts/dotnet11

#CodeWithFrenchy #DotNet #DotNet11 #CSharp #CSharp15 #AspNetCore #EFCore #Blazor #OpenAPI #DevEx

"2026-11-02-Nouveautés et performances de .NET 11.png"

---

Version Twitter : 

---

🚀 .NET 11 arrive bientôt!

C# 15, types union, hiérarchies fermées, Runtime Async, validation asynchrone, EF Core 11, Blazor, OpenAPI 3.2 et performances.

J'ai regroupé les nouveautés qui m'intéressent le plus 👇

https://codewithfrenchy.com/posts/dotnet11

#CodeWithFrenchy #DotNet #DotNet11

---

### HTTP QUERY : avons-nous enfin une meilleure option que POST pour nos recherches complexes?

Version Linkedin :

---

🔎 HTTP QUERY : avons-nous enfin une meilleure option que POST pour nos recherches complexes?
(English version available below)

Une recherche commence souvent avec quelques paramètres dans une URL. Puis les filtres s'accumulent, les critères se combinent et l'équipe finit avec un POST /search contenant un objet JSON.

Le problème? POST ne communique pas clairement qu'il s'agit d'une opération de lecture.

La méthode HTTP QUERY répond précisément à ce besoin : transmettre des critères structurés dans le corps tout en déclarant une opération sûre et idempotente.

Dans mon nouvel article, je regarde :

• La différence entre GET, POST et QUERY pour une recherche.
• Ce que la RFC 10008 définit réellement.
• La prise en charge de QUERY dans OpenAPI avec ASP.NET Core 11.
• Un exemple avec une Minimal API.
• Les implications pour le cache, notamment lorsque le corps fait partie de la requête.
• Les validations nécessaires avec les passerelles, WAF, CORS, clients générés et outils d'observabilité.
• Une stratégie pour introduire QUERY sans retirer immédiatement vos endpoints POST existants.

Je ne remplacerais pas GET pour une recherche simple. Pour une recherche avancée avec des critères structurés, QUERY offre par contre un contrat HTTP beaucoup plus expressif.

📖 Article original : https://codewithfrenchy.com/posts/verb-query

------------------------------

🔎 HTTP QUERY: do we finally have a better option than POST for complex searches?

A search often starts with a few URL parameters. Then filters grow, criteria get combined, and the team eventually ends up with a POST /search endpoint carrying a JSON object.

The problem? POST doesn't clearly communicate that the operation is read-only.

The HTTP QUERY method addresses this exact need: sending structured criteria in the request body while declaring a safe and idempotent operation.

In my new article, I cover:

• The differences between GET, POST, and QUERY for searches.
• What RFC 10008 actually defines.
• QUERY support in OpenAPI with ASP.NET Core 11.
• A Minimal API example.
• Caching implications when the request body matters.
• What to validate across gateways, WAFs, CORS, generated clients, and observability tools.
• A migration approach that keeps existing POST endpoints available when needed.

I wouldn't replace GET for simple searches. For advanced searches with structured criteria, QUERY offers a much more expressive HTTP contract.

📖 Original article : https://codewithfrenchy.com/posts/verb-query

#CodeWithFrenchy #HTTP #DotNet #AspNetCore #OpenAPI #API #REST #WebAPI

"2026-10-19-HTTP QUERY recherches complexes.png"

---

Version Twitter : 

---

🔎 HTTP QUERY : une alternative à POST pour nos recherches complexes?

Une méthode sûre et idempotente avec un corps structuré, maintenant reconnue dans OpenAPI avec ASP.NET Core 11.

Je fais le point 👇

https://codewithfrenchy.com/posts/verb-query

#CodeWithFrenchy #HTTP #DotNet

---

### WSLc : une alternative à Docker Desktop pour les entreprises?

Version Linkedin :

---

🐧 WSLc : une alternative à Docker Desktop pour les entreprises?
(English version available below)

Depuis le 29 septembre, WSL containers est disponible généralement. Microsoft offre maintenant une voie intégrée à Windows pour construire et exécuter des conteneurs Linux avec WSL.

Est-ce suffisant pour remplacer Docker Desktop en entreprise?

Dans mon nouvel article, je regarde la question sous l'angle du quotidien des équipes :

• Les scénarios déjà couverts par WSLc.
• Les intégrations avec Aspire et VS Code Dev Containers.
• Les contrôles Intune et Microsoft Defender for Endpoint.
• Les impacts sur les licences et le coût total.
• Les limites actuelles, notamment l'absence de Compose.
• Les vérifications à faire avant de migrer une équipe.
• L'API Microsoft.WSL.Containers pour piloter des conteneurs depuis une application Windows.

Ma conclusion : WSLc mérite maintenant un pilote sérieux. Pour certains projets, surtout avec Aspire, il couvre déjà une partie intéressante des besoins. Pour une équipe fortement dépendante de Docker Compose ou de l'écosystème Docker Desktop, la comparaison demande encore du travail.

Le bon critère n'est pas uniquement le prix de la licence. Il faut mesurer l'expérience développeur, la compatibilité et le coût réel du changement.

📖 Article original : https://codewithfrenchy.com/posts/wslc

------------------------------

🐧 WSLc: an alternative to Docker Desktop for enterprises?

WSL containers has been generally available since September 29. Microsoft now provides a Windows-integrated path to build and run Linux containers through WSL.

Is that enough to replace Docker Desktop in an enterprise?

In my new article, I look at the question from the team's day-to-day perspective:

• Scenarios already covered by WSLc.
• Integrations with Aspire and VS Code Dev Containers.
• Intune and Microsoft Defender for Endpoint controls.
• Licensing and total cost considerations.
• Current limitations, including the lack of Compose support.
• What teams should validate before migrating.
• The Microsoft.WSL.Containers API for controlling containers from Windows applications.

My conclusion: WSLc now deserves a serious pilot. For some projects, especially with Aspire, it already covers an interesting part of the workflow. For teams heavily dependent on Docker Compose or the Docker Desktop ecosystem, more validation is still required.

License cost shouldn't be the only decision factor. Developer experience, compatibility, and the actual cost of migration matter too.

📖 Original article : https://codewithfrenchy.com/posts/wslc

#CodeWithFrenchy #WSL #WSLc #Containers #Docker #DockerDesktop #Aspire #DevEx #DotNet #Windows

"2026-10-05-WSLc une alternative à Docker Desktop.png"

---

Version Twitter : 

---

🐧 WSLc peut-il remplacer Docker Desktop en entreprise?

Depuis sa disponibilité générale, la réponse devient plus intéressante.

Aspire, Dev Containers, Intune, Defender, coûts, limites de Compose... je fais le point 👇

https://codewithfrenchy.com/posts/wslc

#CodeWithFrenchy #WSL #WSLc

---

### Toute dette technique ne mérite pas d'être corrigée maintenant

Version Linkedin :

---

🧭 Toute dette technique ne mérite pas d'être corrigée maintenant
(English version available below)

Je viens de publier un nouvel article sur un sujet qui revient souvent dans les équipes : comment prioriser la dette technique lorsque le budget, le temps et la capacité sont limités?

Dire qu'un module est « mal conçu » aide rarement à obtenir du temps pour le corriger.

Il faut plutôt rendre les conséquences visibles :
• Quel problème la dette provoque-t-elle?
• À quelle fréquence l'équipe le subit-elle?
• Quel est l'effort nécessaire pour la corriger?
• Une échéance impose-t-elle d'agir bientôt?
• Quel niveau d'incertitude entoure l'estimation?
• Quel risque accepte-t-on en reportant le travail?

Dans l'article, je propose une approche simple basée sur l'impact, l'effort, les échéances et l'incertitude.

J'aborde aussi la capacité réservée à la dette, les investigations courtes lorsque l'effort est flou, la place de la dette dans le backlog et l'importance de mesurer le résultat après la correction.

Reporter une dette demeure parfois la bonne décision. L'important est de savoir pourquoi elle attend et quand la décision sera réévaluée.

📖 Article original : https://codewithfrenchy.com/posts/priorisation-dette-technique/

---

🧭 Not every piece of technical debt needs to be fixed now

I just published a new article about a recurring challenge for engineering teams: how do you prioritize technical debt when budget, time, and capacity are limited?

Saying that a module is "poorly designed" rarely helps secure time to fix it.

Instead, make the consequences visible:
• What problem does the debt cause?
• How often does the team experience it?
• How much effort is required to address it?
• Is there a deadline that requires action soon?
• How much uncertainty surrounds the estimate?
• What risk are we accepting by delaying the work?

In the article, I propose a simple approach based on impact, effort, deadlines, and uncertainty.

I also cover reserved capacity for technical debt, short investigations when effort is unclear, making debt visible in the backlog, and measuring whether the work actually reduced the original problem.

Deferring technical debt is sometimes the right decision. What matters is knowing why it can wait and when that decision will be reviewed again.

📖 Original article : https://codewithfrenchy.com/posts/priorisation-dette-technique/

#CodeWithFrenchy #TechnicalDebt #SoftwareArchitecture #SoftwareEngineering #DevEx #TechLeadership

---

### Polly devient-il payant ? Comprendre l’OSMF et ses impacts pour les équipes .NET

Version Linkedin :

---

💰 Polly devient-il payant ? La réponse est plus nuancée qu'un simple oui
(English version available below)

C'est mon premier article depuis mon retour de vacances, et je voulais revenir sur un changement qui mérite selon moi plus qu'un simple « Polly devient payant ».

À compter du 16 novembre 2026, Polly adoptera l'Open Source Maintenance Fee, ou OSMF.
Pour les organisations concernées, le montant annoncé est de 20 $ US par mois, une seule fois par organisation.

Mais le code de Polly reste open source sous licence BSD.

Dans cet article, j'analyse surtout ce que ce changement signifie concrètement pour les équipes .NET :
• Quand le Maintenance Fee s'applique
• La différence entre dépendance directe et transitive
• Le cas de Microsoft.Extensions.Http.Resilience, qui repose lui-même sur Polly
• Pourquoi migrer pour économiser 240 $ US par année est rarement une bonne décision
• Les alternatives selon vos besoins de résilience
• Les zones grises qui doivent encore être clarifiées
• L'impact sur Dependabot, Renovate, les SBOM et la gouvernance des dépendances

À mon avis, le sujet le plus important n'est pas le prix.

Une dépendance sait conserver une licence open source tout en faisant évoluer son modèle économique et les conditions entourant ses releases maintenues.

Nos décisions d'architecture doivent maintenant tenir compte de cette réalité.

📖 Article original : https://codewithfrenchy.com/posts/polly-devient-payant/

---

💰 Is Polly becoming paid? The answer is more nuanced than a simple yes

This is my first article since returning from vacation, and I wanted to cover a change that deserves more than a simple "Polly is becoming paid."

Starting November 16, 2026, Polly will adopt the Open Source Maintenance Fee, or OSMF.
For organizations that meet the criteria, the announced fee is $20 USD per month, once per organization.

But Polly's source code remains open source under its BSD license.

In this article, I focus on what this change actually means for .NET teams:
• When the Maintenance Fee applies
• The difference between direct and transitive dependencies
• The case of Microsoft.Extensions.Http.Resilience, which itself relies on Polly
• Why migrating to save $240 USD per year is rarely a good decision
• Alternatives based on your resilience requirements
• Grey areas that still need clarification
• The impact on Dependabot, Renovate, SBOMs, and dependency governance

In my view, the most important topic isn't the price.

A dependency can keep an open source license while changing its economic model and the conditions surrounding its maintained releases.

Our architecture decisions now need to account for that reality.

📖 Original article : https://codewithfrenchy.com/posts/polly-devient-payant/

#CodeWithFrenchy #DotNet #CSharp #Polly #OpenSource #OSMF #SoftwareArchitecture #DevEx

---

Version Twitter : 

---

💰 Polly devient-il payant?

À partir du 16 novembre, Polly adoptera l’OSMF. Certaines organisations devront contribuer 20 $ US/mois.

Mais Polly reste open source.

Le vrai enjeu selon moi? La gouvernance de nos dépendances .NET.

Mon analyse 👇

---

### Domaines de valeurs vs Données de référence - Comprendre la différence

Version Linkedin :

---

🧭 Domaine de valeurs ou données de référence ?
(English version available below)

Deux notions proches, mais pas interchangeables.

À retenir :
• Le domaine de valeurs définit les valeurs permises.
• Les données de référence portent les valeurs concrètes.
• En microservices, cette distinction aide à clarifier l'ownership.
• Cache, réplication et événements aident à limiter les appels interservices.

Bien faire la différence évite du couplage inutile et améliore la cohérence des données.

📖 Article original : https://codewithfrenchy.com/posts/domaines-valeur-vs-donnees-references/

---

🧭 Value domains or reference data?

Two related concepts, but not the same thing.

Key takeaways:
• A value domain defines allowed values.
• Reference data carries the concrete values.
• In microservices, this distinction clarifies ownership.
• Cache, replication, and events help reduce inter-service calls.

Getting this right helps reduce coupling and improves data consistency.

📖 Original article : https://codewithfrenchy.com/posts/domaines-valeur-vs-donnees-references/

#CodeWithFrenchy #DotNet #Architecture #Microservices #DataGovernance #ReferenceData #SoftwareArchitecture

---

Version Twitter : 

---

🧭 Domaine de valeurs vs données de référence

Souvent confondues 👇

• Domaine de valeurs = valeurs permises
• Données de référence = valeurs concrètes
• Impact sur le couplage
• Mieux les distinguer améliore la cohérence.📖 

https://codewithfrenchy.com/posts/domaines-valeur-vs-donnees-references/

#CodeWithFrenchy

---

### Empêcher l’inlining en .NET - l’attribut MethodImplOptions.NoInlining expliqué

Version Linkedin :

---

🧩 Empêcher l'inlining en .NET, un détail qui change le diagnostic
(English version below)

L'attribut [MethodImpl(MethodImplOptions.NoInlining)] mérite d'être mieux connu.

Ce qu'il faut retenir :
• il force le JIT à conserver l'appel de méthode
• il aide à garder une stack trace plus lisible en Release
• il facilite le profilage et l'instrumentation
• il est utile quand votre logique dépend de la pile d'appels

Ce n'est pas un réflexe à appliquer partout.
Il y a un coût potentiel sur les performances.
Il faut le réserver aux cas où l'observabilité ou la justesse du comportement passent avant l'optimisation.

📖 Article original : https://codewithfrenchy.com/posts/attribut-noinlining

---

🧩 Preventing inlining in .NET, a small detail that improves diagnostics

[MethodImpl(MethodImplOptions.NoInlining)] is worth knowing.

Key takeaways:
• it forces the JIT to keep the method call
• it helps preserve clearer stack traces in Release
• it improves profiling and instrumentation visibility
• it is useful when your logic depends on the call stack

This is not something to apply everywhere.
There is a potential performance cost.
It should stay focused on cases where observability or correctness matters more than optimization.

📖 Original article : https://codewithfrenchy.com/posts/attribut-noinlining

#dotnet #csharp #performance #observability #profiling #JIT #CodeWithFrenchy

---

Version Twitter : 

---

🧩 Empêcher l’inlining en .NET

NoInlining garde vos méthodes visibles en stack trace et en profiling.
À réserver aux cas où diagnostic > performance.
📖 : https://codewithfrenchy.com/posts/attribut-noinlining

#dotnet #csharp #performance #observability #profiling #JIT #CodeWithFrenchy

---

### Pourquoi le versionnement d'API n'est pas toujours indispensable

Version Linkedin :

---

🧩 Le versionnement d'API n'est pas toujours indispensable
(English version below)

Vous ajoutez /v1 par réflexe dans vos nouvelles APIs ?

Dans bien des cas, ce n'est pas le bon point de départ.

Quand vous contrôlez les consommateurs, versionner dès le départ ajoute souvent plus de gestion que de valeur.

À retenir :
• Le versionnement simplifie certains changements, mais ajoute du code, du support et de la coordination
• Pour des APIs internes, il est souvent préférable de faire évoluer le contrat sans casser les consommateurs
• Ajouter des champs optionnels, conserver temporairement les anciennes conventions et planifier les transitions reste souvent plus simple
• Le versionnement devient surtout nécessaire pour les APIs publiques, les partenaires externes et les applications mobiles

Avant d'introduire une v1, il vaut mieux se demander si le contexte l'exige vraiment.

📖 Article original : https://codewithfrenchy.com/posts/2026-04-06-pourquoi-versionnement-api

---

🧩 API versioning is not always necessary

Do you add /v1 by default to every new API?

In many cases, that should not be the starting point.

When you control the consumers, versioning from day one often adds more overhead than value.

Key takeaways:
• Versioning helps with some changes, but it also adds maintenance, support, and coordination costs
• For internal APIs, evolving the contract without breaking consumers is often the better path
• Adding optional fields, keeping old conventions temporarily, and planning transitions can be simpler
• Versioning becomes much more important for public APIs, external partners, and mobile apps

Before introducing v1, it is worth checking whether the context truly requires it.

📖 Original article : https://codewithfrenchy.com/posts/2026-04-06-pourquoi-versionnement-api

#API #Architecture #Microservices #DotNet #SoftwareEngineering #CodeWithFrenchy

"2026-04-06-pourquoi-versionnement-api.png"

---

Version Twitter : 

---

🧩 Versionner vos APIs par défaut ? Pas toujours utile.

En interne, évoluez sans casser :
• champs optionnels
• compatibilité

📖 https://codewithfrenchy.com/posts/2026-04-06-pourquoi-versionnement-api

#API #DotNet #CodeWithFrenchy

---

### Comprendre et utiliser l'attribut StringSyntaxAttribute en .NET

Version Linkedin :

---

💡 Donnez du sens à vos chaînes en C# avec StringSyntaxAttribute
(English version below)

On manipule tous des chaînes pour du JSON, des regex ou des URLs.

Le problème, c'est que le compilateur ne comprend pas leur contenu.

Résultat, erreurs détectées trop tard, souvent à l'exécution.

Avec StringSyntaxAttribute, vous changez ça.

Ce que vous gagnez :
• Validation directe dans l'IDE
• Coloration syntaxique dans les chaînes
• IntelliSense adapté au format
• Moins d'erreurs en production

Exemples concrets :
• Regex invalides détectées avant exécution
• JSON mal formé signalé dans Visual Studio
• Formats de date guidés automatiquement

C'est simple à mettre en place :
• Ajoutez l'attribut sur vos paramètres ou propriétés
• Indiquez le type attendu, Regex, Json, Uri, etc.
• L'IDE fait le reste

Un petit ajout, mais un impact direct sur la qualité et la lisibilité de vos APIs.

📖 Article complet : https://codewithfrenchy.com/posts/stringsyntaxattribute-dotnet/

---

💡 Give meaning to your strings in C# with StringSyntaxAttribute

We all use strings for JSON, regex, or URLs.

The issue is the compiler treats them as plain text.

Errors often show up too late.

StringSyntaxAttribute fixes that.

What you get:
• Validation directly in the IDE
• Syntax highlighting inside strings
• Context-aware IntelliSense
• Fewer runtime errors

Concrete examples:
• Invalid regex caught early
• Broken JSON flagged instantly
• Date formats guided as you type

Easy to adopt:
• Add the attribute to parameters or properties
• Specify the expected syntax, Regex, Json, Uri, etc.
• Let the IDE assist you

Small change, strong impact on code quality and API clarity.

📖 Full article: https://codewithfrenchy.com/posts/stringsyntaxattribute-dotnet/

#dotnet #csharp #developerexperience #visualstudio #softwareengineering #CodeWithFrenchy


"2026-03-23-StringSyntaxAttribute.png"

---

Version Twitter : 

---

💡 Et si vos strings n’étaient plus “juste du texte” en C# ?

Avec StringSyntaxAttribute :

• Validation IDE
• IntelliSense contextuel
• Erreurs détectées plus tôt

Regex, JSON, URI compris par vos outils.

📖 https://codewithfrenchy.com/posts/stringsyntaxattribute-dotnet/

#dotnet #csharp #devex #CodeWithFrenchy

---

###  Services d'arrière-plan en .NET - comparatif des approches

Version Linkedin :

---

🚀 Services d'arrière-plan en .NET : quelle approche choisir ?
(English version available below)

Dans beaucoup d'applications .NET, on finit par devoir exécuter des tâches en arrière-plan.
Nettoyer une base de données. Envoyer des emails différés. Traiter une file d'attente.

Mais une question revient toujours : quelle approche choisir ?

Dans mon dernier article, je propose un comparatif concret entre les principales options de l'écosystème .NET :

Points à retenir :

• Worker Service
Idéal pour un service indépendant qui tourne en continu.

• BackgroundService (Hosted Service)
Simple et intégré dans une API ASP.NET Core pour des tâches liées à l'application.

• Quartz.NET
Très puissant pour les planifications complexes avec CRON et triggers avancés.

• Hangfire
Solution clé en main avec persistance des jobs et dashboard de monitoring.

Je partage aussi quelques réflexions importantes :
• Quand rester 100 % natif .NET
• Quand un outil tiers devient justifié
• Comment éviter de sur-complexifier l'architecture

📖 Article original :
https://codewithfrenchy.com/posts/comparatif-services-arriere-plan

---

🚀 Background services in .NET: which approach should you choose?

Many .NET applications eventually need background processing.

Cleaning databases. Sending delayed emails. Processing queues.

And the same question always comes up: what is the right tool?

In my latest article, I walk through a practical comparison of the main options in the .NET ecosystem.

Key takeaways:

• Worker Service
Best for standalone long-running background processes.

• BackgroundService (Hosted Service)
Simple approach integrated directly into an ASP.NET Core application.

• Quartz.NET
Powerful scheduling engine with CRON expressions and advanced triggers.

• Hangfire
Easy background jobs with persistence and built-in monitoring dashboard.

The article also explores:
• When staying native to .NET is enough
• When third-party tools make sense
• How to avoid over-engineering background processing

📖 Original article :
https://codewithfrenchy.com/posts/comparatif-services-arriere-plan

#dotnet #softwarearchitecture #backend #cloudarchitecture #CodeWithFrenchy

"2026-03-09-comparatif services arrière plan.png"

---

Version Twitter : 

---

🚀 Tâches d'arrière-plan en .NET : quelle approche choisir ?

Worker Service, BackgroundService, Quartz.NET ou Hangfire ?

Je compare les approches et leurs cas d'usage.

📖 https://codewithfrenchy.com/posts/comparatif-services-arriere-plan

#dotnet #CodeWithFrenchy

---

### Surfer sur la vague de l'IA en développement logiciel - comment garder une longueur d'avance

Version Linkedin :

---

🌊 Surfer sur la vague de l’IA en développement logiciel
(English version available below)

L’IA transforme déjà notre quotidien en développement logiciel. 97 % des développeurs disent utiliser des assistants IA. Les gains mesurés atteignent +55 % sur certaines tâches.

Dans cet article, je partage une vision pragmatique pour garder une longueur d’avance.

Ce que vous devez retenir :
• Le développeur n’est pas remplacé, il devient orchestrateur et relecteur stratégique
• Le prompt engineering devient une compétence clé
• QA, analystes, architectes et DevOps voient aussi leur rôle évoluer
• L’IA exige gouvernance, sécurité et mesure d’impact
• L’adoption doit être progressive, pilotée par des cas d’usage concrets

L’IA n’est pas un gadget. C’est un levier stratégique.

À vous de choisir si vous la subissez… ou si vous surfez dessus.

📖 Article complet : https://codewithfrenchy.com/posts/surfer-vague-ia/

---

🌊 Riding the AI Wave in Software Development

AI is already reshaping our daily work in software engineering. 97% of developers report using AI assistants. Productivity gains can reach +55% on certain coding tasks.

In this article, I share a practical perspective on how to stay ahead.

Key takeaways:
• Developers are not replaced, they become orchestrators and strategic reviewers
• Prompt engineering is now a core skill
• QA, analysts, architects, and DevOps roles are evolving
• AI requires governance, security, and measurable impact
• Adoption must be iterative and use-case driven

AI is not a trend. It’s a strategic shift.

The real question is simple: will you ride the wave or let it pass?

📖 Full article: https://codewithfrenchy.com/posts/surfer-vague-ia/

#AI #SoftwareEngineering #GenAI #DevOps #Architecture #TechLeadership #CodeWithFrenchy

"2026-02-23-surfer-vague-ia.png"

---

Version Twitter : 

---

🌊 L’IA change déjà notre façon de développer.

97 % des devs utilisent des assistants IA.
Jusqu’à +55 % de gain sur certaines tâches.

Adopter oui. Mais intelligemment.

📖 https://codewithfrenchy.com/posts/surfer-vague-ia/

#AI #SoftwareEngineering #GenAI #DevOps #CodeWithFrenchy

---

### GitHub Copilot en milieu organisationnel - un accélérateur de productivité… et un révélateur de maturité

Version Linkedin :

---

🚀 GitHub Copilot en milieu organisationnel
(English version available below)

GitHub Copilot promet des gains rapides.
En réalité, il agit comme un amplificateur.

Copilot accélère la productivité. Il révèle aussi, sans filtre, la maturité technique des équipes.

Points à retenir :
• Des gains mesurables, pas automatiques
• Une qualité améliorée seulement si les conventions sont claires
• Un impact direct sur les délais de livraison
• Un risque réel de dette technique invisible
• Un rôle central du DevEx et des Copilot instructions
• Une revue de code encore plus indispensable qu’avant

Copilot ne remplace ni l’architecture, ni l’analyse, ni le jugement.
Il rend simplement vos forces et vos faiblesses plus visibles. Plus vite.

📖 Article complet :
https://codewithfrenchy.com/posts/github-copilot/

---

🚀 GitHub Copilot in organizations

GitHub Copilot promises fast productivity gains.
In practice, it works as an amplifier.

Copilot speeds up delivery. It also exposes the technical maturity of teams.

Key takeaways:
• Measurable gains, not guaranteed
• Code quality improves only with clear standards
• Faster delivery cycles with the right discipline
• Hidden technical debt is a real risk
• Copilot instructions strengthen DevEx
• Code reviews matter more than ever

Copilot does not replace architecture or judgment.
It reveals how ready your organization truly is.

📖 Full article:
https://codewithfrenchy.com/posts/github-copilot/

#CodeWithFrenchy #GitHubCopilot #DevEx #AI #SoftwareEngineering #DotNet #EnterpriseIT

"2026-02-09-GitHub Copilot en milieu organisationnel.png"

---

Version Twitter : 

---

🚀 GitHub Copilot en entreprise

Copilot n’est pas magique.
Il accélère l’existant.
Équipe mature : productivité ↑
Équipe fragile : failles visibles👉

---

### Optimiser la performance des logs dans un projet .NET

Version Linkedin :

---

🚀 Optimiser la performance des logs dans .NET
(An English version is available below)

J’ai publié un nouvel article sur mon blog CodeWithFrenchy !

La journalisation influence directement la performance de vos services .NET.
Les appels classiques à ILogger<T> entraînent des allocations, du boxing et du travail inutile pour le GC.

Dans cet article, je vous partage :
• Pourquoi LogInformation et LogError coûtent cher en CPU et en mémoire
• Comment LoggerMessage.Define supprime les allocations
• Comment le source generator LoggerMessageAttribute simplifie le pattern
• Des benchmarks montrant des gains de x4 à x10
• Comment forcer l’adoption avec la règle CA1848 dans .editorconfig

📖 Article original : [https://codewithfrenchy.com/posts/optimisation-performances-logs/](https://codewithfrenchy.com/posts/optimisation-performances-logs/)

---

🚀 Optimizing logging performance in .NET

I just published a new article on my CodeWithFrenchy blog !

Logging has a direct impact on .NET service performance.
Classic ILogger<T> calls introduce allocations, boxing, and unnecessary GC pressure.

In this article, I cover:
• Why LogInformation and LogError are expensive
• How LoggerMessage.Define removes allocations
• How the LoggerMessageAttribute source generator simplifies adoption
• Benchmarks showing 4x to 10x performance gains
• How to enforce best practices with the CA1848 analyzer

📖 Original article : https://codewithfrenchy.com/posts/optimisation-performances-logs/

#CodeWithFrenchy #DotNet #DotNetPerformance #Logging #GC #BenchmarkDotNet #DevEx

"2026-01-26-Optimiser la performance des logs.png"

---

Version Twitter : 

---

🚀 Nouvel article .NET sur mon blog.

Les logs avec ILogger<T> coûtent cher.
LoggerMessage = zéro allocation, jusqu’à x10 plus rapide.

👉 https://codewithfrenchy.com/posts/optimisation-performances-logs/

#DotNet #Logging #CodeWithFrenchy

---

### Retour d'expérience post-livraison - bonnes pratiques et améliorations

Version Linkedin :

---

🚀 Retour d’expérience post-livraison. Bonnes pratiques concrètes pour la suite
(English version available below)

Une livraison ne se termine pas au déploiement en production.
La phase post-livraison conditionne la qualité des prochaines itérations.

Dans cet article, je partage un retour d’expérience structuré, basé sur des situations réelles, pour transformer une release en levier de progression collective.

Points clés à retenir :
• Prioriser les actions après la mise en production, avant de repartir sur de nouvelles fonctionnalités
• Planifier un vrai temps de stabilisation, support et dette technique
• Renforcer les pipelines DevOps après coup, en tirant les leçons du déploiement
• Consolider les tests, la performance et l’observabilité
• Ajuster la Definition of Done et les modes de collaboration
• Structurer une documentation technique efficace en contexte multi-produit
• Faire du wiki un actif vivant, partagé et maintenu par les équipes

📖 Article original : https://codewithfrenchy.com/posts/retour-experience-post-livraison/

---

🚀 Post-delivery feedback. Practical best practices for what comes next

A release does not end at production deployment.
The post-delivery phase directly impacts the quality of future work.

In this article, I share a structured experience report based on real situations, focused on turning each release into a collective improvement opportunity.

Key takeaways :
• Prioritize post-production actions before starting new features
• Plan a real stabilization and maintenance phase
• Improve DevOps pipelines based on deployment feedback
• Strengthen tests, performance, and observability
• Revisit the Definition of Done and team collaboration
• Organize technical documentation in a multi-product context
• Treat the wiki as a shared, living knowledge base

📖 Original article : https://codewithfrenchy.com/posts/retour-experience-post-livraison/

#CodeWithFrenchy #DevOps #CI_CD #DX #IaC #Observability #SoftwareArchitecture #ContinuousImprovement

"2026-01-12-retour expérience post-livraison.png"

---

Version Twitter : 

---

Retour d’expérience post-livraison 🚀
Une release ne s’arrête pas au déploiement.
Le post-livraison sert à stabiliser, améliorer pipelines, qualité et documentation.
Chaque livraison prépare la suivante.
https://codewithfrenchy.com/posts/retour-experience-post-livraison/
#CodeWithFrenchy #DevOps #SoftwareArchitecture

---

### Plan de formation - .NET Framework vers .NET moderne

Version Linkedin :

---

🚀 Plan de formation : de .NET Framework à .NET moderne
(An English version is available below)

Passer de .NET Framework à .NET moderne demande une vision claire et structurée.
Cet article propose un plan de formation progressif, pensé pour les développeurs et architectes.

Vous y trouverez :
• Les différences clés entre .NET Framework et .NET moderne
• Les versions .NET, leurs cycles LTS et STS
• Les outils et pratiques actuels
• Un parcours cohérent de .NET 6 à .NET 10

📖 Article original : https://codewithfrenchy.com/posts/plan-formation-dotnet/

---

🚀 Training plan: from .NET Framework to modern .NET

Moving from .NET Framework to modern .NET requires a clear and structured approach.
This article presents a step-by-step training plan designed for developers and architects.

You will learn:
• Key differences between .NET Framework and modern .NET
• .NET versions and LTS vs STS support cycles
• Current tools and practices
• A consistent learning path from .NET 6 to .NET 10

📖 Original article: https://codewithfrenchy.com/posts/plan-formation-dotnet/

#DotNet #CSharp #SoftwareArchitecture #DeveloperTraining #ModernDotNet #LTS #STS #CodeWithFrenchy

"2025-12-15-Plan de formation DotNet.png"

---

Version Twitter : 

---

🚀 De .NET Framework à .NET moderne
Un plan de formation clair pour structurer votre montée en compétences, de .NET 6 à .NET 10.
👉 https://codewithfrenchy.com/posts/plan-formation-dotnet/

#DotNet #CSharp #ModernDotNet #DeveloperTraining #CodeWithFrenchy

---

### Azure DevOps vs GitHub - convergence en cours et perspectives

Version Linkedin :

---

🚦 Azure DevOps vs GitHub. Convergence en cours, pas un duel
(An English version is available below)

Azure DevOps ou GitHub. La question revient souvent dans les équipes et chez les clients.

Microsoft ne force pas un choix. Il organise une convergence.

Dans cet article, je partage une lecture de cette cohabitation et de son évolution réelle.

Ce que vous devez retenir :
• Azure DevOps reste fort sur la planification, la gouvernance et les processus agiles
• GitHub concentre l’innovation autour du code, du CI et de l’IA
• Le scénario hybride est officiel et encouragé
• Les licences et les outils de migration abaissent les barrières
• L’Agentic DevOps accélère le recentrage sur GitHub

📖 Article original : https://codewithfrenchy.com/posts/azure-devops-vs-github/

---

🚦 Azure DevOps vs GitHub. Convergence, not a fight

Should you move to GitHub and leave Azure DevOps behind?
That question comes up again and again.

Microsoft is not forcing a switch. It is building convergence.

In this article, I share a pragmatic view based on real projects and enterprise usage.

Key takeaways :
• Azure DevOps remains strong for planning and governance
• GitHub leads for code, CI, security, and AI
• Hybrid setups are officially supported
• Licensing and migration tools reduce friction
• Agentic DevOps pushes innovation toward GitHub

📖 Original article : https://codewithfrenchy.com/posts/azure-devops-vs-github/

#DevOps #GitHub #AzureDevOps #SoftwareArchitecture #CI #CD #DevSecOps #CodeWithFrenchy

"2025-12-01-AzureDevOpsConvergenceGitHub.png"

---

Version Twitter : 

---

🚦 Azure DevOps vs GitHub
Convergence en cours

GitHub pour le code et l’IA.
Azure DevOps pour la planification.
Le modèle hybride est officiel.

👉 https://codewithfrenchy.com/posts/azure-devops-vs-github/

#DevOps #GitHub #AzureDevOps #CodeWithFrenchy

---

### Fréquenter les mises en production - pourquoi livrer souvent change la donne

Version Linkedin :

---

🚀 Fréquenter les mises en production, pourquoi livrer souvent change la donne
(English version available below)

Livrer une ou deux fois par année rassure.
Livrer souvent transforme votre manière de travailler.

Dans cet article, je reviens sur un paradoxe courant.
Les équipes agiles parlent de feedback rapide, mais accumulent encore de gros lots avant la production.

📌 Points à retenir :
• Des livraisons fréquentes réduisent les risques techniques
• Les incidents coûtent moins cher et se corrigent plus vite
• Les pipelines CI/CD améliorent la qualité et la stabilité
• Le feedback utilisateur arrive plus tôt
• Les équipes gagnent en autonomie et en fluidité
• Le ROI et la satisfaction client augmentent

📖 Article original : https://codewithfrenchy.com/posts/pourquoi-livrer-souvent/

Livrer souvent, ce n’est pas une contrainte.
C’est un levier d’apprentissage, de qualité et de performance.

--

🚀 Ship more often, why frequent releases change everything

Shipping once or twice a year feels safe.
Shipping often changes how teams build software.

This article tackles a common agile paradox.
Teams want fast feedback, yet still rely on large release cycles.

📌 Key takeaways:
• Frequent releases reduce technical risk
• Failures are easier to detect and fix
• CI/CD pipelines improve code quality
• User feedback arrives faster
• Teams gain ownership and autonomy
• ROI and customer satisfaction improve

📖 Original article: https://codewithfrenchy.com/posts/pourquoi-livrer-souvent/

Shipping often is not pressure.
It is a strategy for learning, quality, and business value.

#DevOps #CIcd #Agile #SoftwareDelivery #ContinuousDelivery #EngineeringCulture #CodeWithFrenchy

"2025-11-17-Pourquoi livrer souvent.png"

---

Version Twitter : 

---

🚀 Pourquoi livrer souvent change la donne

Livrer souvent réduit les risques et accélère le feedback.
Les petites mises en production font la différence.

👉 https://codewithfrenchy.com/posts/pourquoi-livrer-souvent/

#DevOps #CIcd #Agile #CodeWithFrenchy

---

### Essais automatisés d’architecture dans un projet .NET

Version Linkedin :

---

🧱 Sécuriser l’architecture de vos projets .NET par des tests automatisés
(English version available below)

Votre architecture évolue. Votre base de code grandit. Les règles s’effritent.

Dans les projets .NET structurés, les conventions d’architecture finissent souvent par dériver. Les revues de code n’y suffisent plus.

Dans cet article, je montre comment transformer vos règles d’architecture en tests automatisés exécutés à chaque build.

Vous y trouverez :
• Pourquoi les tests d’architecture apportent un réel garde-fou
• Comment éviter les dépendances illégitimes entre couches
• Une comparaison claire entre NetArchTest et ArchUnitNET
• Des exemples concrets avec Clean Architecture
• Une checklist de règles à valider dans vos projets .NET

📖 Article original : https://codewithfrenchy.com/posts/essais-architecture-automatises-dotnet/

---

🧱 Enforcing .NET architecture with automated tests

As a codebase grows, architecture rules slowly drift. Reviews help, but they do not scale.

In this article, I show how to turn architecture decisions into automated tests that run on every build.

What you will learn:
• Why architecture tests act as long-term safety rails
• How to prevent illegal dependencies between layers
• A clear comparison between NetArchTest and ArchUnitNET
• Practical examples with Clean Architecture
• A concrete checklist of rules to validate in .NET projects

📖 Original article: https://codewithfrenchy.com/posts/essais-architecture-automatises-dotnet/

#DotNet #SoftwareArchitecture #CleanArchitecture #AutomatedTesting #DevQuality #CI #CodeQuality #ArchTests #CodeWithFrenchy

"2025-11-03-Essais automatises architecture.png"

---

Version Twitter : 

---

🧱 Tests d’architecture en .NET

Des règles claires. Des tests automatiques.
👉 https://codewithfrenchy.com/posts/essais-architecture-automatises-dotnet/

#DotNet #CleanArchitecture #Testing #CodeQuality #CodeWithFrenchy

---

### Concevoir et maintenir des applications microservices performantes en .NET

Version Linkedin :

---

🚀 Concevoir des applications .NET performantes, dès le départ
(English version available below)

La performance ne se corrige pas à la fin.
Elle se pense à la conception, se valide au développement et se surveille en production.

Dans cet article, je partage une approche concrète pour concevoir et maintenir des applications microservices .NET performantes sur la durée.

Vous y trouverez notamment :
• L’intégration de l’observabilité dès les premières décisions d’architecture
• Les choix structurants pour la scalabilité et le découplage
• Les bonnes pratiques .NET côté code, données et asynchronisme
• L’amélioration continue via la mesure, le profiling et la réduction de la dette
• L’automatisation pour la résilience, l’autoscaling et la performance en production

📖 Article original :
https://codewithfrenchy.com/posts/concevoir-maintenir-application-performante-dotnet/

---

🚀 Designing high-performance .NET applications, from day one

Performance is not something you fix at the end.
It is designed early, reinforced during development, and monitored in production.

This article shares a practical approach to building and maintaining high-performance .NET microservices over time.

Key takeaways:
• Observability embedded from the architecture phase
• Scalability and service boundary decisions that matter
• .NET performance practices for code, data access, and async flows
• Continuous improvement through measurement and profiling
• Automation for resilience, autoscaling, and production stability

📖 Original article:
https://codewithfrenchy.com/posts/concevoir-maintenir-application-performante-dotnet/

#DotNet #Microservices #PerformanceEngineering #CloudArchitecture #Observability #DevOps #SRE #IaC #CodeWithFrenchy

"2025-10-25-Microservice performant.png"

---

Version Twitter : 

---

🚀 Performance .NET dès le départ

La performance se conçoit, se mesure et se maintient.
Microservices, observabilité, async 👇
https://codewithfrenchy.com/posts/concevoir-maintenir-application-performante-dotnet/

#DotNet #Performance #Microservices #CodeWithFrenchy

---

### .NET 10 - Nouveautés, Performances et Support Prolongé

Version Linkedin :

---

🚀 .NET 10 arrive. Performances, nouveautés et support LTS
(English version available below)

.NET 10 marque une étape importante pour l’écosystème .NET.
Cette version LTS combine gains de performance, évolutions du langage et améliorations du framework.

Ce que vous devez retenir :
• Support LTS jusqu’en 2028, avec un nouvel alignement STS à 24 mois
• Améliorations de performance partout, JIT, GC, LINQ, threading, sans modifier votre code
• JSON Patch natif avec System.Text.Json
• Observabilité enrichie dans ASP.NET Core et Blazor
• Support des passkeys pour une authentification sans mot de passe
• Mode script C# pour exécuter un simple fichier .cs
• C# 14 avec extension members, field, tri numérique des chaînes
• ASP.NET Core 14, OpenAPI 3.1, SSE, gRPC amélioré
• EF Core 10 avec filtres globaux nommés et Left Join en LINQ

📖 Article complet : https://codewithfrenchy.com/posts/dotnet10/

---

🚀 .NET 10 is coming. Performance, features, and long-term support

.NET 10 is a major milestone for the .NET ecosystem.
This LTS release focuses on performance, productivity, and long-term stability.

Key takeaways :
• LTS support until 2028, STS now aligned to 24 months
• Runtime performance gains across JIT, GC, LINQ, and threading
• Native JSON Patch with System.Text.Json
• Improved observability in ASP.NET Core and Blazor
• Passkeys support for passwordless authentication
• C# script mode to run a single .cs file
• C# 14 with extension members, field keyword, numeric string sorting
• ASP.NET Core 14, OpenAPI 3.1, SSE, improved gRPC
• EF Core 10 with named global filters and Left Join support

📖 Full article : https://codewithfrenchy.com/posts/dotnet10/

#DotNet #DotNet10 #CSharp #ASPNetCore #EFCore #Performance #LTS #DeveloperExperience #CodeWithFrenchy

"2025-10-06-Dotnet10.png"

---

Version Twitter : 

---

🚀 .NET 10 arrive (LTS)

Performances en hausse, C# 14, JSON Patch natif, passkeys, EF Core 10.
Une version LTS solide jusqu’en 2028.

👉 https://codewithfrenchy.com/posts/dotnet10/

#DotNet #DotNet10 #CSharp #LTS #Performance #CodeWithFrenchy

---

### Les design patterns - les bons Legos pour vos applications .NET

Version Linkedin :

---

🧱 Les design patterns, les bons Legos pour vos applications .NET
(English version available below)

Les design patterns ne sont pas des concepts théoriques réservés aux livres.
Ce sont des briques concrètes pour structurer votre code métier en .NET.

Dans cet article, vous voyez comment assembler les bons patterns au bon moment pour gagner en lisibilité, testabilité et maintenabilité.

Vous repartez avec :
• Des exemples concrets en C# orientés applications de gestion
• Des cas d’usage clairs, quand les appliquer et quand les éviter
• Une intégration pratique avec ASP.NET Core et l’IoC container
• Singleton, Factory, Strategy, Decorator, Middleware, Mediator, Builder

📖 Article original : https://codewithfrenchy.com/posts/utilisation-design-patterns/

---

🧱 Design patterns, the right Lego blocks for your .NET applications

Design patterns are not academic theory.
They are practical building blocks for structuring real .NET business code.

This article shows how to apply the right pattern at the right time to improve readability, testability, and long-term maintenance.

You will learn:
• Concrete C# examples focused on business applications
• Clear guidance on when to apply or avoid each pattern
• Practical integration with ASP.NET Core and dependency injection
• Singleton, Factory, Strategy, Decorator, Middleware, Mediator, Builder

📖 Original article : https://codewithfrenchy.com/posts/utilisation-design-patterns/

#DotNet #SoftwareArchitecture #DesignPatterns #CleanCode #DependencyInjection #BackendDevelopment #CodeQuality #CodeWithFrenchy


"2025-09-22-design patterns.png"

---

Version Twitter : 

---

🧱 Design patterns en .NET

Les bons patterns au bon moment.
Des exemples concrets pour structurer, tester et faire évoluer vos applications .NET sans sur-architecture.

👉 https://codewithfrenchy.com/posts/utilisation-design-patterns/

#DotNet #DesignPatterns #SoftwareArchitecture #CleanCode #CodeWithFrenchy

---

### Faut-il vraiment adopter une architecture microservices

Version Linkedin :

---

🚧 Faut-il vraiment adopter une architecture microservices ?
(English version available below)

Microservices ou monolithe. Le débat revient à chaque projet.
La réponse ne tient ni dans un buzzword ni dans un framework.

Dans cet article, je propose une démarche concrète pour décider, sans dogme, en fonction de votre contexte réel en .NET.

Points à retenir :
• Comparaison claire monolithe vs microservices, avec exemples concrets
• 6 étapes pour décider rationnellement, projet, équipe, charge, déploiement, outillage, coûts
• Retours d’expérience terrain, Netflix, Amazon, Prime Video
• Cas où les microservices aident vraiment
• Cas où ils compliquent inutilement la vie

📖 Article original :
https://codewithfrenchy.com/posts/quand-utiliser-architecture-microservices/

---

🚧 Do you really need a microservices architecture?

Microservices vs monolith is a recurring debate.
The right answer depends on context, not trends.

This article provides a practical decision framework for .NET projects.

Key takeaways :
• Clear monolith vs microservices comparison with concrete examples
• A 6-step method to make an informed decision
• Real-world feedback from Netflix, Amazon, Prime Video
• When microservices bring value
• When they introduce unnecessary complexity

📖 Original article :
https://codewithfrenchy.com/posts/quand-utiliser-architecture-microservices/

#Microservices #SoftwareArchitecture #DotNet #DevOps #Scalability #SystemDesign #CodeWithFrenchy

"2025-09-08-Faut il vraiment une architecture microservice.png"

---

Version Twitter : 

---

🚧 Microservices ou monolithe en .NET ?

Pas une mode. Un choix d’architecture.
6 questions concrètes pour décider sans dogme.

👉 https://codewithfrenchy.com/posts/quand-utiliser-architecture-microservices/

#SoftwareArchitecture #Microservices #DotNet #DevOps #CodeWithFrenchy

---

### Architecture Vertical Slice dans l’écosystème .NET

Version Linkedin :

---

🏗️ Architecture Vertical Slice en .NET, pour garder vos features au même endroit
(English version available below)

Vous en avez assez de naviguer entre Controllers, Services, Repositories pour une seule fonctionnalité ?
L’approche Vertical Slice propose l’inverse. Vous regroupez tout par cas d’usage, de bout en bout.

Points à retenir :
• Un dossier par fonctionnalité, pas par couche technique
• Chaque slice porte son Command ou Query et son Handler
• CQRS s’intègre naturellement, souvent avec MediatR
• Ça aide la lecture, les tests, et le travail en parallèle
• À surveiller : duplication, cohérence entre slices, orchestration multi-slices

📖 Article original : https://codewithfrenchy.com/posts/vertical-slice-architecture/

---

🏗️ Vertical Slice Architecture in .NET, keep every feature in one place

Tired of jumping across Controllers, Services, Repositories for a single feature?
Vertical Slice flips the structure. You group everything by use case, end to end.

Key takeaways:
• One folder per feature, not per technical layer
• Each slice owns its Command or Query and its Handler
• CQRS fits naturally, often with MediatR
• Better readability, easier testing, smoother parallel work
• Watch-outs: duplication, consistency across slices, multi-slice orchestration

📖 Original article : https://codewithfrenchy.com/posts/vertical-slice-architecture/

#DotNet #SoftwareArchitecture #CQRS #MediatR #CleanArchitecture #Microservices #DevEx #Testing #CodeWithFrenchy

"2025-06-29-Vertical Slice.png"

---

Version Twitter : 

---

🏗️ Vertical Slice Architecture in .NET

Organize code by feature, not by layers.
One use case, one slice, end to end.
Clearer code, easier tests, faster teams.

https://codewithfrenchy.com/posts/vertical-slice-architecture/

#DotNet #SoftwareArchitecture #CQRS #MediatR #DevEx #CodeWithFrenchy

---

### Changements de licences dans l’écosystème .NET – quelles implications ?

Version Linkedin :

---

🔐 Changements de licences dans l’écosystème .NET
(English version available below)

Plusieurs bibliothèques clés de l’écosystème .NET changent de modèle de licence.
Redis, FluentAssertions, AutoMapper, MediatR, MassTransit.
Ces décisions ont des impacts directs sur vos projets et votre gouvernance technique.

Points à retenir :
• Des outils historiques deviennent commerciaux ou évoluent vers des licences plus restrictives.
• La conformité légale devient un enjeu réel, pas théorique.
• Les coûts logiciels doivent désormais être anticipés dès la conception.
• La dépendance aux bibliothèques tierces mérite une stratégie claire.

📖 Article original : https://codewithfrenchy.com/posts/changements-licences-ecosysteme-dotnet/

Ce tour d’horizon propose des faits, des exemples concrets et des pistes de réflexion pour développeurs et architectes .NET.

--

🔐 License changes in the .NET ecosystem

Several key .NET libraries are changing their licensing model.
Redis, FluentAssertions, AutoMapper, MediatR, MassTransit.
These shifts have real consequences for architecture and governance.

Key takeaways:
• Popular tools are moving to commercial or restrictive licenses.
• License compliance becomes a concrete responsibility.
• Software costs must be planned early.
• Third-party dependency strategy matters more than ever.

📖 Original article: https://codewithfrenchy.com/posts/changements-licences-ecosysteme-dotnet/

#CodeWithFrenchy #DotNet #OSS #OpenSource #SoftwareArchitecture #DevGovernance #Licensing #IaC

"2025-06-15-Changement de licence ecosystème dotnet fluentassertion.png"

---

Version Twitter : 

---

🔐 Licences .NET : ce qui change
Redis, FluentAssertions, MassTransit… des libs clés changent de licence.
Impact légal, technique et budgétaire à anticiper.

https://codewithfrenchy.com/posts/changements-licences-ecosysteme-dotnet/

#CodeWithFrenchy #DotNet #OpenSource #Licensing #SoftwareArchitecture

---

### Valider les courriels - pourquoi une regex ne suffit plus

Version Linkedin :

---

🔍 Valider les courriels en 2025. Pourquoi une regex ne suffit plus
(English version available below)

Valider une adresse courriel avec une regex donne un faux sentiment de sécurité.
Le format ne garantit ni l’existence, ni la délivrabilité.

Dans cet article, je partage une approche pragmatique, alignée avec Angular, .NET et FluentValidation.

À retenir :
• Les regex ne couvrent jamais tous les cas valides définis par les RFC
• Une validation trop stricte rejette des courriels valides
• Une validation trop large accepte des adresses inutilisables
• La syntaxe ne dit rien sur l’existence réelle de la boîte
• Les frameworks modernes assouplissent volontairement la validation

Le workflow recommandé :
• Validation syntaxique légère côté front et back
• Vérification réelle via un service externe
• Décision métier basée sur un statut fiable

📖 Article original : https://codewithfrenchy.com/posts/validation-courriel/

---

🔍 Email validation in 2025. Why regex is no longer enough

A regex checks the shape, not reality.
Format does not guarantee existence or deliverability.

This article explains a modern, pragmatic workflow aligned with Angular and .NET.

Key takeaways:
• Regex never covers all RFC-valid addresses
• Strict patterns reject valid emails
• Loose patterns accept unusable ones
• Syntax does not prove mailbox existence
• Modern frameworks keep validation intentionally minimal

Recommended workflow:
• Lightweight syntax checks on client and server
• Real existence validation via external services
• Business rules driven by reliable results

📖 Original article: https://codewithfrenchy.com/posts/validation-courriel/

#EmailValidation #DotNet #Angular #FluentValidation #SoftwareArchitecture #DeveloperExperience #CodeWithFrenchy

"2025-06-02-validation courriel.png"

---

Version Twitter : 

---

📧 Valider un courriel en 2025
Pourquoi une regex ne suffit plus.
Format ≠ existence
Regex = faux sentiment de sécurité
Validation moderne = format léger + service externe

👉 https://codewithfrenchy.com/posts/validation-courriel/
#DotNet #EmailValidation #SoftwareArchitecture #DevPractices #CodeWithFrenchy

---

### GUID vs ID auto-incrémenté - dilemme et solutions en environnement .NET distribué

Version Linkedin :

---

GUID vs ID auto-incrémenté, le vrai dilemme en .NET distribué 🧩
(English version available below)

Dans un système distribué, le choix des identifiants a un impact direct sur la scalabilité, les tests et la sécurité.

Dans cet article, je partage un retour d’expérience sur :
• Les limites des IDs auto-incrémentés en environnement distribué
• Les apports concrets des GUID dans les microservices et la réplication
• Les nouveautés .NET 9 avec les GUID version 7, ordonnables et plus efficaces côté index
• Les compromis techniques à discuter avec les DBAs
• L’impact sur la sécurité des routes HTTP exposées

📖 Article original : https://codewithfrenchy.com/posts/guid-versus-id/

---

GUID vs auto-increment ID, a real dilemma in distributed .NET systems 🧩

In distributed architectures, identifier choices directly affect scalability, testing, and security.

In this article, I share real-world feedback on:
• Why auto-increment IDs struggle in distributed systems
• Where GUIDs shine for microservices and replication
• What .NET 9 brings with chronologically ordered GUID v7
• How to balance trade-offs with DBAs
• Why GUIDs help reduce IDOR risks on HTTP endpoints

📖 Original article : https://codewithfrenchy.com/posts/guid-versus-id/

#DotNet #EFCore #DistributedSystems #Architecture #SoftwareDesign #Security #OWASP #CodeWithFrenchy

"2025-05-19-guid versus id.png"

---

Version Twitter : 

---

GUID vs ID auto-incrémenté en .NET 🔑

GUID v7, microservices, index SQL et sécurité des routes HTTP.
Un choix d’architecture qui change la donne en distribué.

https://codewithfrenchy.com/posts/guid-versus-id/

#DotNet #EFCore #DistributedSystems #Architecture #CodeWithFrenchy

---

### Interrupteurs de fonctionnalité

Version Linkedin :

---

🚦 Interrupteurs de fonctionnalité en .NET
(English version available below)

Activer une fonctionnalité sans redéployer.
Tester en production sans risque inutile.
Livrer plus souvent sans tout exposer.

Dans cet article, je présente une approche concrète des interrupteurs de fonctionnalité dans l’écosystème .NET, avec Microsoft.FeatureManagement.

Points à retenir :
• Découpler le déploiement de l’activation fonctionnelle
• Activer une fonctionnalité par configuration, sans redémarrage
• Cibler des utilisateurs, des environnements ou des scénarios précis
• Centraliser les flags avec Azure App Configuration
• Éviter l’accumulation de flags obsolètes grâce à des pratiques simples

📖 Article original : https://codewithfrenchy.com/posts/interrupteur-fonctionnalite/

---

🚦 Feature flags in .NET

Ship code without activating it.
Test in production with control.
Reduce deployment risk.

This article walks through feature flags in .NET using Microsoft.FeatureManagement, with practical examples and clear guidelines.

Key takeaways:
• Separate deployment from feature activation
• Enable features through configuration only
• Target users or environments precisely
• Centralize flags with Azure App Configuration
• Keep code clean by removing obsolete flags

📖 Original article : https://codewithfrenchy.com/posts/interrupteur-fonctionnalite/

#FeatureFlags #DotNet #DevOps #CloudNative #IaC #Azure #CodeWithFrenchy

"2025-04-21-Feature Flags.png"

---

Version Twitter : 

---

🚦 Interrupteurs de fonctionnalité en .NET
Activer une fonctionnalité sans redéployer. Tester en production avec contrôle.

👉 https://codewithfrenchy.com/posts/interrupteur-fonctionnalite/

#FeatureFlags #DotNet #DevOps #CodeWithFrenchy

---

### Introduction à K6

Version Linkedin :

---

🚦 Introduction à k6. Tester la performance avant la production
(English version available below)

Les tests de charge ne sont pas réservés aux grandes plateformes.
Ils servent à valider la fiabilité, la stabilité et la tenue sous charge de vos API et microservices.

Dans cet article, je vous présente k6, un outil open source de test de performance pensé pour les développeurs et les équipes DevOps.

Ce que vous allez y trouver :
• Pourquoi k6 se démarque face aux outils historiques
• Les principaux types de tests de charge et leurs objectifs :
• Montée en charge
• Stress
• Endurance
• Pics de trafic
• Un exemple concret de test sur une API REST
• La lecture et l’interprétation des métriques clés
• Comment adapter vos tests selon le risque et le ROI

📖 Article original : https://codewithfrenchy.com/posts/introduction-k6/

k6 s’intègre facilement dans vos pipelines CI et s’appuie sur JavaScript.
Un bon point de départ pour intégrer la performance dès le développement.

---

🚦 Introduction to k6. Test performance before production

Performance testing is not only for large-scale systems.
It helps validate reliability, stability, and scalability of APIs and microservices.

In this article, I introduce k6, an open-source load testing tool built for developers and DevOps teams.

What you will learn:
• Why k6 fits modern development workflows
• Key load testing types and when to apply them
• Ramp-up, stress, soak, and spike tests
• A simple REST API load test example
• How to read and analyze k6 metrics
• How to align testing effort with risk and ROI

📖 Original article : https://codewithfrenchy.com/posts/introduction-k6/

k6 integrates easily into CI pipelines and relies on JavaScript.
A solid entry point to shift performance testing left.

"2025-04-14-introduction k6.png"

---

Version Twitter : 

---

🚦 Introduction à k6
Tester la performance de vos API avant la prod, avec un outil open source, scriptable en JavaScript et prêt pour la CI.

👉 https://codewithfrenchy.com/posts/introduction-k6/

#CodeWithFrenchy #k6 #LoadTesting #Performance #DevOps

---

### Amélioration des performances en utilisant JsonSerializerOptions en singleton

Version Linkedin :

---

🚀 Améliorez les performances JSON en .NET avec un simple singleton
(English version available below)

La sérialisation JSON cache parfois des coûts évitables.
Recréer JsonSerializerOptions à chaque appel génère des allocations inutiles et ralentit vos APIs.

Dans cet article, je montre l’impact réel d’un JsonSerializerOptions en singleton, chiffres à l’appui avec BenchmarkDotNet.

À retenir :
• Jusqu’à 4x plus rapide sur une itération
• Plus de 50 % d’allocations mémoire en moins
• Une bonne pratique directement recommandée par l’analyseur CA1869
• Simple à appliquer avec JsonSerializerOptions.Web

📖 Article original : https://codewithfrenchy.com/posts/performances-jsonserializeroptions-singleton/

---

🚀 Boost JSON performance in .NET with a simple singleton

JSON serialization can hide avoidable costs.
Recreating JsonSerializerOptions on every call increases allocations and slows down your APIs.

This article shows the real impact of using a singleton JsonSerializerOptions, backed by BenchmarkDotNet results.

Key takeaways :
• Up to 4x faster for a single iteration
• Over 50 % less memory allocation
• A best practice recommended by the CA1869 analyzer
• Easy to apply with JsonSerializerOptions.Web

📖 Original article : https://codewithfrenchy.com/posts/performances-jsonserializeroptions-singleton/

#DotNet #Performance #SystemTextJson #BenchmarkDotNet #Json #MemoryOptimization #CodeWithFrenchy

"2025-03-20-jsonserializeroptions singleton.png"

---

Version Twitter : 

---

🚀 JsonSerializerOptions en singleton

4x plus rapide.
50 % moins d’allocations.

👉 https://codewithfrenchy.com/posts/performances-jsonserializeroptions-singleton/

#DotNet #Performance #SystemTextJson #CodeWithFrenchy

---

### Veille technologique - Pourquoi et comment rester à jour

Version Linkedin :

---

🧠 Veille technologique. Pourquoi et comment rester à jour
(English version available below)

La veille technologique ne se limite pas à lire des articles.
Elle soutient vos décisions et votre progression professionnelle.

Pourquoi investir du temps dans votre veille :
• Vous suivez l’évolution rapide du cloud, de l’IA et du développement logiciel
• Vous anticipez les tendances avant les autres
• Vous choisissez les bons outils avec recul
• Vous améliorez vos pratiques et votre productivité
• Vous réduisez les risques liés aux mauvais choix technologiques

Comment structurer une veille efficace :
• Suivre des sources fiables et spécialisées
• Participer à des conférences et meetups
• Tester par vous-même avec des PoC
• Échanger avec la communauté
• Automatiser la collecte d’information

📖 Article original : https://codewithfrenchy.com/posts/veille-technologique/

---

🧠 Tech watch. Why and how to stay up to date

Technology evolves fast. Staying current requires structure and discipline.

Why tech watch matters :
• Keep up with fast-moving ecosystems
• Anticipate trends instead of reacting
• Make informed technology choices
• Improve quality and productivity
• Lower the risk of poor investments

How to build an effective tech watch :
• Follow trusted sources
• Attend conferences and meetups
• Experiment with PoC
• Engage with the community
• Automate information tracking

📖 Original article : https://codewithfrenchy.com/posts/veille-technologique/

#TechWatch #SoftwareEngineering #DotNet #CloudComputing #DevPractices #ContinuousLearning #CodeWithFrenchy

"2025-02-26-Veille technologique.png"

---

Version Twitter : 

---

🧠 Veille technologique. Rester à jour sans s’éparpiller

La veille ne se résume pas à lire des articles.
Elle aide à anticiper, décider et améliorer ses pratiques techniques.

👉 https://codewithfrenchy.com/posts/veille-technologique/

#TechWatch #DotNet #Cloud #DevLife #ContinuousLearning #CodeWithFrenchy

---

### Mon parcours et conseils pour la relève

Version Linkedin :

---

🚀 Mon parcours en TI et conseils pour la relève
(An English version is available below)

Participer à des initiatives comme JeunesExplo me tient à cœur. Transmettre, démystifier les métiers des TI et montrer qu’il existe plusieurs chemins vers une carrière en informatique.

Dans cet article, je partage :
• Mon parcours, du cégep à architecte logiciel
• Mon rôle au quotidien et mes outils
• Les opportunités concrètes dans les TI
• Des conseils pratiques pour la relève :

📖 Article original : https://codewithfrenchy.com/posts/parcours-conseils-releve/

---

🚀 My journey in IT and advice for the next generation

Sharing experience matters. Especially with people who are curious about technology and wondering where to start.

In this article, I cover:
• My non linear career path
• What an architect does day to day
• Tools and practices I rely on
• Concrete advice for newcomers in IT :

📖 Original article : https://codewithfrenchy.com/posts/parcours-conseils-releve/

#CodeWithFrenchy #CareerAdvice #SoftwareArchitecture #DotNet #CloudComputing #DevOps #TechCareers #Mentorship

"2025-02-13 - Mon parcours et conseils pour la relève.png"

---

Version Twitter : 

---

🚀 Parcours en TI, conseils pour la relève

Du cégep à architecte logiciel.
Un parcours atypique, des conseils concrets, et un message clair pour la relève en TI.

👉 https://codewithfrenchy.com/posts/parcours-conseils-releve/

#CodeWithFrenchy #TechCareers #DotNet #SoftwareArchitecture #Mentorship

---

### Aide-mémoire - Code propre

Version Linkedin :

---

🧹 Aide-mémoire – Code propre
(English version available below)

Un code lisible facilite le travail d’équipe.
Un code clair réduit les erreurs.
Un code simple dure plus longtemps.

Dans cet aide-mémoire, vous retrouvez des repères concrets pour améliorer la qualité de votre code au quotidien.

À retenir :
• conventions C# et nommage cohérent
• principes SOLID et KISS
• fonctions courtes et ciblées
• classes simples et testables
• code structuré pour la lecture

📖 Article original : https://codewithfrenchy.com/posts/aide-memoire-code-propre/

---

🧹 Cheat Sheet – Clean Code

Clean code improves teamwork.
Clear code reduces bugs.
Simple code lasts longer.

This cheat sheet gathers practical guidelines to improve code quality every day.

Key takeaways:
• consistent C# conventions and naming
• SOLID and KISS principles
• small, focused functions
• simple, testable classes
• readable code structure

📖 Original article : https://codewithfrenchy.com/posts/aide-memoire-code-propre/

#CleanCode #SoftwareCraftsmanship #DotNet #CodeQuality #BestPractices #DevLife #CodeWithFrenchy

"2025-01-14-Aide-mémoire Clean Code.png"

---

Version Twitter : 

---

🧹 Aide-mémoire – Code propre

Du code lisible.
Des fonctions simples.
Des règles claires pour coder mieux, jour après jour.

👉 https://codewithfrenchy.com/posts/aide-memoire-code-propre/

#CleanCode #DotNet #CodeQuality #SoftwareCraftsmanship #CodeWithFrenchy

---

### Introduction aux Testcontainers

Version Linkedin :

---

🧪 Introduction aux Testcontainers
(English version available below)

Les tests d’intégration restent souvent fragiles, lents ou dépendants d’environnements partagés.
Testcontainers propose une approche différente, basée sur de vrais services, isolés et éphémères.

Dans cet article, vous verrez :
• Pourquoi les mocks et bases en mémoire limitent la confiance
• Comment lancer des bases de données et services réels via Docker
• Comment exécuter des tests d’intégration fiables depuis votre IDE
• Comment éviter les conflits entre pipelines CI parallèles

📖 Article original :
https://codewithfrenchy.com/posts/introduction-testcontainers/

---

🧪 Introduction to Testcontainers

Integration tests often break due to shared environments, fragile data, or heavy setup.
Testcontainers takes a different path by relying on real services running in isolated containers.

In this article, you will learn:
• Why mocks and in-memory services reduce confidence
• How to run real databases and services with Docker
• How to execute integration tests directly from your IDE
• How to keep CI pipelines isolated and deterministic

📖 Original article:
https://codewithfrenchy.com/posts/introduction-testcontainers/

#CodeWithFrenchy #DotNet #Testing #CI #CD #Docker #TestAutomation #DevOps


"2024-12-12-TestContainers.png"

---

Version Twitter : 

---

🧪 Tests d’intégration avec Testcontainers

Des tests .NET fiables avec de vrais services Docker, isolés et reproductibles.

👉 https://codewithfrenchy.com/posts/introduction-testcontainers/

#CodeWithFrenchy #DotNet #Testing #Docker

---

### Optimisation des Expressions Régulières avec les Générateurs de Sources dans .NET

Version Linkedin :

---

🚀 Optimiser vos Regex avec les générateurs de sources en .NET
(English version available below)

Les expressions régulières font partie du quotidien. Leur coût à l’exécution passe souvent inaperçu.

Dans cet article, je montre comment les générateurs de sources Regex, introduits en .NET 7, permettent de réduire ce coût, y compris dans un scénario concret avec FluentValidation.

À retenir :
• Le code Regex est généré à la compilation via l’attribut [GeneratedRegex].
• Le temps d’exécution baisse d’environ 33 % dans le benchmark présenté.
• Les allocations mémoire restent identiques.
• FluentValidation ne les exploite pas directement, mais une intégration manuelle reste simple.

📖 Article original : https://codewithfrenchy.com/posts/regex-generateurs-sources-fluentvalidation/

---

🚀 Optimizing Regex with Source Generators in .NET

Regular expressions are everywhere, but their runtime cost is often ignored.

This article shows how Regex source generators, available since .NET 7, reduce execution time, including a concrete benchmark with FluentValidation.

Key takeaways :
• Regex code is generated at compile time using [GeneratedRegex].
• Execution time drops by around 33 % in the benchmark.
• Memory allocations remain unchanged.
• FluentValidation does not support it directly, but manual integration is straightforward.

📖 Original article : https://codewithfrenchy.com/posts/regex-generateurs-sources-fluentvalidation/

#DotNet #CSharp #Performance #Regex #SourceGenerators #FluentValidation #Benchmark #CodeWithFrenchy

"2024-12-01-SourceGenerator Regex.png

---

Version Twitter : 

---

⚡ Regex plus rapides en .NET avec les Source Generators

[GeneratedRegex] réduit le temps d’exécution d’environ 33 %, y compris avec FluentValidation.

👉 https://codewithfrenchy.com/posts/regex-generateurs-sources-fluentvalidation/

#DotNet #CSharp #Performance #Regex #SourceGenerators #CodeWithFrenchy

---

### L'importance d'un registre de décisions

Version Linkedin :

---

🧭 L’importance d’un registre de décisions
(An English version is available below)

Dans des équipes sous pression, les décisions se perdent vite.
Un registre de décisions apporte de la clarté, de la continuité et du temps gagné.

Dans cet article, vous verrez :
• Ce qu’est un registre de décisions, concrètement
• Pourquoi il aide les équipes en contexte complexe
• Les gains sur la transparence, la traçabilité et l’onboarding
• Un exemple réel issu d’un projet .NET

📖 Article original : https://codewithfrenchy.com/posts/registre-decisions/

---

🧭 Why a decision log matters

When teams operate in survival mode, decisions fade away fast.
A decision log brings clarity, continuity, and real time savings.

In this article, you will learn:
• What a decision log really is
• Why it supports teams in complex environments
• How it improves transparency, traceability, and onboarding
• A concrete example from a .NET project

📖 Original article : https://codewithfrenchy.com/posts/registre-decisions/

#CodeWithFrenchy #SoftwareArchitecture #DevEx #TeamLeadership #EngineeringPractices

"2024-11-06-Registre de décisions.png"

---

Version Twitter : 

---

🧭 Registre de décisions

Pourquoi documenter vos choix techniques fait gagner du temps, de la clarté et de la continuité en équipe.
👉 https://codewithfrenchy.com/posts/registre-decisions/

#CodeWithFrenchy #SoftwareArchitecture #DevEx #EngineeringPractices

---

### Introduction à BenchmarkDotNet

Version Linkedin :

---

🚀 Mesurer la performance en .NET avec BenchmarkDotNet
(English version available below)

La performance ne se devine pas. Elle se mesure.

BenchmarkDotNet vous aide à comparer des implémentations, analyser les allocations mémoire et prendre des décisions basées sur des données.

Dans cet article, vous verrez :
• Comment installer BenchmarkDotNet
• Comment écrire votre premier benchmark
• Comment interpréter les résultats
• Un exemple concret avec enum.ToString() vs nameof

📖 Article original : https://codewithfrenchy.com/posts/introduction-benchmarkdotnet/

---

🚀 Measuring performance in .NET with BenchmarkDotNet

Performance should be measured, not guessed.

BenchmarkDotNet helps you compare implementations, analyze memory allocations, and make data-driven decisions.

In this article, you will learn:
• How to install BenchmarkDotNet
• How to write your first benchmark
• How to read benchmark results
• A concrete example with enum.ToString() vs nameof

📖 Original article: https://codewithfrenchy.com/posts/introduction-benchmarkdotnet/

#DotNet #Benchmarking #PerformanceTesting #BenchmarkDotNet #CSharp #SoftwareEngineering #CodeWithFrenchy

"2024-10-31-BenchmarkDotNet.png"

---

Version Twitter : 

---

⚡ Benchmarker la performance en .NET

Comparer enum.ToString() et nameof avec des mesures fiables.
Temps d’exécution, allocations mémoire, décisions basées sur des chiffres.
👉 https://codewithfrenchy.com/posts/introduction-benchmarkdotnet/

#DotNet #Benchmarking #BenchmarkDotNet #Performance #CSharp #CodeWithFrenchy

---

### Introduction aux Minimal APIs

Version Linkedin :

---

🚀 Introduction aux Minimal APIs en ASP.NET Core
(English version available below)

Les Minimal APIs proposent une façon directe et efficace de bâtir des API HTTP en .NET, avec peu de code et peu de friction.

Dans cet article, vous verrez :
• Comment démarrer une Minimal API en quelques lignes
• Comment structurer vos endpoints quand le projet grandit :
• Bonnes pratiques pour la testabilité et la lisibilité
• Pourquoi TypedResults améliore le contrat API
• Dans quels cas préférer les Minimal APIs aux contrôleurs classiques

📖 Article original : https://codewithfrenchy.com/posts/introduction-minimal-apis/

---

🚀 Introduction to Minimal APIs in ASP.NET Core

Minimal APIs offer a straightforward way to build fast HTTP APIs in .NET, with minimal code and configuration.

In this article, you will learn:
• How to create a Minimal API in minutes
• How to structure endpoints as complexity grows:
• Practices that improve testability and maintainability
• Why TypedResults matters for API responses
• When Minimal APIs make more sense than classic controllers

📖 Original article: https://codewithfrenchy.com/posts/introduction-minimal-apis/

#MinimalAPIs #DotNet #ASPNetCore #WebAPI #AOT #Microservices #DeveloperExperience #CodeWithFrenchy

"2024-10-10-Introduction minimal api.png"

---

Version Twitter : 

---

🚀 Minimal APIs en .NET
Créer une API HTTP rapide en quelques lignes.
Moins de code, AOT compatible, idéal pour microservices et prototypes.
👉 https://codewithfrenchy.com/posts/introduction-minimal-apis/

#DotNet #ASPNetCore #MinimalAPIs #AOT #Microservices #CodeWithFrenchy

---

### Les Générateurs de source

Version Linkedin :

---

🚀 Les Source Generators en .NET, un vrai changement de rythme
(English version available below)

Les Source Generators déplacent du code répétitif hors de vos classes et vers la compilation.
Résultat, moins de boilerplate, plus de lisibilité, et un meilleur rendement à l’exécution.

Points à retenir :
• Génération de code statique lors de la compilation
• Remplacement de la réflexion par du code vérifié par le compilateur
• Gain direct sur les performances
• Compatibilité native avec l’AOT
• Règles centralisées et cohérentes dans toute la solution

📖 Article original : https://codewithfrenchy.com/posts/source-generator-dotnet/

---

🚀 Source Generators in .NET, a real productivity shift

Source Generators move repetitive code out of your codebase and into the compilation phase.
The outcome is cleaner projects, faster execution, and better alignment with modern .NET workloads.

Key takeaways :
• Static code generated at build time
• Reflection replaced by compiler-verified code
• Direct performance improvements
• Native AOT compatibility
• Centralized and consistent generation rules

📖 Original article : https://codewithfrenchy.com/posts/source-generator-dotnet/

#DotNet #AOT #Performance #DeveloperExperience #CodeGeneration #CodeWithFrenchy

"2024-09-29-SourceGenerator.png"

---

Version Twitter : 

---

🚀 Source Generators .NET

Moins de code, plus de performance.
AOT ready, sans réflexion.

👉 https://codewithfrenchy.com/posts/source-generator-dotnet/

#DotNet #AOT #Performance #CodeWithFrenchy

---

### Les avantages d'utiliser un fichier .editorconfig en .NET

Version Linkedin :

---

🧩 .editorconfig en .NET, un standard qui change le quotidien
(English version available below)

Un projet partagé, plusieurs développeurs, plusieurs IDE. Sans règles communes, le code dérive vite.
Voici pourquoi adopter un fichier .editorconfig dans vos projets .NET.

Pourquoi l’adopter :
• Code uniforme sur tout le dépôt
• Moins de débats sur le formatage
• Revues de code plus simples
• Conflits Git réduits
• Règles partagées entre Visual Studio et VS Code

Bonnes pratiques d’équipe :
• Définir les règles ensemble
• Chercher un accord collectif
• Documenter dans le dépôt
• Revoir les règles à intervalles réguliers

📖 Article original : https://codewithfrenchy.com/posts/mise-a-jour-mstest/

---

🧩 .editorconfig in .NET, a simple team standard

Multiple developers, multiple editors. Without shared rules, code consistency fades fast.
Why add a .editorconfig file to your .NET projects.

Key benefits :
• Consistent code style across the repository
• Fewer formatting discussions
• Cleaner code reviews
• Fewer Git merge conflicts
• Works with Visual Studio and VS Code

Team approach :
• Agree on rules together
• Keep them simple
• Store them in the repository
• Review them regularly

📖 Original article : https://codewithfrenchy.com/posts/mise-a-jour-mstest/

#DotNet #EditorConfig #DevPractices #CodeQuality #TeamWork #CodeWithFrenchy

"2024-08-18 - Avantages Editorconfig.png"

---

Version Twitter : 

---

🧩 .editorconfig en .NET
Un fichier. Des règles communes. Moins de débats, moins de conflits Git, un code cohérent peu importe l’IDE.
👉 https://codewithfrenchy.com/posts/mise-a-jour-mstest/

#DotNet #EditorConfig #CodeQuality #DevPractices #CodeWithFrenchy

---