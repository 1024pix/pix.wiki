# Jobs de l’API

Ce fichier est généré à partir du code par `npm run doc:jobs`. Il n’est pas versionné : il est régénéré, puis publié, à chaque changement de job.

Déclenchement :

- **⏰ Planifié** : lancé par un cron, dont l’expression est configurée par environnement.
- **📣 Événement** : abonné à un événement publié par l’API ; chaque abonné reçoit sa propre copie de l’événement.
- **📥 À la demande** : déposé dans sa file par un use case de l’API.

Sous la description de chaque job, une ligne rappelle son équipe, son déclenchement et ses réglages :

- **👥 Équipe** : équipe responsable du job.
- **⚙️ Groupe** : groupe de jobs dont le worker exécute la file (`default` pour le worker de l’API, `maddo` pour celui de Maddo).
- **🎚️ Activable par configuration** : le job peut être désactivé sur un environnement par sa configuration.
- **🪦 Dead letter queue** : un job qui échoue définitivement est conservé dans une file spéciale.
- **⏳ Expiration** : durée au-delà de laquelle une exécution en cours est considérée comme expirée par pg-boss.

Une dernière ligne indique si le job est **idempotent** :

- **✅ Idempotent** : relancer le job après une exécution réussie, avec les mêmes données, ne change rien d’observable par un utilisateur, un autre job ou un système externe.
- **⚠️ Non idempotent** : une seconde exécution change quelque chose (second email, second appel à un tiers, résultat différent, échec du job). La ligne précise quoi.

pg-boss peut exécuter un même job plusieurs fois : nouvelle tentative après une erreur, déploiement, job déposé deux fois.

Ce statut est déclaré par l’équipe responsable du job. Les réécritures techniques (date de mise à jour, ligne remplacée par une identique) ne comptent pas. Les exécutions concurrentes et la reprise après un échec en cours d’exécution ne sont pas couvertes.

## certification/evaluation

### CertificationCompletedJob

Calcule le score d'une certification V3 dès que le candidat termine son test, pour que son résultat soit disponible sans attendre la publication de la session.

👥 équipe `certification` · 📥 À la demande · ⚙️ groupe `default` · ⏳ expiration 20 h

✅ Idempotent.

### ScoreCertificationJob

Recalcule le score des certifications V3 d'une version de certification dont la configuration de scoring vient d'être enregistrée depuis Pix Admin.

👥 équipe `certification` · 📥 À la demande · ⚙️ groupe `default` · ⏳ expiration 20 h

✅ Idempotent.

## certification/session-management

### CpfExportBuilderJob

Génère le fichier XML compressé des résultats de certification d'un lot planifié par CpfExportPlannerJob, le dépose sur le stockage objet et marque les certifications comme exportées vers le CPF (Compte personnel de formation).

👥 équipe `certification` · 📥 À la demande · ⚙️ groupe `default` · ⏳ expiration 20 h

✅ Idempotent.

### CpfExportPlannerJob

Sélectionne périodiquement les certifications publiées éligibles au CPF (Compte personnel de formation) sur la période de référence, les répartit en lots et planifie un CpfExportBuilderJob par lot.

👥 équipe `certification` · ⏰ Planifié · ⚙️ groupe `default` · 🎚️ activable par configuration · ⏳ expiration 20 h

✅ Idempotent.

### CpfExportSenderJob

Envoie périodiquement par email, au destinataire configuré, les liens de téléchargement des fichiers d'export CPF (Compte personnel de formation) générés et non encore transmis.

👥 équipe `certification` · ⏰ Planifié · ⚙️ groupe `default` · 🎚️ activable par configuration · ⏳ expiration 20 h

⚠️ Non idempotent : Chaque exécution renvoie par email tous les liens des fichiers prêts à être transmis : rien ne marque un fichier comme déjà envoyé.

### PublishSessionJob

Publie une session de certification lors d'une publication en masse de sessions demandée depuis Pix Admin.

👥 équipe `certification` · 📥 À la demande · ⚙️ groupe `default` · ⏳ expiration 20 h

⚠️ Non idempotent : Une seconde exécution échoue, car la session est déjà publiée.

### session-published.clea.event-queue

À la publication d'une session, envoie par email aux référents CléA des centres concernés les résultats des candidats à la certification CléA numérique.

👥 équipe `certification` · 📣 Événement `session.published` · ⚙️ groupe `default` · 🪦 dead letter queue · ⏳ expiration 20 h

⚠️ Non idempotent : Chaque exécution renvoie l'email de résultats à tous les référents CléA.

### session-published.prescriber.event-queue

