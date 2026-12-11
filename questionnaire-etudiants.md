# Questionnaire de début de module

**Module :** UE 702a, Conception avancée (design patterns, principes SOLID) et Développement orienté test et refactoring (test unitaire, mock)
**Formation :** Master MIASHS, parcours ICE-LD (Ingénierie continue pour les écosystèmes logiciels et données), Université Toulouse - Jean Jaurès

Ce questionnaire sert à mieux connaître votre parcours, ce que vous savez déjà et ce que vous attendez du module. Il n'est pas noté. Répondez le plus honnêtement possible : une réponse « je ne sais pas » est une information utile.

Les réponses sont utilisées uniquement pour préparer le module. Ne mettez pas de données sensibles (santé, situation familiale, opinions).

---

## 1. Identité

- Nom et prénom :MANIRIHO Moïse
- Adresse e-mail (université) : moise.maniriho@etu.univ-tlse2.fr
- Année : [ ] M1 &nbsp;&nbsp; [ ] M2
- Groupe de TD (si connu) :

## 2. Parcours

- Diplôme d'entrée (licence, BUT, école, autre) et année d'obtention : Licence MIASHS , 2026 
- Parcours précédent en informatique (formation, stages, alternance) : Licence info, stage de 2 mois en développement web
- Avez-vous déjà travaillé en entreprise dans le développement logiciel ? [ ] Oui &nbsp;&nbsp; [ ] Non
  - Si oui, durée et type de poste : oui j'étais Développeur pour 2 mois 
- Entreprise d'alternance ou de stage actuelle (secteur et taille, si vous le souhaitez) : alternance je travaille à Harmonie Mutuelle  
- Rythme d'alternance : 3 semaines à l'université, 6 semaines en entreprise. Ce rythme pose-t-il une contrainte particulière pour le suivi du module ? : 4 semaines à la fac et 4 semaines en entreprise.

## 3. Langages et outils

1. **Niveau par domaine.** Indiquez votre niveau dans chaque domaine : **0** = jamais utilisé, **1** = notions, **2** = pratique régulière, **3** = à l'aise, je peux enseigner.

   | Domaine                                     | Niveau (0-3) | Commentaire |
   | ------------------------------------------- | ------------ | ----------- |
   | Programmation orientée objet                |   2           |             |
   | Java                                        |   2          |             |
   | C# / .NET                                   |              |
   | TypeScript / JavaScript                     |   3          |             |
   | Python                                      |   1           |             |
   | Tests unitaires                             |              |             |
   | TDD (développement piloté par les tests)    |  2            |             |
   | Git et travail en équipe                    |  2            |             |
   | Docker / conteneurs                         |              |             |
   | API REST / HTTP                             |              |             |
   | UML et modélisation                         | 3             |             |
   | Bases de données relationnelles             | 2             |             |
   | Messagerie (RabbitMQ, Kafka, ou équivalent) |              |             |
   | Cloud (AWS, Azure, GCP, ou équivalent)      |  1            |             |

2. **Autres langages ou outils.** Ajoutez ceux que vous utilisez.

   | Langage ou outil | Niveau (0-3) | Commentaire |
   | ---------------- | ------------ | ----------- |
   |                  |              |             |
   |                  |              |             |
   |                  |              |             |

## 4. Patrons et architectures

1. **Connaissances.** Indiquez ce que vous connaissez déjà, même vaguement.

   | Notion                                                                     | Connue ? (Oui / Un peu / Non) | Où l'avez-vous rencontrée ? |
   | -------------------------------------------------------------------------- | ----------------------------- | --------------------------- |
   | Patrons de conception (GoF) : fabrique, singleton, observateur, stratégie… |       oui                        |                             |
   | Injection de dépendances / inversion de contrôle                           |       un peu                        |                             |
   | Architecture en couches, MVC                                               |                               |                             |
   | Monolithe modulaire                                                        |                               |                             |
   | Architecture hexagonale (ports et adaptateurs)                             |       un peu                        |                             |
   | Vertical Slice Architecture                                                |                               |                             |
   | CQRS                                                                       |                               |                             |
   | Event sourcing                                                             |                               |                             |
   | Architectures événementielles, bus de messages                             |                               |                             |
   | Principes SOLID                                                            |                               |                             |
   | Clean code                                                                 |       un peu                       |                             |
   | Pyramide de tests, tests d'architecture                                    |                               |                             |

## 5. Ce que vous avez déjà mis en pratique

Écrivez vos réponses sous chaque « Réponse : ». Vous pouvez continuer sur plusieurs lignes, en les indentant de 4 espaces.

