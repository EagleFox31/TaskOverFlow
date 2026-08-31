# Plan de sécurisation et de remise en état

**Responsable proposé :** Ibrah  
**Statut :** à traiter avant tout déploiement public  
**Origine :** audit technique du dépôt TaskOverFlow

> [!IMPORTANT]
> Ce document ne reproduit volontairement aucun mot de passe, secret, e-mail personnel ou contenu interne observé dans le dépôt. Les éléments déjà exposés doivent être considérés comme compromis, même après leur suppression du dernier commit.

## Objectif

Rendre TaskOverFlow déployable comme outil interne Trigenys en corrigeant en priorité les risques de sécurité, les règles d'accès, les données de démonstration et l'hygiène générale du dépôt.

## P0 — Mesures immédiates

- [ ] Passer temporairement le dépôt en privé pendant la remédiation.
- [ ] Révoquer et remplacer tous les mots de passe, jetons, clés et secrets présents ou réutilisés dans le dépôt.
- [ ] Vérifier les comptes concernés et invalider les sessions existantes.
- [ ] Retirer les identifiants et données personnelles des fichiers de documentation et de seed.
- [ ] Réécrire l'historique Git afin de supprimer les secrets et données sensibles des anciens commits.
- [ ] Forcer chaque utilisateur réel à définir son propre mot de passe.
- [ ] Ne pas redéployer l'application avant validation complète de cette section.

### Critères d'acceptation P0

- Aucun secret réel n'est présent sur la branche courante ni dans l'historique Git.
- Tous les secrets auparavant exposés ont été révoqués, pas seulement supprimés du code.
- Les scans GitHub Secret Scanning et/ou Gitleaks ne signalent plus de secret exploitable.
- Les données de seed utilisent uniquement des identités fictives et des mots de passe générés ou fournis par variables d'environnement.

## P1 — Authentification et autorisations

### Configuration JWT

- [ ] Supprimer toute valeur de repli statique pour le secret JWT.
- [ ] Refuser le démarrage du backend si le secret JWT est absent ou trop faible.
- [ ] Définir une durée de vie courte pour les jetons d'accès.
- [ ] Prévoir une stratégie de révocation ou de renouvellement sécurisé.
- [ ] Éviter de conserver durablement le jeton d'accès dans `localStorage` ; privilégier un cookie `HttpOnly`, `Secure`, `SameSite` adapté.

### Contrôle d'accès

- [ ] Centraliser les permissions dans un middleware ou une politique RBAC testable.
- [ ] Corriger le rôle `OBSERVER` afin qu'il soit strictement en lecture seule.
- [ ] Vérifier les droits côté backend pour chaque écriture, indépendamment de l'interface.
- [ ] Restreindre projets, tâches et utilisateurs aux organisations, équipes ou projets auxquels l'utilisateur appartient.
- [ ] Empêcher un utilisateur authentifié d'énumérer tous les utilisateurs et toutes les adresses e-mail.
- [ ] Harmoniser les noms de rôles entre la base, le backend, le frontend et la documentation.

### Endpoint d'invitation

- [ ] Supprimer l'endpoint de développement du build de production ou le protéger avec authentification et autorisation administrateur.
- [ ] Valider et normaliser les destinataires et contenus.
- [ ] Ajouter une limitation de débit et une journalisation.
- [ ] Empêcher l'utilisation du service comme relais d'e-mails arbitraires.

### Protections transversales

- [ ] Limiter CORS aux origines explicitement autorisées.
- [ ] Ajouter une limitation de débit sur la connexion, les invitations et les endpoints sensibles.
- [ ] Ajouter des en-têtes de sécurité adaptés.
- [ ] Journaliser les actions administratives sans écrire de secrets dans les logs.

### Critères d'acceptation P1