À la publication d'une session, envoie par email aux prescripteurs des organisations concernées les résultats de certification de leurs élèves ou étudiants.

👥 équipe `certification` · 📣 Événement `session.published` · ⚙️ groupe `default` · 🪦 dead letter queue · ⏳ expiration 20 h

⚠️ Non idempotent : Chaque exécution renvoie l'email de résultats à tous les prescripteurs, avec un nouveau lien de téléchargement.

## certification/results

### organization-learners-deleted.certification-results.event-queue

À la suppression de prescrits (organization learners), détache ces prescrits de leurs résultats de certification

👥 équipe `certification` · 📣 Événement `organization-learners.deleted` · ⚙️ groupe `default` · 🪦 dead letter queue · ⏳ expiration 20 h

✅ Idempotent.

### anonymize-user.certification-results.event-queue

À l'anonymisation d'un compte Pix, détache le compte utilisateur de ses résultats de certification

👥 équipe `certification` · 📣 Événement `anonymize-user.requested` · ⚙️ groupe `default` · 🪦 dead letter queue · ⏳ expiration 20 h

✅ Idempotent.

## db-history

### ScheduleExportMigratedUserKnowledgeElementsJob

Exporte périodiquement vers le data lake, en fichiers parquet, les acquis (knowledge elements) des utilisateurs migrés qui n'ont pas encore été exportés. Ne tourne que sur les environnements où un cron est configuré.

👥 équipe `staff` · ⏰ Planifié · ⚙️ groupe `default` · 🎚️ activable par configuration · ⏳ expiration 20 h

✅ Idempotent.

### ScheduleHistorizeAnswersJob

Historise périodiquement en fichiers parquet, sur le stockage objet, les réponses des évaluations terminées un an plus tôt jour pour jour.

👥 équipe `staff` · ⏰ Planifié · ⚙️ groupe `default` · ⏳ expiration 20 h

✅ Idempotent.

### SchedulePurgeMigratedUserKnowledgeElementsJob

Supprime périodiquement, par lots, les acquis (knowledge elements) des utilisateurs migrés déjà exportés vers le data lake depuis plus longtemps que la durée de rétention. Ne tourne que sur les environnements où un cron est configuré.

👥 équipe `staff` · ⏰ Planifié · ⚙️ groupe `default` · 🎚️ activable par configuration · ⏳ expiration 20 h

✅ Idempotent.

## identity-access-management

### anonymize-user.event-queue

À l'anonymisation d'un utilisateur, anonymise son compte : données personnelles, méthodes d'authentification et données associées gérées par le contexte identité.

👥 équipe `acces` · 📣 Événement `anonymize-user.requested` · ⚙️ groupe `default` · 🪦 dead letter queue · ⏳ expiration 20 h

✅ Idempotent.

## learning-content

### CreateLearningContentReleaseJob

Crée une nouvelle release du référentiel pédagogique dans le LCMS à la demande de Pix Admin, puis recharge le cache de l'API avec son contenu.

👥 équipe `contenu` · 📥 À la demande · ⚙️ groupe `default` · ⏳ expiration 20 h

⚠️ Non idempotent : Chaque exécution crée une nouvelle release dans le LCMS.

### RefreshLearningContentJob

Recharge périodiquement le cache du référentiel pédagogique de l'API à partir de la dernière release du LCMS.

👥 équipe `contenu` · ⏰ Planifié · ⚙️ groupe `default` · ⏳ expiration 20 h

✅ Idempotent.

## legal-documents

### anonymize-user.legal-documents.event-queue

À l'anonymisation d'un utilisateur, supprime ses acceptations de documents légaux (CGU, politique de confidentialité).

👥 équipe `acces` · 📣 Événement `anonymize-user.requested` · ⚙️ groupe `default` · 🪦 dead letter queue · ⏳ expiration 20 h

✅ Idempotent.

## llm

### DeleteExpiredChatsJob

Supprime périodiquement, par lots, les conversations avec l'assistant IA et leurs messages plus anciennes que la durée de conservation configurée. Un mode dry run permet de ne faire que les compter.

👥 équipe `contenu` · ⏰ Planifié · ⚙️ groupe `default` · ⏳ expiration 20 h

✅ Idempotent.

## maddo

### ReplicationJob

Exécute, à la demande de l'API Maddo, une réplication nommée de données de l'entrepôt (datawarehouse) vers le datamart. Tourne sur le worker du groupe maddo.

👥 équipe `acces` · 📥 À la demande · ⚙️ groupe `maddo` · ⏳ expiration 20 h

✅ Idempotent.

