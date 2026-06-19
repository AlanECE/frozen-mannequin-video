# Génération via Higgsfield MCP

## Choix du modèle

| Modèle | Durée max | Quand l'utiliser |
|---|---|---|
| `seedance_2_0` | 15s | Meilleur rendu validé pour ce style — préférer par défaut. Garde mieux l'immobilité totale des mannequins sur la durée. |
| `kling3_0` | 10s | Alternative si Seedance indisponible ou pour comparer. Rendu correct mais peut introduire un peu plus de mouvement résiduel sur les personnages — bien insister sur l'immobilité dans le prompt. |
| `kling3_0_turbo` | court | À éviter pour ce style — moins fiable sur le respect de l'immobilité et du cadrage large (tendance à générer des humains "normaux" plutôt que des mannequins). |

## Paramètres requis

**Seedance 2.0** (`seedance_2_0`) :
- `genre`: requis (ex: `"drama"`)
- `resolution`: `"1080p"` recommandé pour la qualité finale (720p plus stable seulement si la 1080p pose problème sur des durées longues)
- `duration`: jusqu'à 15s

**Kling 3.0** (`kling3_0`) :
- `sound`: requis si on veut désactiver le son généré automatiquement — passer `"off"` (chaîne de caractères, PAS un booléen `false`, sinon erreur de validation)
- `duration`: max 10s

## ⚠️ Piège : le preset auto-déclenché

Higgsfield détecte parfois qu'un prompt texte ressemble à un preset existant (ex: "IN THE DARK") et propose de l'utiliser à la place. **Attention** : ces presets sont presque toujours de l'**image-to-video** (ils nécessitent une image de référence en `medias`), pas du texte pur.

Si l'objectif est de garder le contrôle total sur le prompt (recommandé pour ce style, car chaque détail — immobilité, lévitation, trajectoire de caméra — compte), **toujours décliner le preset** :
- Relancer `generate_video` avec le paramètre `declined_preset_id` (l'ID renvoyé dans le message d'erreur/notice).
- Ne PAS basculer sur `model: "higgsfield_preset"` sauf si on a explicitement une image de départ à utiliser ce preset précis pour l'animer.

## Workflow image-to-video (si besoin d'un point de départ fixe)

Pour garantir une immobilité parfaite du personnage principal, il est possible de :
1. Générer une image fixe du mannequin/de la scène avec un générateur d'image (GPT Image 2, Nano Banana Pro) en suivant le même prompt visuel (sans la partie caméra).
2. Uploader l'image via `media_upload_widget`.
3. Utiliser un preset image-to-video (ex: "IN THE DARK") ou `seedance_2_0`/`kling3_0` avec l'image en `medias[role=image]` pour animer uniquement la caméra et l'environnement autour de cette image figée.

Cette méthode garantit zéro mouvement du personnage puisque l'image de départ est elle-même figée — utile si les générations texte-only laissent encore un peu de mouvement résiduel sur les mannequins.

## Vérifier le solde de crédits

Avant une session de génération longue, vérifier le solde avec l'outil `Higgsfield:balance` (retourne crédits restants + plan).
