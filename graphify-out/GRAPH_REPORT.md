# Graph Report - mon-projet-ts  (2026-12-18)

## Corpus Check
- 312 files · ~129,732 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 10 file(s) not represented in the graph (top: (none) 3, .example 3, .toml 1)

## Summary
- 2199 nodes · 4823 edges · 114 communities (83 shown, 31 thin omitted)
- Extraction: 96% EXTRACTED · 4% INFERRED · 0% AMBIGUOUS · INFERRED: 209 edges (avg confidence: 0.85)
- Token cost: 339,134 input · 0 output

## Community Hubs (Navigation)
- Tableau de bord & échéances UI
- Routage & pages app
- Pages publiques & légales
- Dépendances dev backend
- Scanner de documents
- Signatures fichiers & e-mail
- Catégories de documents
- Contrôleur échéances & priorité
- Module entreprise
- CI GitHub Actions
- Layout & navigation
- Modules NestJS racine
- Client API frontend
- Dépendances frontend
- Accueil & FAQ
- Module clients
- Sauvegardes (backup)
- Briefing UI & actions
- Recherche backend
- Charte & maquettes SYNeco
- Service documents & lettres IA
- Dépendances prod backend
- Tests e2e
- Contrôleur santé app
- Module factures
- Config TypeScript backend
- Garde JWT & utilisateur courant
- Contrôleur auth & 2FA
- Base32 & TOTP
- Contrôleur documents
- Restauration de sauvegarde
- Tarifs & config des plans
- Extraction IA
- Module contrats
- Règles d'extraction regex
- Module & service auth
- Administration
- DTO de connexion
- Chiffrement 2FA
- Service facturation Stripe
- Notifications push
- Résumé hebdomadaire
- Rappels d'échéance
- Détection de récurrences
- Config TS frontend app
- Scripts npm backend
- Préférences de notification
- Doc sécurité
- Prisma & seed
- Service d'extraction
- Contrôleur contrats
- Réglages des rappels UI
- Recherche UI
- Config TS node
- Avis de reconduction
- Pré-rendu pages résiliation
- Banc de comparaison modèles IA
- Modules IA & analyse
- Partages publics
- Résiliation & extraction
- Contrôleur facturation
- Service briefing
- Icônes & logo
- Double authentification UI
- DTO abonnement push
- Gabarit e-mail hebdo
- Stockage local & S3
- Procédure de violation RGPD
- Dépôt par e-mail (doc)
- Service auth
- Vue d'ensemble projet
- Contrat de sous-traitance
- Registre des traitements
- Garde de plan & fonctionnalités
- Point d'entrée & rappels
- Doc backend NestJS
- Service OCR
- Contrôleur briefing
- Services notifications/rappels
- Déploiement frontend Vercel
- Config ESLint
- Service e-mail
- Config Jest
- Contrôleur partages
- Facturation Stripe (doc)
- Rappels & cron (doc)
- Vérification des tarifs
- Contrôleur plans
- Budget IA
- Contrôleur résiliation
- Suppression de compte
- Contrôleur utilisateurs
- Sous-traitants ultérieurs
- Flux de fichiers stockés
- Récurrences backend
- Stockage S3
- Infra & monitoring
- Config Nest CLI
- Intercepteur de logs
- DTO de partage
- Règles responsive
- Brevo & webhook entrant
- Config Oxlint
- Scripts autorisés npm
- Stockage local
- Helpers e2e permissions
- Service worker
- Clés VAPID
- tsconfig frontend
- Config Vercel

## God Nodes (most connected - your core abstractions)
1. `@nestjs/common` - 120 edges
2. `CurrentUserPayload` - 82 edges
3. `CurrentUser` - 80 edges
4. `PrismaService` - 57 edges
5. `App()` - 54 edges
6. `react` - 45 edges
7. `BillingService` - 30 edges
8. `Documents()` - 29 edges
9. `lucide-react` - 28 edges
10. `ApiError` - 28 edges

## Surprising Connections (you probably didn't know these)
- `SYNeco logo (green variant, public asset)` --semantically_similar_to--> `SYNeco logo (blue-to-green gradient variant, repo root)`  [INFERRED] [semantically similar]
  frontend/public/syneco-logo.png → syneco-logo.png