- Un test automatisé prouve qu'un `OBSERVER` ne peut créer, modifier ou supprimer aucune ressource.
- Un utilisateur non membre ne peut ni lire ni modifier un projet d'une autre équipe.
- Les endpoints d'invitation sont inaccessibles sans les droits requis.
- Le backend refuse de démarrer sans configuration de sécurité valide.
- Les tentatives répétées de connexion et d'envoi sont limitées.

## P1 — Seed et données de production

- [ ] Séparer clairement le seed de développement des migrations de production.
- [ ] Retirer toute suppression globale de données du flux de déploiement normal.
- [ ] Ajouter une confirmation explicite et un garde-fou d'environnement avant toute réinitialisation destructive.
- [ ] Ne jamais demander d'exécuter le seed de démonstration sur la base de production.
- [ ] Utiliser des fixtures fictives, minimales et documentées pour le développement local.
- [ ] Créer le premier administrateur via une commande dédiée ou un flux d'initialisation sécurisé.

### Critères d'acceptation

- Une migration de production conserve les données existantes.
- La commande de seed refuse de s'exécuter en environnement `production`.
- Aucun compte réel, objectif financier, feuille de route interne ou information personnelle ne se trouve dans les fixtures publiques.

## P2 — Recrutement, intégration et départs

Le produit doit couvrir le renouvellement de l'équipe sans confondre gestion opérationnelle, droits applicatifs et décisions juridiques sur l'actionnariat.

### Recrutement

- [ ] Créer les postes à pourvoir avec intitulé, mission, compétences, priorité, responsable et date cible.
- [ ] Gérer un pipeline configurable : `SOURCÉ`, `CANDIDATURE`, `PRÉSÉLECTION`, `ENTRETIEN`, `TEST`, `OFFRE`, `RECRUTÉ`, `REFUSÉ`.
- [ ] Centraliser les fiches candidats, CV, notes, pièces jointes et historique des échanges.
- [ ] Planifier les entretiens et affecter les évaluateurs.
- [ ] Utiliser des grilles d'évaluation structurées afin de limiter les décisions arbitraires.
- [ ] Restreindre les informations candidat aux personnes autorisées.
- [ ] Définir une durée de conservation et un mécanisme de suppression des données candidat.
- [ ] Générer une offre ou une décision finale traçable.
- [ ] Transformer un candidat recruté en membre sans ressaisie complète.

### Onboarding

- [ ] Créer une checklist d'intégration par poste.
- [ ] Affecter un manager, un mentor, des projets et des objectifs de période d'essai.
- [ ] Accorder les rôles selon le principe du moindre privilège.
- [ ] Suivre les accès, équipements, documents, formations et validations nécessaires.
- [ ] Conserver la date, l'auteur et la justification de chaque attribution de droit.

### Départ, inactivité et remplacement d'un membre clé

- [ ] Prévoir les statuts `ACTIF`, `INACTIF`, `SUSPENDU`, `SORTI` sans supprimer l'historique du membre.
- [ ] Révoquer immédiatement sessions, invitations, clés et accès d'un membre sorti ou suspendu.
- [ ] Réattribuer ses tâches, projets, validations, documents et responsabilités à un remplaçant.
- [ ] Transférer la propriété opérationnelle des ressources sans modifier les traces d'audit historiques.
- [ ] Créer une checklist d'offboarding : accès, matériel, restitution documentaire, passation et clôture.
- [ ] Déclencher une alerte lorsqu'un rôle critique n'a plus de titulaire.
- [ ] Permettre l'ouverture d'un recrutement directement depuis un rôle devenu vacant.
- [ ] Journaliser chaque décision de suspension, départ et transfert de responsabilité.

> [!NOTE]
> TaskOverFlow peut gérer les accès, responsabilités et passations. Il ne doit jamais modifier automatiquement les actions, droits de vote ou qualités de fondateur : ces changements relèvent des statuts, pactes, procès-verbaux et décisions juridiques de l'entreprise.

### Critères d'acceptation