## prescription/campaign-participation

### ParticipationResultCalculationJob

Calcule et enregistre les résultats d'une participation à une campagne au moment où le participant envoie ses résultats.

👥 équipe `prescription` · 📥 À la demande · ⚙️ groupe `default` · ⏳ expiration 20 h

✅ Idempotent.

### ParticipationSharedJob

Envoie à France Travail (Pôle emploi) les résultats d'une participation à une campagne lorsque le participant les envoie, si l'organisation est France Travail.

👥 équipe `prescription` · 📥 À la demande · ⚙️ groupe `default` · ⏳ expiration 20 h

⚠️ Non idempotent : Chaque exécution enregistre un nouvel envoi à France Travail pour la même participation.

### ParticipationStartedJob

Notifie France Travail (Pôle emploi) du démarrage d'une participation à une campagne, si l'organisation est France Travail.

👥 équipe `prescription` · 📥 À la demande · ⚙️ groupe `default` · ⏳ expiration 20 h

⚠️ Non idempotent : Chaque exécution enregistre un nouvel envoi à France Travail pour la même participation.

### ScheduleSendParticipationReminderJob

Envoie un email à tous les participants qui ont un parcours démarré entre 11 et 5 jours.

👥 équipe `prescription` · ⏰ Planifié · ⚙️ groupe `default` · 🎚️ activable par configuration · ⏳ expiration 20 h

⚠️ Non idempotent : Une seconde exécution renvoie à nouveau un email aux utilisateurs, rien ne marque qu'un utilisateur a été relancé.

## prescription/learner-management

### anonymize-user.learners-and-campaign-participations.event-queue

À l'anonymisation d'un utilisateur, anonymise ses prescrits (organization learners) et ses participations aux campagnes.

👥 équipe `prescription` · 📣 Événement `anonymize-user.requested` · ⚙️ groupe `default` · 🪦 dead letter queue · ⏳ expiration 20 h

✅ Idempotent.

### ComputeCertificabilityJob

Calcule et enregistre la certificabilité des prescrits dont les identifiants sont fournis. Planifié par lots par ScheduleComputeOrganizationLearnersCertificabilityJob.

👥 équipe `prescription` · 📥 À la demande · ⚙️ groupe `default` · 🎚️ activable par configuration · ⏳ expiration 20 h

✅ Idempotent.

### ImportFromFregataJob

Importe les élèves d'un fichier Fregata (enseignement agricole) préalablement validé par ValidateFregataFileJob, pour l'import d'organisation indiqué.

👥 équipe `prescription` · 📥 À la demande · ⚙️ groupe `default` · 🎚️ activable par configuration · ⏳ expiration 20 h

⚠️ Non idempotent : Le fichier est supprimé après l'import : une seconde exécution ne le trouve plus et passe l'import réussi au statut en erreur.

### ImportFromGenericFileJob

Importe les prescrits d'un fichier au format générique préalablement validé par ValidateGenericFileJob, pour l'import d'organisation indiqué.

👥 équipe `prescription` · 📥 À la demande · ⚙️ groupe `default` · 🎚️ activable par configuration · ⏳ expiration 20 h

⚠️ Non idempotent : Le fichier est supprimé après l'import : une seconde exécution ne le trouve plus et passe l'import réussi au statut en erreur.

### ImportFromSiecleJob

Importe les élèves d'un fichier SIECLE (collèges et lycées) préalablement validé par ValidateSiecleFileJob, pour l'import d'organisation indiqué.

👥 équipe `prescription` · 📥 À la demande · ⚙️ groupe `default` · 🎚️ activable par configuration · ⏳ expiration 20 h

⚠️ Non idempotent : Le fichier est supprimé après l'import : une seconde exécution ne le trouve plus et passe l'import réussi au statut en erreur.

### ImportFromSupJob

Importe les étudiants d'un fichier SUP préalablement validé par ValidateSupFileJob, pour l'import d'organisation indiqué. En mode remplacement, supprime d'abord les étudiants absents du fichier.

👥 équipe `prescription` · 📥 À la demande · ⚙️ groupe `default` · 🎚️ activable par configuration · ⏳ expiration 20 h

⚠️ Non idempotent : Le fichier est supprimé après l'import : une seconde exécution ne le trouve plus et passe l'import réussi au statut en erreur.

### ScheduleComputeOrganizationLearnersCertificabilityJob

Sélectionne périodiquement les prescrits dont l'activité récente nécessite un recalcul de certificabilité, et planifie des ComputeCertificabilityJob par lots.

