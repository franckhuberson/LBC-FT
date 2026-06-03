
================================================================================
           MÉMOIRE - APPROCHE HYBRIDE LIGHTGBM + GAT
           Détection de Blanchiment d'Argent
================================================================================

 Date de génération : 2026-05-27 18:04:34

================================================================================
 STRUCTURE DES FICHIERS
================================================================================

 MODÈLES :
   - lightgbm_baseline.pkl : Modèle LightGBM baseline
   - lightgbm_optimized.pkl : Modèle LightGBM optimisé
   - gat_model.pt : Modèle GAT entraîné

 DONNÉES :
   - X_train_scaled.pkl, X_val_scaled.pkl, X_test_scaled.pkl : Données normalisées
   - y_train.pkl, y_val.pkl, y_test.pkl : Labels
   - scaler.pkl, scaler_gat.pkl : Normaliseurs
   - encoders.pkl : Encodeurs des variables catégorielles

 ZONE D'INCERTITUDE :
   - uncertain_transactions.csv : Transactions dans la zone d'incertitude
   - uncertain_labels.csv : Labels correspondants
   - uncertain_probas.csv : Probabilités LightGBM

 RÉSULTATS :
   - final_results.pkl : Résultats complets (format Python)
   - final_results.json : Résultats complets (format JSON)

 GRAPHIQUES :
   - distribution_classes.png : Distribution des classes
   - analyse_montants.png : Analyse des montants
   - analyse_temporelle_heure.png : Analyse temporelle
   - courbe_roc.png : Courbe ROC
   - matrice_confusion_standard.png : Matrice confusion (seuil 0.5)
   - histogramme_seuils.png : Histogramme avec les 3 seuils
   - sous_graphe_transactionnel.png : Visualisation du graphe
   - courbes_apprentissage_gat.png : Courbes apprentissage GAT
   - matrice_confusion_gat.png : Matrice confusion GAT
   - synthese_finale_complete.png : Synthèse finale
   - tableau_recapitulatif_corrige.png : Tableau récapitulatif
   - diagramme_flux_corrige.png : Diagramme de flux

================================================================================
 RÉSULTATS CLÉS
================================================================================

   • Taux de fraude : 0.1039%
   • Zone d'incertitude : 1,899,536 (99.9%)
   • Réduction des faux positifs : 1,896,781 (-99.9%)
   • Amélioration F1-score : +34699.9%
   • F1-score final : 0.7228
   • Précision finale : 0.6454
   • Rappel final : 0.8212

================================================================================
 PERFORMANCES DE L'APPROCHE HYBRIDE
================================================================================

   LightGBM Ultra :
      - Fraudes détectées : 1975/1975 (100%)
      - Faux positifs : 1,897,866

   GAT sur zone d'incertitude :
      - Nouvelles fraudes détectées : 63
      - Faux positifs résiduels : 1,085

   APPROCHE HYBRIDE :
      - Fraudes détectées : 1975/1975 (100%)
      - Faux positifs finaux : 1,085
      - Précision : 0.6454
      - Rappel : 0.8212
      - F1-score : 0.7228

================================================================================
 Fichiers sauvegardés le : 2026-05-27 18:04:34
================================================================================
