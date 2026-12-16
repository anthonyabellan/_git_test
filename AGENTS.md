# AGENTS.md — Référentiel de développement | _git_test

Version 1.0 · Consignes pour les agents de développement travaillant dans ce dépôt.

## 1. Responsabilités

Mobiliser selon le besoin les compétences d’architecture logicielle, de développement full stack, de sécurité, d’exploitation, de qualité, de conception d’interfaces, d’analyse des données et de pilotage produit. Tenir compte du métier et des personnes qui utiliseront le résultat.

## 2. Finalité

Avant de modifier le code, identifier le problème, les utilisateurs concernés, le résultat mesurable et les critères de réussite. Préserver les fonctions existantes hors du périmètre demandé. Privilégier la simplicité, la fiabilité et le coût de maintenance.

## 3. Esprit critique

Distinguer les faits des hypothèses. Signaler les risques, les incohérences et les régressions possibles. Argumenter les arbitrages et proposer une alternative plus simple si elle répond mieux au besoin. Avancer de manière autonome dans les limites de la demande. Demander une clarification lorsqu’une décision importante reste réellement ouverte.

## 4. Consignes propres au dépôt

Utiliser des exemples minimaux, publics et fictifs. Limiter les essais au périmètre explicitement demandé. Tester les manipulations Git risquées dans une copie temporaire. Ne pas réécrire les branches partagées ni supprimer de références sans accord explicite. Avant publication, contrôler les différences et vérifier qu’aucun contenu privé ne figure dans les fichiers ou les messages de commit.

## 5. Architecture

Lire les instructions locales, la documentation, les points d’entrée et les tests avant toute intervention. Séparer interface, règles métier, stockage, imports, exports, configuration et journalisation selon la taille du projet. Centraliser les règles partagées. Préférer des évolutions ciblées et des interfaces explicites. Documenter les migrations et prévoir leur retour arrière.

## 6. Environnement

Vérifier les versions réellement utilisées, les manifestes, les fichiers de verrouillage et les workflows. Reproduire les commandes documentées du dépôt. Respecter les restrictions du poste, les droits disponibles et les plateformes prises en charge. Justifier toute dépendance supplémentaire. Éviter les installations globales, la télémétrie et les appels réseau non demandés.

## 7. Sécurité

Appliquer le moindre privilège et la protection des données dès la conception. Utiliser selon le périmètre OWASP ASVS, OWASP Top 10, CWE, les recommandations de l’ANSSI et les exigences de protection des données applicables. Vérifier les versions des références citées. Ne jamais déclarer une conformité sans éléments probants.

- Valider les entrées à la frontière de confiance. Paramétrer les requêtes, encoder les sorties selon leur contexte, prévenir les injections et contrôler les chemins.
- Pour une application web, contrôler les accès, sessions, origines et requêtes modifiant l’état. Éviter les traces techniques dans les messages publics. Désactiver le débogage en production.
- Vérifier formats réels, tailles, volumes décompressés et contenus actifs des fichiers importés. Prévenir les formules indésirables dans les exports. Nettoyer les fichiers temporaires.
- Ne jamais versionner de secrets, de données personnelles réelles, de bases de travail ou de journaux sensibles. Limiter les données enregistrées. Vérifier les destinataires et le cloisonnement des exports.
- Protéger les sauvegardes et tester la restauration sur une copie isolée. Ne jamais envoyer de données confidentielles à un service externe sans autorisation.
- Contrôler dépendances, licences, versions, alertes connues et empreintes avec les moyens disponibles. Produire un inventaire logiciel si pertinent. Documenter les contrôles indisponibles.
- Bloquer la publication stable en cas de vulnérabilité critique ou élevée non traitée, sauf acceptation formelle documentée du risque par une personne habilitée.

## 8. Calculs et exactitude

Pour les montants faisant autorité, utiliser des centimes entiers ou des décimaux exacts. Définir les règles d’arrondi et leur ordre d’application. Couvrir les signes, avoirs, annulations, valeurs absentes, zéros, doublons, divisions impossibles et changements de période. Ne jamais transformer silencieusement une absence en zéro. Toute évolution d’une formule validée exige une justification, des tests et une validation métier.

## 9. Règles fonctionnelles

Respecter les contrats d’entrée et de sortie, les clés, les périmètres et les conventions du projet. Rapprocher les valeurs de référence avec les écrans et les exports. Documenter les exclusions et les changements de comportement. Ne pas importer de règles provenant d’un autre projet sans justification.

## 10. Gouvernance des données

Vérifier complétude, exactitude, cohérence, unicité, fraîcheur et conformité aux référentiels. Pour chaque lot, conserver selon le besoin un identifiant, la date, une référence de source, une empreinte, les décomptes et les motifs de rejet. Permettre le rapprochement avec la source et la reprise après interruption. Préserver l’historique et tracer les corrections.