- `Apple Touch Icon (SYNeco logo, green cycle arrows + document + leaf)` --implements--> `SYNeco brand mark: circular renewal arrows around a document with a leaf`  [INFERRED]
  frontend/public/apple-touch-icon.png → syneco-logo.png
- `SYNeco favicon (SVG badge)` --implements--> `SYNeco brand mark: circular renewal arrows around a document with a leaf`  [INFERRED]
  frontend/public/favicon.svg → syneco-logo.png
- `PWA icon 192px (SYNeco logo)` --implements--> `SYNeco brand mark: circular renewal arrows around a document with a leaf`  [INFERRED]
  frontend/public/icon-192.png → syneco-logo.png
- `PWA icon 512px (SYNeco logo)` --implements--> `SYNeco brand mark: circular renewal arrows around a document with a leaf`  [INFERRED]
  frontend/public/icon-512.png → syneco-logo.png

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Déclenchement externe des tâches planifiées sur instance endormie** — deployment_reminders_trigger_token, deployment_cron_job_org, deployment_rappels_echeance, security_sauvegardes_chiffrees, deployment_tournee_idempotente [INFERRED 0.85]
- **Intégrité du plan via webhooks Stripe** — claude_plan_via_webhook_stripe, deployment_stripe_webhook, security_paiement_webhook_stripe, deployment_controle_tarifs_demarrage, deployment_stripe_variables [INFERRED 0.85]
- **Règles de vérification responsive** — claude_verification_mobile_ordinateur, claude_aucun_debordement_horizontal, claude_empiler_flex_col_mobile, claude_min_w_0_truncate, claude_point_de_rupture_sm [EXTRACTED 1.00]
- **Documentation de conformité RGPD de SYNeco** — docs_contrat_sous_traitance, docs_procedure_violation_donnees, docs_registre_des_traitements [INFERRED 0.85]
- **Mise en service du dépôt par e-mail (DNS, Brevo, variables Render)** — docs_depot_par_email_mx_records, docs_depot_par_email_brevo_inbound_parsing, docs_depot_par_email_webhook_reception, docs_depot_par_email_inbound_domain, docs_depot_par_email_inbound_webhook_key, docs_depot_par_email_brevo_api_key [EXTRACTED 1.00]
- **Flux de notification d'une violation** — docs_procedure_violation_donnees_premieres_heures, docs_procedure_violation_donnees_delai_72h, docs_procedure_violation_donnees_notification_cnil, docs_procedure_violation_donnees_information_personnes, docs_procedure_violation_donnees_registre_violations [EXTRACTED 1.00]
- **Application de l'identité visuelle SYNeco** — frontend_design_reference_syneco_brand_guide_charte_syneco, frontend_design_reference_syneco_brand_guide_design_tokens, frontend_design_reference_syneco_brand_guide_syneco_logo_icon, frontend_design_reference_syneco_dashboard_mockup_dashboard_mockup, frontend_design_reference_syneco_login_mockup_login_page_mockup [INFERRED 0.95]
- **Offres tarifaires SYNeco** — frontend_index_offer_gratuit, frontend_index_offer_particulier_premium, frontend_index_offer_professionnel [EXTRACTED 1.00]
- **Référencement et aperçu des liens** — frontend_index_open_graph_meta, frontend_index_schema_org_structured_data, frontend_public_robots_robots_txt, frontend_public_robots_sitemap [INFERRED 0.85]
- **SYNeco PWA / browser icon set** — frontend_public_apple_touch_icon_icon, frontend_public_icon_192_icon, frontend_public_icon_512_icon, frontend_public_icon_maskable_512_icon, frontend_public_favicon_favicon [INFERRED 0.85]

## Communities (114 total, 31 thin omitted)

### Community 0 - "Tableau de bord & échéances UI"
Cohesion: 0.07
Nodes (47): Compteur(), buildMonthGrid(), DAY_LABEL, DeadlineCalendar(), selectDate(), DeadlineCalendarProps, MONTH_LABEL, priorityDot (+39 more)

### Community 1 - "Routage & pages app"
Cohesion: 0.07
Nodes (47): CHEMINS_MESURABLES, Mesure(), Administration(), Chiffre(), JOUR_COURT, LIBELLES_PLANS, Clients(), ClientsProps (+39 more)

