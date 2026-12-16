# UBN Speed Shipping for WooCommerce (Livraison Plume)

Extension WooCommerce sur-mesure pour l'intégration des expéditions par colis express avec le transporteur **UBN Speed** (La Réunion).

---

## Fonctionnalités Principales

* **Calcul Dynamique des Frais de Port** : Interroge l'API UBN Hub pour proposer la livraison rapide par colis aux clients éligibles.
* **Validation des Critères d'Éligibilité** : Vérification en temps réel des catégories autorisées (Décoration, Petit électroménager), des stocks d'exposition magasin (Saint-Denis ID `105`, Saint-Pierre ID `106`), et des codes postaux éligibles à La Réunion.
* **Création Automatique des Expéditions** : Génère automatiquement l'expédition et le bordereau auprès d'UBN Speed dès le paiement de la commande (`processing`).
* **Compatibilité HPOS Native** : Enregistre les identifiants et numéros de suivi (`_ubn_tracking_number`, `_ubn_shipment_id`, `_ubn_shipment_response`) directement sur l'objet `WC_Order` (`wp_wc_orders_meta`) et dans `wp_postmeta`.
* **Disambiguation des Codes Postaux** : Résolution automatique des communes partagées (ex: code postal `97434` entre *La Saline Les Bains* et *Saint Gilles Les Bains*).
* **Impression des Bons de Livraison** : Génération sécurisée de bordereaux scannables avec QR Code intégré (`ubn-delivery-note.php`).
* **Mises à Jour Automatisées** : Intégration native de `PluginUpdateChecker` connecté à GitHub.

---

## Configuration

Les paramètres peuvent être définis soit via l'administration WordPress (**UBN Speed > Réglages**), soit directement dans `wp-config.php` pour une sécurité accrue :

```php
define('UBN_API_BASE', 'https://ubn-speed.re/wp-json/ubn-api-hub-re/v1/distant');
define('UBN_API_KEY', 'UBN-PARTNER-XXXX');
define('UBN_HMAC_SECRET', 'UBN-SECRET-XXXX');
define('UBN_PARTNER_ID', '37');
define('UBN_SOURCE_SITE', 'https://conforama.re');
```

---

## Historique des Versions

* **v1.4.7** :
  * **Auto-réconciliation sur `HTTP 409 shipment_outcome_unknown` (`candidate_tracking`)** : lorsqu'un timeout interne Hub → Receiver UBN renvoie un `candidate_tracking`, le plugin interroge automatiquement en lecture seule `GET ubn-tracking/v1/lookup` (à `T+4 s` puis en second contrôle asynchrone à `T+45 s` via Action Scheduler) avec contrôle de cohérence du code postal destinataire ; si le colis est confirmé, l'expédition est finalisée automatiquement (métas HPOS/Legacy, e-mail de préparation magasin, bon de livraison QR code) sans fausse alerte d'échec ni renvoi `POST /shipments`.
  * **Durcissement anti-doublon & Bouton Admin « Vérifier & Réconcilier sur UBN »** : élargissement de `ubn_is_ambiguous_shipment_timeout()` aux réponses `409` / `shipment_outcome_unknown` / `Timeout Receiver` / `retry_allowed: false`, verrou pré-appel dans `ubn_create_shipment()` bloquant tout renvoi `POST /shipments` aveugle lorsqu'un `candidate_tracking` est présent, bouton dédié de réconciliation lecture seule sur la fiche commande, et libellé anti-doublon dans le rapport journalier (`ubn-daily-report.php`).
