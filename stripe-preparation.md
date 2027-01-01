# Stripe — Femme Originelle

État au 1er janvier 2027 : produits et Payment Links **test** créés dans Stripe et
intégrés sur la branche `v1-site`. Aucun encaissement réel, aucun lien live,
aucune clé dans le code.

## Principe retenu

Validations Nadège 1er janvier 2027 : Code/Espace Originel en autonomie,
candidature réservée à Diamant Originel. Paiement et accès Code/Espace à
regrouper dans Systeme.io, dans les limites de l'abonnement actuel, sans
surclassement ; vérifier tunnels, règles d'automatisation (limite déjà
atteinte), paiement et accès membres, signaler toute fonction exigeant un
plan supérieur et proposer une alternative. Stripe est en validation par
Nadège : ne pas relier en live, aucun achat direct public sur le site test.

## Page intégrée (test)

`paiement-apres-candidature.html` : page non reliée depuis le site public,
hors sitemap, `noindex,nofollow`, bandeau « Mode test » visible.
Le lien transmis précise l'offre confirmée, par exemple
`paiement-apres-candidature.html?offre=espace-originel-690` : seule la carte
de cette offre s'affiche. Sans paramètre valide, aucun bouton de paiement,
renvoi vers la candidature.

| Offre confirmée | Prix | Lien à transmettre après confirmation | Payment Link test direct |
|---|---:|---|---|
| Espace Originel | 690 € | `paiement-apres-candidature.html?offre=espace-originel-690` | https://buy.stripe.com/test_4gM28r3Bne617Q2gLa9MY05 |
| Espace Originel, 1re échéance sur 3 | 230 € | `paiement-apres-candidature.html?offre=espace-originel-230` | https://buy.stripe.com/test_fZu28r9ZL9PLfiu7aA9MY04 |

Code Originel 97 €, Diamant Originel 4 900 € et abonnement 59 €/mois : aucun
lien test créé à ce stade. Anciens produits test (Traversée, consultations)
retirés du site, non supprimés dans Stripe.

Note échéances : le lien 230 € est un paiement unique libellé « 1re échéance
sur 3 », pas un abonnement récurrent. Les 2e et 3e échéances devront être
transmises séparément, ou un mécanisme récurrent limité à 3 paiements mis en
place avant la vente réelle.

## Avant tout passage en réel

1. Validation Stripe live en cours par Nadège (identité représentante).
   Saisir l'IBAN Indy uniquement dans Stripe, jamais en chat ni dans GitHub.
   Relier Stripe à Systeme.io seulement une fois le compte validé, si
   nécessaire et dans les limites de l'abonnement Systeme.io actuel.
2. Valider CGV, rétractation 14 jours et exceptions, annulation par offre,
   taxes et facturation Indy, avec Nadège.
3. Créer les Payment Links **live** et les envoyer individuellement par
   e-mail après confirmation. Ne pas réutiliser la page publique de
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
