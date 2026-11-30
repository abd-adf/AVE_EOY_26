# Action Vivre Ensemble · Campagne Avent 2026

Campagne de fin d'année 2026 : « Refusons la pauvreté, agissons ensemble ! »

## Contenu

| Chemin | Rôle |
|---|---|
| `index.html` | Landing page d'appel au don (GTM-5M3QXWQ, images sur Bunny CDN) |
| `emails/AVE_EOY26_E1_FR.html` | E1 · Cœur SDF (Liège) · envoi 03/12, relance 08/12 |
| `emails/AVE_EOY26_E2_FR.html` | E2 · L'Oasis (Bas-Warneton) · envoi 15/12, relance 17/12 |
| `emails/AVE_EOY26_E3_FR.html` | E3 · Le 26 (Charleroi) · envoi 22/12, relance 26/12 |
| `emails/AVE_EOY26_E4_FR.html` | E4 · Défisc · envoi 29/12, relance 31/12 |
| `popup/index.html` | Aperçu de la popup home sur une maquette de la page d'accueil (toujours affichée) |
| `popup/popup-snippet.html` | Snippet à coller avant `</body>` de la home : une fois par session, masquée 3 jours après fermeture |

## Liens

- Formulaire de don (LP, popup) : https://jedonne.vivre-ensemble.be/fr-FR/p/avent-2026
- Formulaires de don emails : `https://jedonne.vivre-ensemble.be/fr-FR/p/avent-2026-emailing-<1|2|3|4>` (un formulaire par email)
- Images : https://adfinitas.b-cdn.net/AVE/EOY26/
- Les UTM reçus par la LP sont transmis au formulaire ; par défaut `utm_medium=lp&utm_source=campagne&utm_campaign=eoy`.
- Emails : merge tags de l'ESP conservés (`{{Recipient.Email}}`, `{{Unsubscribe}}`, `{{{EmailPreferenceCenter_543}}}`), UTM `utm_medium=email&utm_source=<e1-coeursdf|e2-oasis|e3-le26|defisc>&utm_campaign=eoy`.

## Fiscalité

Réduction d'impôt de 30 % pour les dons d'un montant minimum de 40 euros par année.

## Crédits photo

- ASBL L'Oasis : © F. Pauwels / Collectif HUMA
- Pape Léon XIV : Edgar Beltrán / The Pillar, CC BY-SA 4.0, via Wikimedia Commons