### Community 2 - "Pages publiques & légales"
Cohesion: 0.08
Nodes (40): AmbientBackground(), AmbientBackgroundProps, BrandLogo(), BrandLogoProps, LegalPageShell(), LegalPageShellProps, DATE_LONGUE, OutilResiliation() (+32 more)

### Community 3 - "Dépendances dev backend"
Cohesion: 0.05
Nodes (55): author, description, devDependencies, eslint@^9.18.0, eslint-config-prettier@^10.0.1, @eslint/eslintrc@^3.2.0, jest@^30.0.0, @nestjs/cli@^11.0.0 (+47 more)

### Community 4 - "Scanner de documents"
Cohesion: 0.08
Nodes (45): CornerAdjuster(), appliquer(), deplacer(), positionRelative(), CornerAdjusterProps, DEFAUT, LIBELLES, DocumentScanner() (+37 more)

### Community 5 - "Signatures fichiers & e-mail"
Cohesion: 0.08
Nodes (17): commencePar(), SIGNATURES, typeReel(), ALLOWED_MIME_TYPES, MAX_FILE_SIZE_BYTES, adressePour(), domaineDeDepot(), jetonDansAdresse() (+9 more)

### Community 6 - "Catégories de documents"
Cohesion: 0.07
Nodes (27): categorie(), CATEGORIES, DescriptionCategorie, DepotParEmail(), SelecteurCategorie(), ALLOWED_MIME_TYPES, BilanDepot, Documents() (+19 more)

### Community 7 - "Contrôleur échéances & priorité"
Cohesion: 0.08
Nodes (7): computeDeadlinePriority(), DeadlinePriority, DeadlinesController, DeadlinesService, withPriority(), CreateDeadlineDto, UpdateDeadlineDto

### Community 8 - "Module entreprise"
Cohesion: 0.07
Nodes (9): class-validator@^0.15.1, @nestjs/mapped-types@^2.1.1, CompanyController, CompanyService, CreateCompanyDto, UpdateCompanyDto, CreateInvoiceDto, class-validator (+1 more)

### Community 9 - "CI GitHub Actions"
Cohesion: 0.05
Nodes (40): defaults, env, runs-on, services, steps, run, DATABASE_URL, FRONTEND_ORIGIN (+32 more)

### Community 10 - "Layout & navigation"
Cohesion: 0.08
Nodes (28): ExporterMesDonnees(), groupeAdmin, GroupeNav, Layout(), LayoutProps, navGroups, NotificationBell(), NotificationBellProps (+20 more)

### Community 11 - "Modules NestJS racine"
Cohesion: 0.10
Nodes (12): BillingModule, BriefingModule, ClientsModule, AllExceptionsFilter, CompanyModule, DeadlinesModule, InvoicesModule, MailModule (+4 more)

### Community 12 - "Client API frontend"
Cohesion: 0.06
Nodes (11): App(), addDocument(), deleteDocument(), followPendingAnalysis(), handleLogin(), loadData(), refreshPlanUsage(), restoreSession() (+3 more)

### Community 13 - "Dépendances frontend"
Cohesion: 0.07
Nodes (36): dependencies, lucide-react@^1.31.0, react@^19.2.8, react-dom@^19.2.8, react-router-dom@^7.18.2, @vercel/analytics@^2.0.1, devDependencies, oxlint@^1.75.0 (+28 more)

### Community 14 - "Accueil & FAQ"
Cohesion: 0.10
Nodes (30): FAQ, Question, IllustrationCadrage(), IllustrationHausse(), IllustrationLecture(), IllustrationRappels(), IllustrationActions(), IllustrationDepotEmail() (+22 more)

### Community 15 - "Module clients"
Cohesion: 0.09
Nodes (4): ClientsController, ClientsService, CreateClientDto, UpdateClientDto

### Community 16 - "Sauvegardes (backup)"
Cohesion: 0.09
Nodes (5): BackupController, BackupDepot, BackupModule, BackupService, modele()

### Community 17 - "Briefing UI & actions"
Cohesion: 0.09
Nodes (26): Briefing(), ListePoints(), Point(), styles, CarteAction(), styles, Etat, ModaleLettre() (+18 more)