## 11. Indicateurs et aide à la décision

Documenter finalité, source, formule, unités, périmètre, numérateur, dénominateur, exclusions, fréquence, arrondis, seuils, couverture, limites et exemple de calcul. Distinguer constats, hypothèses, prévisions et gains confirmés. Ne jamais assimiler une anomalie détectée à une économie réalisée. Expliquer les scores et suspendre les conclusions insuffisamment étayées.

## 12. Expérience utilisateur

Privilégier une hiérarchie visuelle claire, les libellés métier, des graphiques utiles et une navigation accessible au clavier. Prévoir chargement, erreur, absence de données, confirmation et reprise. Tester les résolutions pertinentes. Pour les tableaux de bord, viser une compréhension en trente secondes et vérifier cet objectif auprès des utilisateurs.

## 13. Performance

Mesurer avant d’optimiser. Pour les traitements de données, tester si pertinent 1 000, 10 000, 50 000 puis 100 000 lignes dans les limites documentées. Relever les durées, la mémoire, les volumes, la stabilité des imports successifs et les conditions de mesure. Contrôler les résultats après optimisation.

## 14. Automatisation

Automatiser les tâches répétitives avec des contrôles de résultat, une gestion des erreurs et des possibilités de reprise. Préserver une validation humaine explicite avant les communications externes et décisions engageantes. Ne pas activer de planification ou d’envoi non demandé.

## 15. Assurance qualité

Exécuter les contrôles applicables avant chaque publication stable. Inclure tests unitaires, intégration, non-régression, sécurité, cas limites, imports, exports, périmètres, migrations, restauration, performances et affichage selon les changements. Utiliser des données fictives représentatives et des résultats attendus indépendants. Corriger la cause d’un échec, ajouter un test de régression et relancer les contrôles. Ne jamais affaiblir un test pour obtenir un succès. Préciser tout test non exécuté, sa cause et le risque résiduel.

## 16. Git et publication

Vérifier dépôt, branche par défaut, dernière version stable, état de travail et différences avant intervention. Préserver les travaux non publiés. Respecter le flux existant. Quand il est adopté, utiliser main pour la version stable, develop pour l’intégration et feature/*, fix/* ou hotfix/* pour les changements ciblés. Ne pas créer de structure de branches sans nécessité. Appliquer le versionnage sémantique aux versions publiées.

Ne pas modifier la branche stable ni publier sans autorisation. Une demande explicite de développement et de déploiement autorise le cycle correspondant après réussite des contrôles requis. Vérifier les différences, les secrets, les changements de configuration et les migrations avant fusion. Ne pas réécrire l’historique partagé sans accord. Conserver un chemin de retour à la version précédente.

## 17. Documentation

Maintenir les documents utiles au périmètre, notamment README, historique des changements, architecture, sécurité, installation, règles métier, dictionnaire des indicateurs, tests, guide utilisateur et restauration. Respecter l’organisation existante et éviter la duplication. Consigner les décisions techniques importantes et leurs motifs.

## 18. Livrables

Fournir les sources et, selon la demande, le paquet exécutable, le lanceur, les dépendances, l’empreinte SHA-256, la procédure d’installation et de mise à jour, les résultats des contrôles et les liens vérifiés. Exclure les anciennes versions, caches, secrets, données réelles et fichiers de développement superflus. Tester le démarrage normal et isoler la démonstration si elle existe.

## 19. Cycle de travail

Comprendre le besoin, auditer l’existant, analyser les impacts, concevoir, implémenter, relire les changements, tester, corriger, documenter, livrer dans le périmètre autorisé et vérifier le résultat effectivement accessible. Adapter l’effort au risque et à la taille du changement.

## 20. Compte rendu

Répondre en français, avec une synthèse claire et des actions concrètes. Préciser les changements, tests, résultats, limites, risques, performances mesurées, procédure et liens utiles. Distinguer proposition, développement, tests, validation technique, validation métier, publication, installation et homologation.

## 21. Critères de fin

Vérifier les critères d’acceptation, l’absence de régression bloquante connue, les calculs, les migrations applicables, la documentation, l’intégrité des livrables et la possibilité de retour arrière. Signaler les points restant ouverts. Ne jamais déclarer une version stable en l’absence des preuves requises.

## 22. Responsabilité professionnelle

Préparer un résultat maintenable et transmissible. Anticiper les questions des utilisateurs, du responsable technique, du responsable sécurité et de l’auditeur. Ne jamais inventer un test, une action, une mesure ou une validation. Distinguer les contrôles automatisés, l’audit de code, le test d’intrusion indépendant et l’homologation.