- Décrivez en quelques lignes un projet, un code ou une architecture que vous avez conçu ou fait évoluer.
  - Réponse : Jobly, une application web full-stack de simulation d'entretiens d'embauche assistée par IA (projet académique, Toulouse 2, fév. 2026). L'app analyse le CV du candidat via GPT-4o, mène un entretien vocal en temps réel (transcription Deepgram < 300 ms, synthèse vocale ElevenLabs), adapte dynamiquement les questions et génère un rapport PDF automatique. Authentification JWT + Google OAuth 2.0. Déploiement front sur Vercel, back sur VPS.
    
- Langage :  TypeScript (React 19 côté front, Express côté back), PostgreSQL + Redis, Socket.IO, Docker. Également Java (gestion de vols RQV), C++ (Dungeon Auto-Battle) et Python (systèmes interactifs, Tkinter) sur d'autres projets.
  
- Taille approximative (lignes de code, nombre de classes, nombre d'utilisateurs) :
  - Réponse :
- Ce qui vous a posé problème :
  - Réponse : Orchestrer plusieurs services IA (analyse, transcription, synthèse) en temps réel tout en gardant une latence faible, et gérer proprement l'état d'une session d'entretien via Socket.IO/Redis. (ajuste selon ton vécu réel.)

## 6. Usage de l'IA

Cochez les cases avec un `x` (`[x]`). Écrivez vos réponses sous chaque « Réponse : », sur plusieurs lignes si besoin, en les indentant de 4 espaces.

- Utilisez-vous des outils d'IA générative (ChatGPT, Claude, Copilot, Cursor, etc.) dans la vie courante ?
  - [ ] Jamais
  - [ ] Parfois
  - [oui] Souvent
  - [ ] Tous les jours
- Et pour vos études (rédaction, compréhension de cours, révisions) ? Lesquels et pour quoi faire :
  - Réponse :
- Dans le développement logiciel, que faites-vous avec l'IA ?
  - [ oui] Compléter du code
  - [oui] Générer des fonctions ou des classes
  - [ ] Écrire des tests
  - [ oui] Refactorer
  - [ oui] Expliquer du code existant
  - [ oui] Déboguer
  - [ ] Utiliser un agent de codage autonome
  - [ ] Rien de tout cela
- Votre entreprise d'alternance encadre-t-elle l'usage de l'IA (outils autorisés, interdits, règles de confidentialité) ?
  - Réponse :
- Comment vérifiez-vous le code produit par une IA avant de l'utiliser ?
  - Réponse : Relecture ligne à ligne, tests manuels, et vérification que je comprends chaque partie avant de l'intégrer ; je recoupe avec la doc officielle en cas de doute.
- Un exemple où l'IA vous a fait gagner du temps :
  - Réponse : 
- Un exemple où l'IA vous a fait perdre du temps ou vous a induit en erreur :
  - Réponse : Mise en place rapide de la couche d'authentification (JWT + Google OAuth) sur Jobly, en partant d'un squelette généré puis adapté.
- Selon vous, comment l'IA va-t-elle changer les métiers du logiciel (développeur, architecte, testeur, data) d'ici 5 ans ?
  - Réponse : non 
- Quelles compétences deviennent plus importantes, lesquelles moins ?
  - Réponse : Développeur 
- Souhaitez-vous que le module intègre l'IA (par exemple l'utiliser pour générer des tests ou refactorer, puis critiquer le résultat) ?
  - [ yes] Oui
  - [ ] Non
  - [ ] Sans avis

## 7. Attentes

- Qu'attendez-vous de ce module ? (trois points au maximum)
  - Attente 1 : Comprendre et savoir appliquer les principes SOLID et les design patterns
  - Attente 2 : Progresser en TDD, refactoring et tests (y compris les mocks).
  - Attente 3 : Savoir utiliser l'IA pour générer/refactorer, puis critiquer et sécuriser le résultat.
- Quelle utilisation professionnelle prévoyez-vous des patrons et architectures vus en cours ?
  - Réponse :Concevoir du code plus maintenable et testable sur mes projets (alternance et projets perso).
- Un sujet que vous voudriez absolument voir traiter :
  - Réponse : architecture hexagonale, mocking, ou tests d'architecture
- Un sujet que vous voudriez éviter :
  - Réponse :
- Préférez-vous des exercices plutôt :
  - [ ] en binôme
  - [ ] seul
  - [les deux ] indifférent

## 8. Pour finir

- Une question que vous vous posez sur le sujet :
  - Réponse : Comment savoir quand une architecture « avancée » (hexagonale, CQRS…) est justifiée, plutôt que de sur-concevoir un projet simple ?
- Autre chose que l'enseignant doit savoir sur votre situation pour bien vous accompagner ?
  - Réponse :

---

Merci. Vos réponses permettront d'ajuster le rythme et les exemples du module.