### Community 18 - "Recherche backend"
Cohesion: 0.08
Nodes (10): SearchQueryDto, SearchController, SearchModule, MOTS_VIDES, replier(), SEARCH_SCHEMA, SearchAnswer, SearchHit (+2 more)

### Community 19 - "Charte & maquettes SYNeco"
Cohesion: 0.10
Nodes (29): Charte SYNeco, Typographie Poppins (400/500/600/700), Renommage PILOT → SYNeco, Icône logo SYNeco (feuille-sync, SVG), Wordmark SYN + eco, Halos discrets de fond (dashboard), Maquette tableau de bord SYNeco, Barre de navigation (Dashboard, Documents, Échéances, Contrats, Notifications, Déconnexion) (+21 more)

### Community 20 - "Service documents & lettres IA"
Cohesion: 0.11
Nodes (5): DraftedLetter, LetterKind, DocumentsService, CreateDocumentDto, UpdateDocumentDto

### Community 21 - "Dépendances prod backend"
Cohesion: 0.07
Nodes (30): dependencies, @aws-sdk/client-s3@3.1108.0, bcryptjs@^3.0.3, helmet@^8.3.0, @nestjs/common@^11.0.1, @nestjs/config@^4.0.4, @nestjs/jwt@^11.0.2, @nestjs/passport@^11.0.5 (+22 more)

### Community 22 - "Tests e2e"
Cohesion: 0.15
Nodes (10): PDF, EXECUTABLE, PDF, cleanupUsers(), createTestApp(), setPlan(), setRole(), @nestjs/common (+2 more)

### Community 23 - "Contrôleur santé app"
Cohesion: 0.10
Nodes (7): AppController, AppService, PrismaModule, adapter, PrismaService, PushPayload, PushSubscriptionInput

### Community 24 - "Module factures"
Cohesion: 0.11
Nodes (3): UpdateInvoiceDto, InvoicesController, InvoicesService

### Community 25 - "Config TypeScript backend"
Cohesion: 0.07
Nodes (27): compilerOptions, rootDir, exclude, extends, compilerOptions, allowSyntheticDefaultImports, baseUrl, declaration (+19 more)

### Community 26 - "Garde JWT & utilisateur courant"
Cohesion: 0.24
Nodes (5): CurrentUser, JwtAuthGuard, PlanFeatureGuard, REQUIRES_FEATURE_KEY, RequiresFeature()

### Community 28 - "Base32 & TOTP"
Cohesion: 0.13
Nodes (21): decoderBase32(), encoderBase32(), RFC-4648, VECTEURS, RFC-4648, CHIFFRES, codePour(), memeCode() (+13 more)

### Community 30 - "Restauration de sauvegarde"
Cohesion: 0.13
Nodes (18): @nestjs/schedule@^6.1.3, @prisma/adapter-pg@^7.9.1, main(), modele(), ranimerLesDates(), TABLES, chiffrementDisponible(), chiffrer() (+10 more)

### Community 31 - "Tarifs & config des plans"
Cohesion: 0.19
Nodes (19): ControleTarif, INTERVALLE_STRIPE, StatutTarif, BILLING_INTERVALS, BillingInterval, FEATURE_LABELS, intervalForStripePriceId(), isBillingInterval() (+11 more)

### Community 32 - "Extraction IA"
Cohesion: 0.13
Nodes (8): AiExtractionService, DOCUMENT_TYPES, EXTRACTION_SCHEMA, AiLetterService, LETTER_SCHEMA, LetterFacts, AiService, ResultatResiliation

### Community 33 - "Module contrats"
Cohesion: 0.15
Nodes (4): ContractsModule, ContractsService, CreateContractDto, UpdateContractDto

### Community 34 - "Règles d'extraction regex"
Cohesion: 0.09
Nodes (20): AMOUNT_NEEDLES, AMOUNT_PHRASES, AMOUNT_REGEX, CATEGORY_KEYWORDS, DOCUMENT_DATE_NEEDLES, DOCUMENT_DATE_PHRASES, DUE_DATE_NEEDLES, DUE_DATE_PHRASES (+12 more)

### Community 35 - "Module & service auth"
Cohesion: 0.16
Nodes (10): AuthModule, JwtPayload, JwtPayload, JwtStrategy, monter(), UsersModule, UsersService, bcryptjs (+2 more)