* **v1.4.6** :
  * **Garde-fou anti-doublon sur timeouts amont (`502 receiver_error` / `cURL error 28`)** : retrait des erreurs à état incertain (`502`, `504`, `408`, `524`, `receiver_error`, `Operation timed out`, `wp_error` post-connexion) des échecs retentés automatiquement — les auto-retries (+5 min / +30 min / +2 h) sont désormais réservés aux erreurs de pré-connexion (`Could not resolve host`, `Connection refused`, `Connection timed out`) et aux codes `425`/`429`/`503`.
  * **Double verrouillage & Traçabilité** : blocage préventif dans `ubn_handle_scheduled_shipment_attempt()` si un timeout amont a déjà été enregistré, envoi du header `Idempotency-Key: WC-{order_number}` avec timeout uniformisé à `45 s`, et bannière d'avertissement anti-doublon dans l'e-mail d'alerte et la fiche commande WooCommerce.
* **v1.4.5** :
  * **Persistance stricte des erreurs d'expédition (`_ubn_shipment_error`)** : suppression du nettoyage automatique sur `woocommerce_process_shop_order_meta` qui effaçait silencieusement l'alerte d'erreur lors d'une mise à jour de commande (modification d'adresse, changement de statut, synchronisation ERP) avant même que l'expédition ne soit créée, et ajout de l'état d'erreur + bouton d'action rapide dans la métabox latérale *UBN Shipment*.
  * **Alerte des commandes UBN sans étiquette dans le Rapport Journalier (`ubn-daily-report.php`)** : détection et mise en évidence en tête du rapport matinal de toute commande payée/active (`_ubn_order = yes` hors `pending`/`on-hold`/`cancelled`/`refunded`/`failed`) dont l'étiquette UBN Speed n'a pas pu être générée (`_ubn_shipment_created != yes`), y compris les jours où aucune autre étiquette n'a été créée.
* **v1.4.4** :
  * **Création d'expédition asynchrone & Retries automatiques intelligents** : passage du déclenchement `processing` sur Action Scheduler (`ubn_process_shipment_async` + repli WP-Cron) avec jusqu'à 4 tentatives automatiques sur erreurs réseau / timeouts / HTTP 5xx / `receiver_error` (**immédiat -> +5 min -> +30 min -> +2 h**), verrou anti-doublon (`transient` 60s) et arrêt automatique si la commande est annulée/remboursée.
  * **Anti-bruit sur les alertes e-mail admin** : l'alerte `[UBN] Shipment Creation Failed` n'est envoyée qu'en cas d'échec définitif des 4 tentatives automatiques ou immédiatement dès le 1er essai s'il s'agit d'une erreur bloquante non retentable (`4xx` validation / code postal / wallet).
  * **Correction de la conservation d'erreur `_ubn_shipment_error`** : remplacement du hook trop large `woocommerce_update_order` (qui effaçait silencieusement l'erreur lors des `$order->save()` en tâche de fond : IPN Alma, CAPI, sync ERP) par `woocommerce_process_shop_order_meta` restreint aux sauvegardes manuelles dans l'admin.
  * **Compatibilité HPOS intégrale & Traçabilité** : déclaration officielle `custom_order_tables`, lecture hybride HPOS/Legacy sur l'ensemble des écrans/rapports/BL, notes privées WooCommerce sur chaque tentative et affichage de la prochaine tentative programmée dans *UBN Orders* et sur la fiche commande.
* **v1.4.3** :
  * Ajout du fallback `_woocommerce_multi_inventory_inventory` dans `ubn_stock_ok()` pour le mode multi-magasins.
* **v1.4.2** :
  * Boutons d'action directe de relance et d'effacement d'erreur sur la fiche commande et bannières de notification admin.
* **v1.4.1** :
  * Ajout de la compatibilité native HPOS (*High-Performance Order Storage*).
  * Prise en charge des constantes d'environnement `wp-config.php` comme fallback automatique.
  * Levée d'ambiguïté pour le code postal `97434` (*La Saline Les Bains* / *Saint Gilles Les Bains*).
* **v1.4** : Normalisation stricte des couples ville / code postal selon le référentiel UBN Réunion.
* **v1.3** : Intégration du moteur `PluginUpdateChecker` via GitHub.
* **v1.2** : Version initiale avec support multi-magasins et synchronisation des stocks d'exposition.