👥 équipe `prescription` · ⏰ Planifié · ⚙️ groupe `default` · ⏳ expiration 20 h

✅ Idempotent.

### ValidateFregataFileJob

Valide le fichier Fregata (enseignement agricole) déposé pour un import d'organisation et, s'il est valide, planifie son import par ImportFromFregataJob.

👥 équipe `prescription` · 📥 À la demande · ⚙️ groupe `default` · 🎚️ activable par configuration · ⏳ expiration 20 h

⚠️ Non idempotent : Chaque exécution planifie un nouvel ImportFromFregataJob pour le même import et réécrit la date de mise à jour de l'import.

### ValidateGenericFileJob

Valide le fichier au format générique déposé pour un import d'organisation et, s'il est valide, planifie son import par ImportFromGenericFileJob.

👥 équipe `prescription` · 📥 À la demande · ⚙️ groupe `default` · 🎚️ activable par configuration · ⏳ expiration 20 h

⚠️ Non idempotent : Chaque exécution planifie un nouvel ImportFromGenericFileJob pour le même import et réécrit la date de mise à jour de l'import.

### ValidateSiecleFileJob

Valide le fichier SIECLE (collèges et lycées) déposé pour un import d'organisation et, s'il est valide, planifie son import par ImportFromSiecleJob.

👥 équipe `prescription` · 📥 À la demande · ⚙️ groupe `default` · 🎚️ activable par configuration · ⏳ expiration 20 h

⚠️ Non idempotent : Chaque exécution planifie un nouvel ImportFromSiecleJob pour le même import et réécrit la date de mise à jour de l'import.

### ValidateSupFileJob

Valide le fichier SUP déposé pour un import d'organisation et, s'il est valide, planifie son import par ImportFromSupJob.

👥 équipe `prescription` · 📥 À la demande · ⚙️ groupe `default` · 🎚️ activable par configuration · ⏳ expiration 20 h

⚠️ Non idempotent : Chaque exécution planifie un nouvel ImportFromSupJob pour le même import et réécrit la date de mise à jour de l'import.

## quest

### UpdateCombineCourseJob

Met à jour la progression des parcours combinés d'un utilisateur lorsqu'il termine un passage de module Modulix.

👥 équipe `combinix` · 📥 À la demande · ⚙️ groupe `default` · 🎚️ activable par configuration · ⏳ expiration 20 h

⚠️ Non idempotent : Chaque exécution réécrit la date de fin d'un parcours combiné déjà terminé.

## shared

### AuditLoggingJob