### Community 36 - "Administration"
Cohesion: 0.13
Nodes (5): AdminController, AdminGuard, AdminModule, AdminService, StatistiquesAdmin

### Community 37 - "DTO de connexion"
Cohesion: 0.14
Nodes (6): LoginDto, RefreshDto, RegisterDto, ActiverDeuxiemeFacteurDto, ConnexionDeuxiemeFacteurDto, RetirerDeuxiemeFacteurDto

### Community 38 - "Chiffrement 2FA"
Cohesion: 0.18
Nodes (7): chiffrementDisponible(), chiffrer(), cle(), dechiffrer(), PreparationDeuxiemeFacteur, RFC-6238, TwoFactorService

### Community 39 - "Service facturation Stripe"
Cohesion: 0.13
Nodes (3): BillingService, paiementAFinir(), monter()

### Community 41 - "Résumé hebdomadaire"
Cohesion: 0.14
Nodes (5): DigestRunSummary, LUNDI, POINT, WeeklyDigestService, RemindersController

### Community 42 - "Rappels d'échéance"
Cohesion: 0.21
Nodes (13): daysUntil(), formatDueDate(), REMINDER_OFFSETS, reminderMessage(), reminderOffsetFor(), startOfDay(), DeadlineToNotify, RecipientToNotify (+5 more)

### Community 43 - "Détection de récurrences"
Cohesion: 0.17
Nodes (15): arrondir(), Cadence, CADENCES, clefFournisseur(), detecterRecurrences(), FaitsDocument, hausseNotable(), jourIso() (+7 more)

### Community 44 - "Config TS frontend app"
Cohesion: 0.10
Nodes (19): compilerOptions, allowArbitraryExtensions, allowImportingTsExtensions, erasableSyntaxOnly, jsx, lib, module, moduleDetection (+11 more)

### Community 45 - "Scripts npm backend"
Cohesion: 0.11
Nodes (19): scripts, backup, build, comparer-modeles, format, lint, postinstall, rappels (+11 more)

### Community 47 - "Doc sécurité"
Cohesion: 0.12
Nodes (15): Chiffrement AES-256-GCM, Mots de passe en empreinte bcrypt (coût 10), Codes de secours (10, bcrypt), Contrôle d'accès IDOR/BOLA filtré par propriétaire, Sécurité de SYNeco, Filtre global d'exceptions et journaux sans données sensibles, Jetons d'accès (15 min) et de renouvellement (7 j), Limitation de débit par IP (+7 more)

### Community 48 - "Prisma & seed"
Cohesion: 0.14
Nodes (11): dotenv@^17.4.2, prisma@^7.9.1, adapter, prisma, main(), pruneOldBackups(), resolvePgDump(), timestamp() (+3 more)

### Community 51 - "Réglages des rappels UI"
Cohesion: 0.24
Nodes (13): ReminderSettings(), handleTogglePush(), Row(), RowProps, pushApi, currentSubscription(), decodePublicKey(), deviceLabel() (+5 more)

### Community 52 - "Recherche UI"
Cohesion: 0.17
Nodes (14): describeHit(), kindLabels, safeDate(), Search(), choisir(), handleSubmit(), lancer(), typeLabels (+6 more)

### Community 53 - "Config TS node"
Cohesion: 0.12
Nodes (16): compilerOptions, allowImportingTsExtensions, erasableSyntaxOnly, lib, module, moduleDetection, noEmit, noFallthroughCasesInSwitch (+8 more)

### Community 54 - "Avis de reconduction"
Cohesion: 0.19
Nodes (6): RenewalNoticeService, ResumeAvisReconduction, monter(), appUrl(), escapeHtml(), renewalNoticeEmail()

### Community 55 - "Pré-rendu pages résiliation"
Cohesion: 0.12
Nodes (9): ajouts, chemin, contrats, DIST, gabarit, ICI, plan, prestataires (+1 more)

### Community 56 - "Banc de comparaison modèles IA"
Cohesion: 0.18
Nodes (13): @anthropic-ai/sdk@^0.116.0, Attendu, DocumentEpreuve, DOCUMENTS, centimes(), CHAMPS, equivalent(), interroger() (+5 more)