- Un recruteur autorisé peut suivre un candidat du besoin jusqu'à l'embauche.
- Un candidat recruté reçoit uniquement les accès prévus pour son poste.
- La suspension d'un membre invalide ses accès sans effacer ses contributions passées.
- Toutes ses responsabilités actives peuvent être identifiées et réaffectées.
- Un poste critique vacant peut produire une demande de recrutement traçable.
- Les données candidat ne sont visibles que par les rôles autorisés.

## P2 — Nettoyage du dépôt

- [ ] Retirer le dossier de projet tiers sans rapport avec TaskOverFlow.
- [ ] Vérifier les droits/licences avant de conserver du code externe.
- [ ] Remplacer le README générique par une documentation propre à TaskOverFlow.
- [ ] Renommer le package `react-example` et renseigner une version cohérente.
- [ ] Retirer les dépendances non utilisées, notamment les SDK sans usage confirmé.
- [ ] Ajouter une licence ou indiquer explicitement que le logiciel est propriétaire/interne.
- [ ] Ajouter `.env.example` sans valeur sensible.
- [ ] Vérifier le `.gitignore` pour les environnements, bases locales, logs, artefacts et fichiers IDE.
- [ ] Documenter l'architecture frontend, backend, base de données et déploiement.

## P2 — Qualité et intégration continue

- [ ] Ajouter lint, vérification TypeScript et formatage.
- [ ] Ajouter des tests unitaires sur les permissions et services critiques.
- [ ] Ajouter des tests d'intégration API avec une base isolée.
- [ ] Ajouter au moins un parcours de bout en bout : connexion, projet, tâche, droits.
- [ ] Créer une CI GitHub Actions exécutant installation reproductible, lint, typecheck, tests et build.
- [ ] Ajouter un scan de dépendances et un scan de secrets à la CI.
- [ ] Protéger la branche principale : PR obligatoire, CI verte et revue avant fusion.

## P3 — Préparation au déploiement interne

- [ ] Définir les environnements `development`, `staging` et `production`.
- [ ] Stocker les secrets dans le gestionnaire de secrets de l'hébergeur.
- [ ] Configurer sauvegardes PostgreSQL et procédure de restauration testée.
- [ ] Ajouter migrations versionnées et stratégie de rollback.
- [ ] Ajouter observabilité minimale : logs structurés, erreurs, disponibilité et alertes.
- [ ] Publier une politique de confidentialité interne et définir la durée de conservation des données.
- [ ] Réaliser une revue de sécurité finale avant ouverture aux utilisateurs.

## Découpage recommandé des futures PR

1. **Incident secrets et assainissement de l'historique** — rotation, données fictives, historique nettoyé.
2. **RBAC et isolation des données** — rôles, appartenance aux projets, tests d'accès.
3. **Durcissement de l'authentification** — JWT, cookies, rate limiting, CORS.
4. **Seed et migrations sûres** — séparation dev/prod et garde-fous.
5. **Recrutement et cycle de vie des membres** — pipeline candidat, onboarding, offboarding et remplacement des rôles critiques.
6. **Nettoyage du dépôt** — suppression du projet tiers, README, dépendances et métadonnées.
7. **CI et tests** — contrôles automatiques et protection de branche.
8. **Staging et production** — secrets gérés, sauvegardes, monitoring et runbook.

## Definition of Done globale

TaskOverFlow pourra être considéré comme prêt pour un déploiement interne lorsque :

- les secrets exposés auront été révoqués et purgés de l'historique ;
- les permissions seront appliquées et testées côté serveur ;
- les données seront isolées par équipe/projet ;
- les recrutements, intégrations, départs et transferts de responsabilités seront traçables ;
- aucun endpoint de développement dangereux ne sera disponible en production ;
- les migrations et sauvegardes seront testées ;
- la CI sera verte et bloquante ;
- une revue humaine de sécurité aura validé la version candidate.