Envoie au service d'audit (audit-logger) les événements d'actions sensibles réalisées sur des utilisateurs (anonymisation, changement d'email, suppression de participations…), un événement par utilisateur ciblé.

👥 équipe `acces` · 📥 À la demande · ⚙️ groupe `default` · ⏳ expiration 20 h

⚠️ Non idempotent : Chaque exécution renvoie les événements au service d'audit, qui les enregistre à nouveau.

### PgBossStatesMonitoring

Journalise périodiquement les statistiques de chaque file pg-boss (jobs en attente, actifs, échoués, temps d'attente et d'exécution) pour alimenter la supervision.

👥 équipe `captains` · ⏰ Planifié · ⚙️ groupe `default` · ⏳ expiration 20 h

✅ Idempotent.

### SendEmailJob

Envoie un email via le fournisseur configuré. Tous les emails de l'API transitent par cette file.

👥 équipe `staff` · 📥 À la demande · ⚙️ groupe `default` · ⏳ expiration 20 h

⚠️ Non idempotent : Chaque exécution renvoie l'email.

## team

### anonymize-user.certification-center-membership.event-queue

À l'anonymisation d'un utilisateur, généralise la date de dernier accès de ses rattachements à des centres de certification et les désactive.

👥 équipe `acquisition` · 📣 Événement `anonymize-user.requested` · ⚙️ groupe `default` · 🪦 dead letter queue · ⏳ expiration 20 h

✅ Idempotent.

### anonymize-user.membership.event-queue

À l'anonymisation d'un utilisateur, généralise la date de dernier accès de ses rattachements à des organisations et les désactive.

👥 équipe `acquisition` · 📣 Événement `anonymize-user.requested` · ⚙️ groupe `default` · 🪦 dead letter queue · ⏳ expiration 20 h

✅ Idempotent.

## Idempotence par équipe

| 👥 Équipe | Jobs | ✅ Idempotents | ⚠️ Non idempotents |
| --- | --- | --- | --- |
| `acces` | 4 | 3 | 1 |
| `acquisition` | 2 | 2 | 0 |
| `captains` | 1 | 1 | 0 |
| `certification` | 10 | 6 | 4 |
| `combinix` | 1 | 0 | 1 |
| `contenu` | 3 | 2 | 1 |
| `prescription` | 15 | 4 | 11 |
| `staff` | 4 | 3 | 1 |

### 👥 acces

- ✅ `anonymize-user.event-queue`
- ✅ `anonymize-user.legal-documents.event-queue`
- ✅ `ReplicationJob`
- ⚠️ `AuditLoggingJob` : Chaque exécution renvoie les événements au service d'audit, qui les enregistre à nouveau.

### 👥 acquisition

- ✅ `anonymize-user.certification-center-membership.event-queue`
- ✅ `anonymize-user.membership.event-queue`

### 👥 captains

- ✅ `PgBossStatesMonitoring`

### 👥 certification

- ✅ `CertificationCompletedJob`
- ✅ `ScoreCertificationJob`
- ✅ `CpfExportBuilderJob`
- ✅ `CpfExportPlannerJob`
- ⚠️ `CpfExportSenderJob` : Chaque exécution renvoie par email tous les liens des fichiers prêts à être transmis : rien ne marque un fichier comme déjà envoyé.
- ⚠️ `PublishSessionJob` : Une seconde exécution échoue, car la session est déjà publiée.
- ⚠️ `session-published.clea.event-queue` : Chaque exécution renvoie l'email de résultats à tous les référents CléA.
- ⚠️ `session-published.prescriber.event-queue` : Chaque exécution renvoie l'email de résultats à tous les prescripteurs, avec un nouveau lien de téléchargement.
- ✅ `organization-learners-deleted.certification-results.event-queue`
- ✅ `anonymize-user.certification-results.event-queue`

### 👥 combinix

- ⚠️ `UpdateCombineCourseJob` : Chaque exécution réécrit la date de fin d'un parcours combiné déjà terminé.

### 👥 contenu

- ⚠️ `CreateLearningContentReleaseJob` : Chaque exécution crée une nouvelle release dans le LCMS.
- ✅ `RefreshLearningContentJob`
- ✅ `DeleteExpiredChatsJob`

### 👥 prescription

- ✅ `ParticipationResultCalculationJob`
- ⚠️ `ParticipationSharedJob` : Chaque exécution enregistre un nouvel envoi à France Travail pour la même participation.
- ⚠️ `ParticipationStartedJob` : Chaque exécution enregistre un nouvel envoi à France Travail pour la même participation.
- ⚠️ `ScheduleSendParticipationReminderJob` : Une seconde exécution renvoie à nouveau un email aux utilisateurs, rien ne marque qu'un utilisateur a été relancé.
- ✅ `anonymize-user.learners-and-campaign-participations.event-queue`
- ✅ `ComputeCertificabilityJob`
- ⚠️ `ImportFromFregataJob` : Le fichier est supprimé après l'import : une seconde exécution ne le trouve plus et passe l'import réussi au statut en erreur.
- ⚠️ `ImportFromGenericFileJob` : Le fichier est supprimé après l'import : une seconde exécution ne le trouve plus et passe l'import réussi au statut en erreur.
- ⚠️ `ImportFromSiecleJob` : Le fichier est supprimé après l'import : une seconde exécution ne le trouve plus et passe l'import réussi au statut en erreur.
- ⚠️ `ImportFromSupJob` : Le fichier est supprimé après l'import : une seconde exécution ne le trouve plus et passe l'import réussi au statut en erreur.
- ✅ `ScheduleComputeOrganizationLearnersCertificabilityJob`
- ⚠️ `ValidateFregataFileJob` : Chaque exécution planifie un nouvel ImportFromFregataJob pour le même import et réécrit la date de mise à jour de l'import.
- ⚠️ `ValidateGenericFileJob` : Chaque exécution planifie un nouvel ImportFromGenericFileJob pour le même import et réécrit la date de mise à jour de l'import.
- ⚠️ `ValidateSiecleFileJob` : Chaque exécution planifie un nouvel ImportFromSiecleJob pour le même import et réécrit la date de mise à jour de l'import.
- ⚠️ `ValidateSupFileJob` : Chaque exécution planifie un nouvel ImportFromSupJob pour le même import et réécrit la date de mise à jour de l'import.

### 👥 staff

- ✅ `ScheduleExportMigratedUserKnowledgeElementsJob`
- ✅ `ScheduleHistorizeAnswersJob`
- ✅ `SchedulePurgeMigratedUserKnowledgeElementsJob`
- ⚠️ `SendEmailJob` : Chaque exécution renvoie l'email.
