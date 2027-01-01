# Stripe — Femme Originelle

État au 1er janvier 2027 : produits et Payment Links **test** créés dans Stripe et
intégrés sur la branche `v1-site`. Aucun encaissement réel, aucun lien live,
aucune clé dans le code.

## Principe retenu

Candidature d'abord, confirmation écrite de Nadège, puis envoi du lien de
paiement par e-mail à la seule personne acceptée. Aucun achat direct public
sur le site : aucun bouton de paiement sur l'accueil, la page Le Chemin
Originel, la navigation ou le pied de page.

## Page intégrée (test)

`paiement-apres-candidature.html` : page non reliée depuis le site public,
hors sitemap, `noindex,nofollow`, bandeau « Mode test » visible.
Le lien transmis précise l'offre confirmée, par exemple
`paiement-apres-candidature.html?offre=chemin-originel-690` : seule la carte
de cette offre s'affiche. Sans paramètre valide, aucun bouton de paiement,
renvoi vers la candidature.

| Offre confirmée | Prix | Lien à transmettre après acceptation | Payment Link test direct |
|---|---:|---|---|
| Le Chemin Originel | 690 € | `paiement-apres-candidature.html?offre=chemin-originel-690` | https://buy.stripe.com/test_aFa4gz1tp9PL1zA7qU9MY05 |
| Le Chemin Originel, 1re échéance sur 3 | 230 € | `paiement-apres-candidature.html?offre=chemin-originel-230` | https://buy.stripe.com/test_fZu28r9ZL9PLfiu7aA9MY04 |
| La Traversée | 1 090 € | `paiement-apres-candidature.html?offre=traversee-1090` | https://buy.stripe.com/test_28E9ATfk5e61gmy66w9MY03 |
| Consultation bilan | 80 € | `paiement-apres-candidature.html?offre=bilan-80` | https://buy.stripe.com/test_bJe14nfk54vrfiu7aA9MY02 |
| Consultation suivi | 65 € | `paiement-apres-candidature.html?offre=suivi-65` | https://buy.stripe.com/test_6oU9AT1tffa53zMeD29MY01 |
| Consultation drainage | 90 € | `paiement-apres-candidature.html?offre=drainage-90` | https://buy.stripe.com/test_00waEX9ZL4vrfiu2Uk9MY00 |

Les Tables 1 190 €/an et La Transmission 2 200 € restent hors Stripe pour
l'instant, candidature et devis.

Note échéances : le lien 230 € est un paiement unique libellé « 1re échéance
sur 3 », pas un abonnement récurrent. Les 2e et 3e échéances devront être
transmises séparément, ou un mécanisme récurrent limité à 3 paiements mis en
place avant la vente réelle.

## Avant tout passage en réel

1. Lever le bandeau Stripe live « Plusieurs fonctionnalités suspendues »
   (pièces demandées par Stripe, identité, SIRET 89009444400027, adresse,
   forme juridique) et saisir l'IBAN Indy uniquement dans Stripe, jamais en
   chat ni dans GitHub.
2. Valider CGV, rétractation 14 jours et exceptions, annulation par offre,
   taxes et facturation Indy, avec Nadège.
3. Créer les Payment Links **live** et les envoyer individuellement par
   e-mail après candidature acceptée. Ne pas réutiliser la page publique de
   test avec des liens live sans contrôle d'accès : `noindex` et l'absence de
   lien depuis le site ne sont pas un contrôle d'accès.
4. Retirer ou désactiver la page de test et les liens test au lancement,
   exclure les fichiers `.md` (dont celui-ci et `README.md`) du périmètre web
   déployé, retirer de la CGV publique la mention des liens de test et le
   bandeau brouillon, puis un paiement réel contrôlé avant ouverture.
   Régler aussi : mécanisme des échéances 2 et 3, e-mails de confirmation et
   reçus Stripe, pages de retour après paiement ou annulation, limite
   d'utilisation de chaque Payment Link live.
5. Activer seulement après validation explicite de Nadège et de Fred.
