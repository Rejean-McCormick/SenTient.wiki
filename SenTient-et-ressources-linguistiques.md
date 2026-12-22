# SenTient — SenTient et les ressources linguistiques

**Cible candidate — 21 décembre 2026.** Compréhension linguistique et composition sémantique candidate; ne possède ni le dictionnaire ni le canon.

## État actuel

RC3 : prototype historique OpenRefine/OpenTapioca/Solr/Falcon/Java/DuckDB; `src/main.py` utilise des modèles appris. `src/candidate_export.py` exporte des observations non canoniques. Audit de refonte du 21 décembre présent. Pack 01 : 19 tests et 36 cas contrôlés rapportés; Pack 02 GF réel FR/EN non attesté dans ce snapshot.

## Orientation de développement

Priorité U2b : exécuter le Pack 02 déjà préparé, en réutilisant GF 3.12 local si opérationnel; conserver les AST et toutes les analyses, indiquer limite/coupure. Pas de modèle appris dans le profil strict. Le prototype RC3 demeure documenté comme historique/compatibilité, pas comme dépendance obligatoire.

U3 : unification des AST GF et cadres WordNet/VerbNet (rôles, ordre sémantique, portée, polarité, temps, modalité, quantité, coréférence). Garder la structure intermédiaire neutre, les ambiguïtés et diagnostics. Ne pas transformer un nom inconnu en KQ. Les fonctions lexicales ne sont pas des QID; WN3.1 doit être explicitement distingué des offsets WN3.0 et des ILI.

U4 : consommer diK pour les formes/sens/candidats et Skope pour les données structurées nécessaires à la résolution. Le moteur ne reconstruit aucun index massif. U5 : sortie candidate typée adaptée au propriétaire, contrôles Kit/Framework, aller-retour avec SemantiK sur des comparaisons de sens (pas égalité de chaînes). U6 : qualification indépendante; U7 : exploitation. Pour une entrée hors grammaire, signaler non-couverture et conserver texte/spans, sans inventer une proposition.

## Navigation humain / IA

Le wiki résume les responsabilités; les règles d'AGENTS, pins et documents propriétaires du dépôt prévalent. Lire `Docs/SENTIENT_LINGUISTIC_INTEGRATION.md` et `Docs/ai/SENTIENT_LINGUISTIC_NAVIGATION.md` dans `Rejean-McCormick/SenTient` (résoudre la racine via C0), puis la référence transversale `kOA-Digital-Ecosystem : docs/2-Technical-Reference/40-integration/multilingual/SENTIENT_LINGUISTIC_ARCHITECTURE.md`. Pas de modification de contrat, ni de publication/activation ni d’admission de connaissance depuis cette page. Préserver les alternatives, les statuts de preuve et la séparation des identités. SenTient strict ne recourt pas à un modèle entraîné à l'exécution; GF réel Pack 02 non encore attesté pour SenTient.

Retour à [[Home]].