### Community 57 - "Modules IA & analyse"
Cohesion: 0.19
Nodes (5): AiModule, AnalysisModule, DocumentsModule, InboundModule, ResiliationModule

### Community 58 - "Partages publics"
Cohesion: 0.22
Nodes (3): PublicSharesController, SharesModule, SharesService

### Community 59 - "Résiliation & extraction"
Cohesion: 0.30
Nodes (3): ExtractedFields, ResiliationService, monter()

### Community 61 - "Service briefing"
Cohesion: 0.23
Nodes (9): Briefing, composerBriefing(), EntreesBriefing, formatEuros(), jourSeul(), pluriel(), PointBriefing, MAINTENANT (+1 more)

### Community 62 - "Icônes & logo"
Cohesion: 0.18
Nodes (14): Apple Touch Icon (SYNeco logo, green cycle arrows + document + leaf), SYNeco brand palette (dark teal #0B2E2F/#12514F, green #2F8F6F→#5FDB92, mint #EAF6EF), SYNeco favicon (SVG badge), PWA icon 192px (SYNeco logo), PWA icon 512px (SYNeco logo), PWA maskable icon 512px (logo with safe-zone padding), syneco.pro, Free up to 10 documents, no commitment (sans engagement) (+6 more)

### Community 63 - "Double authentification UI"
Cohesion: 0.19
Nodes (9): DoubleAuthentification(), reinitialiser(), retirer(), Etape, laDate(), Securite(), deuxFacteursApi, EtatDeuxiemeFacteur (+1 more)

### Community 64 - "DTO abonnement push"
Cohesion: 0.23
Nodes (5): class-transformer@^0.5.1, PushKeysDto, SubscribePushDto, UnsubscribePushDto, class-transformer

### Community 65 - "Gabarit e-mail hebdo"
Cohesion: 0.24
Nodes (9): appUrl(), COULEURS, digestSubject(), escapeHtml(), weeklyDigestEmail(), envoiDu(), estLundi(), LUNDI (+1 more)

### Community 66 - "Stockage local & S3"
Cohesion: 0.24
Nodes (3): UPLOAD_ROOT, StorageModule, StoredFile

### Community 67 - "Procédure de violation RGPD"
Cohesion: 0.18
Nodes (13): Mesures de sécurité non en place (pas de 2FA, pas de chiffrement applicatif, pas d'antivirus, pas d'audit externe), SECURITY.md, Procédure en cas de violation de données, Articles 33 et 34 du RGPD, Délai de notification de 72 heures, Information des personnes concernées (risque élevé, art. 34), Modèle de message aux utilisateurs, Notification à la CNIL (téléservice) (+5 more)

### Community 68 - "Dépôt par e-mail (doc)"
Cohesion: 0.17
Nodes (8): Dépôt de documents par e-mail — mise en service, BREVO_API_KEY, DNS chez Gandi, INBOUND_DOMAIN, Enregistrements MX inbound1/inbound2.sendinblue.com, Sous-domaine depot.syneco.pro, Vérification du type réel par signature du contenu, Traitement 2 — Conservation et lecture des documents

### Community 70 - "Vue d'ensemble projet"
Cohesion: 0.18
Nodes (11): Composant ARemplir, Cloudflare R2 (stockage des documents), Pages légales (/mentions-legales, /confidentialite, /cgv), Stripe (paiements), SYNeco (application de gestion documentaire), Franchise en base de TVA (article 293 B du CGI), ANTHROPIC_API_KEY (extraction IA, repli heuristique), Cloudflare R2 (stockage S3-compatible) (+3 more)

### Community 71 - "Contrat de sous-traitance"
Cohesion: 0.20
Nodes (10): Contrat de sous-traitance — Annexe RGPD, Article 28 du RGPD (sous-traitance), Audit documentaire annuel (pas d'audit sur site), Loïc Vincent (VincentLV), éditeur, Module de facturation, Notification de violation au Client sous 48 heures, Transferts hors UE (clauses contractuelles types), Violation touchant les clients d'un utilisateur professionnel (48 h) (+2 more)

### Community 72 - "Registre des traitements"
Cohesion: 0.17
Nodes (11): Tableau de diagnostic (journaux Render), Empreintes de mots de passe bcrypt, Formes de violation : confidentialité, intégrité, disponibilité, Registre des activités de traitement — SYNeco, Traitement 4 — Analyse automatisée par IA (Anthropic), Article 30 du RGPD, Traitement 1 — Gestion des comptes utilisateurs, Traitement 8 — Journaux techniques et sécurité (+3 more)

### Community 74 - "Point d'entrée & rappels"
Cohesion: 0.24
Nodes (6): @nestjs/core@^11.0.1, AppModule, assertRequiredEnvVars(), bootstrap(), REQUIRED_ENV_VARS, @nestjs/core

### Community 75 - "Doc backend NestJS"
Cohesion: 0.24
Nodes (7): NestJS Devtools, NestJS Mau (déploiement AWS), NestJS TypeScript starter, Scripts npm (start, start:dev, start:prod, test, test:e2e, test:cov), Backend NestJS/Prisma/PostgreSQL Neon (Render), prisma migrate deploy, Render / Railway (hébergement backend)

### Community 76 - "Service OCR"
Cohesion: 0.27
Nodes (4): IMAGE_MIME_TYPES, OcrResult, OcrService, OcrWorker

### Community 79 - "Déploiement frontend Vercel"
Cohesion: 0.20
Nodes (8): Frontend React/TypeScript/Vite/Tailwind v4 (Vercel), FRONTEND_ORIGIN / CORS, Vercel (hébergement frontend), VITE_API_URL, Oxlint (règles type-aware, .oxlintrc.json), @vitejs/plugin-react (Oxc) / plugin-react-swc (SWC), Template React + TypeScript + Vite, helmet, CORS liste blanche, ValidationPipe

### Community 80 - "Config ESLint"
Cohesion: 0.22
Nodes (8): @eslint/js@^9.18.0, eslint-plugin-prettier@^5.2.2, globals@^17.0.0, typescript-eslint@^8.20.0, @eslint/js, eslint-plugin-prettier, globals, typescript-eslint

### Community 81 - "Service e-mail"
Cohesion: 0.22
Nodes (4): nodemailer@^9.0.5, MailMessage, MailService, nodemailer

### Community 82 - "Config Jest"
Cohesion: 0.22
Nodes (9): jest, collectCoverageFrom, coverageDirectory, moduleFileExtensions, rootDir, testEnvironment, testRegex, transform (+1 more)

### Community 84 - "Facturation Stripe (doc)"
Cohesion: 0.25
Nodes (5): BillingService, Formule annuelle (49,90 € Premium, 199 € Pro), Portail client Stripe, Variables Stripe (STRIPE_SECRET_KEY, WEBHOOK_SECRET, PRICE_*), Webhook Stripe /billing/webhook

### Community 85 - "Rappels & cron (doc)"
Cohesion: 0.22
Nodes (8): npm run backup, cron-job.org (déclenchement externe), Rappels d'échéance par e-mail (tournée quotidienne 8 h), REMINDERS_TRIGGER_TOKEN et POST /rappels/executer, SMTP / Brevo (e-mails transactionnels), BACKUP_KEY, npm run restaurer, Sauvegardes logiques chiffrées nocturnes (3 h)

### Community 86 - "Vérification des tarifs"
Cohesion: 0.29
Nodes (4): estTarifInexistant(), controler(), monter(), stripePriceEnvVar()

### Community 92 - "Sous-traitants ultérieurs"
Cohesion: 0.25
Nodes (8): Cloudflare, Inc., Neon (Databricks, Inc.), Render Services, Inc., Sous-traitants ultérieurs (préavis de 30 jours), Stripe, Vercel Inc., Violation chez un prestataire, Liste des sous-traitants (dont Anthropic PBC)

### Community 96 - "Infra & monitoring"
Cohesion: 0.29
Nodes (7): CI GitHub Actions (.github/workflows/ci.yml), Guide de déploiement en production (Phase 12), GET /health, Notifications push VAPID, Postgres managé (Neon, Supabase), UptimeRobot (monitoring), Notifications push chiffrées (VAPID)

### Community 97 - "Config Nest CLI"
Cohesion: 0.33
Nodes (5): collection, compilerOptions, deleteOutDir, $schema, sourceRoot

### Community 98 - "Intercepteur de logs"
Cohesion: 0.33
Nodes (3): rxjs@^7.8.1, LoggingInterceptor, rxjs

### Community 103 - "Brevo & webhook entrant"
Cohesion: 0.33
Nodes (6): Brevo (Sendinblue SAS), Brevo Inbound parsing, INBOUND_WEBHOOK_KEY, Webhook /depot-email/reception, En-tête x-depot-cle, Traitement 3 — Rappels d'échéance

### Community 104 - "Config Oxlint"
Cohesion: 0.33
Nodes (5): plugins, rules, react/only-export-components, react/rules-of-hooks, $schema

### Community 105 - "Scripts autorisés npm"
Cohesion: 0.40
Nodes (5): allowScripts, prisma@7.9.1, @prisma/engines@7.9.1, tesseract.js@7.0.0, unrs-resolver@1.12.2

### Community 109 - "Clés VAPID"
Cohesion: 0.50
Nodes (3): web-push@^3.6.7, { publicKey, privateKey }, web-push

## Knowledge Gaps
- **67 isolated node(s):** `RFC-4648`, `RFC-4648`, `RFC-6238`, `RFC-6238`, `RFC-4226` (+62 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 767 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **31 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `@nestjs/common` connect `Tests e2e` to `Dépendances dev backend`, `Signatures fichiers & e-mail`, `Contrôleur échéances & priorité`, `Module entreprise`, `Modules NestJS racine`, `Module clients`, `Sauvegardes (backup)`, `Recherche backend`, `Service documents & lettres IA`, `Dépendances prod backend`, `Contrôleur santé app`, `Garde JWT & utilisateur courant`, `Restauration de sauvegarde`, `Tarifs & config des plans`, `Extraction IA`, `Module contrats`, `Règles d'extraction regex`, `Module & service auth`, `Administration`, `DTO de connexion`, `Chiffrement 2FA`, `Résumé hebdomadaire`, `Rappels d'échéance`, `Détection de récurrences`, `Avis de reconduction`, `Modules IA & analyse`, `Partages publics`, `Service briefing`, `Stockage local & S3`, `Garde de plan & fonctionnalités`, `Point d'entrée & rappels`, `Service OCR`, `Service e-mail`, `Budget IA`, `Intercepteur de logs`?**
  _High betweenness centrality (0.188) - this node is a cross-community bridge._
- **What connects `RFC-4648`, `RFC-4648`, `RFC-6238` to the rest of the system?**
  _67 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Tableau de bord & échéances UI` be split into smaller, more focused modules?**
  _Cohesion score 0.06526806526806526 - nodes in this community are weakly interconnected._
- **Why does `CurrentUserPayload` connect `Contrôleur auth & 2FA` to `Signatures fichiers & e-mail`, `Contrôleur échéances & priorité`, `Module entreprise`, `Module clients`, `Recherche backend`, `Module factures`, `Garde JWT & utilisateur courant`, `Contrôleur documents`, `Tarifs & config des plans`, `Module contrats`, `Administration`, `DTO de connexion`, `Notifications push`, `Préférences de notification`, `Contrôleur contrats`, `Contrôleur facturation`, `Contrôleur partages`, `Suppression de compte`, `Contrôleur utilisateurs`?**
  _High betweenness centrality (0.057) - this node is a cross-community bridge._
- **Should `Routage & pages app` be split into smaller, more focused modules?**
  _Cohesion score 0.06939890710382514 - nodes in this community are weakly interconnected._
- **Why does `CurrentUser` connect `Garde JWT & utilisateur courant` to `Signatures fichiers & e-mail`, `Contrôleur échéances & priorité`, `Module entreprise`, `Module clients`, `Recherche backend`, `Module factures`, `Contrôleur auth & 2FA`, `Contrôleur documents`, `Tarifs & config des plans`, `Module contrats`, `DTO de connexion`, `Notifications push`, `Préférences de notification`, `Contrôleur contrats`, `Contrôleur facturation`, `Contrôleur partages`, `Suppression de compte`, `Contrôleur utilisateurs`?**
  _High betweenness centrality (0.053) - this node is a cross-community bridge._
- **Should `Pages publiques & légales` be split into smaller, more focused modules?**
  _Cohesion score 0.07514124293785311 - nodes in this community are weakly interconnected._