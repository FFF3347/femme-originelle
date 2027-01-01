# Stripe — préparation Femme Originelle

État : préparation seulement. Aucun compte connecté, aucune clé, aucun encaissement, aucun lien actif.

## Principe retenu
Candidature d'abord, confirmation écrite de Nadège, puis envoi d'un lien de paiement Stripe Payment Link par e-mail. Aucun achat direct sur le site au lancement.

## Produits à créer dans Stripe
| Produit | Prix | Modalités | Placeholder |
|---|---:|---|---|
| Le Chemin Originel | 690 € | 1 fois ou 3 échéances de 230 € | `STRIPE_LINK_CHEMIN_ORIGINEL_690` / `STRIPE_LINK_CHEMIN_ORIGINEL_3X230` |
| La Traversée | 1 090 € | après candidature acceptée | `STRIPE_LINK_TRAVERSEE_1090` |
| Consultation bilan | 80 € | après confirmation rendez-vous | `STRIPE_LINK_BILAN_80` |
| Consultation suivi | 65 € | après confirmation rendez-vous | `STRIPE_LINK_SUIVI_65` |
| Drainage | 90 € | après confirmation rendez-vous | `STRIPE_LINK_DRAINAGE_90` |

Les Tables 1 190 €/an et La Transmission 2 200 € restent hors Stripe pour l'instant, candidature et devis.

## À demander à Nadège
- Compte Stripe existant ou à créer avec nadege@femmeoriginelle.fr
- Identité, SIRET 89009444400027, adresse, forme juridique
- IBAN Indy pour les versements, saisi uniquement dans Stripe, jamais en chat ni dans GitHub
- Validation CGV, rétractation 14 jours et exceptions, annulation par offre
- Taxes applicables et facturation Indy

## Branchement ultérieur
1. Créer produits et Payment Links dans Stripe.
2. Remplacer les placeholders par les URL `buy.stripe.com` fournies, sans clé secrète dans le code.
3. Tester en mode test, puis un paiement réel contrôlé.
4. Activer seulement après validation Nadège et Fred.
