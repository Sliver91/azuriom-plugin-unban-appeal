# Unban Appeal

[Français plus bas](#français) · **Limeris.fr by Sliver91** · [limeris.fr](https://limeris.fr) · [Discord](https://discord.gg/4kV8pgC3Ck)

An [Azuriom](https://azuriom.com) plugin: an appeal form tied to the player's sanction, with a discussion thread between the player and the staff.

![Appeal page with the discussion thread](docs/appeal.jpg)

> **Showcase only.** This repository presents the plugin: it does not contain the plugin files. **Coming soon** on the Azuriom Market. Follow the news on [Discord](https://discord.gg/4kV8pgC3Ck).

## Screenshots

| | |
|---|---|
| ![Appeal home page](docs/home.jpg) **Appeal home page**: how it works, your appeals | ![New appeal form](docs/form.jpg) **New appeal** for an in-game or Discord sanction |
| ![Website ban form](docs/site-ban.jpg) **Website ban**: appeal without logging in | ![Light mode](docs/appeal-light.jpg) **Light mode**, follows the installed theme |
| ![Admin list](docs/admin-appeals.jpg) **Admin: appeal list** filtered by status | ![Admin appeal](docs/admin-appeal.jpg) **Admin: appeal** with internal notes and decision |
| ![Admin settings](docs/admin-settings.jpg) **Admin: settings** | ![On a phone](docs/mobile.jpg) **On a phone** |

<sub>Screenshots taken with the free Haze Limeris theme.</sub>

## What players see

- **Two paths**, depending on the sanction:
  - **Website ban**: the player cannot log in anymore. They send their appeal with the username and email address of their account, and the appeal is linked to the Azuriom ban.
  - **Sanction in game or on Discord** (ban, mute, other): the player is logged in and describes their sanction.
- **One appeal per sanction**, and only one appeal at a time.
- **A discussion thread** with the staff, on the page of the appeal.
- **Progress** in three steps: appeal sent, review by the staff, decision.
- **A private tracking link** to keep: it lets the player follow the appeal without being logged in.
- **A waiting time before a new appeal** after a refusal, shown with the date.

The page uses the font, colors and light or dark mode of the installed theme, whatever it is.

## What the staff sees

- The list of appeals, filtered by status, with the ones waiting for an answer on top.
- For each appeal: the player's explanation, the sanction, the discussion thread and the other appeals of the same player.
- **Reply to the player** or **internal note** the player never sees.
- **Accept** or **refuse**, with a message. Accepting can lift the website ban at the same time. A refusal can be final.
- **Discord notification** for each new appeal, player reply and decision.

## Requirements

- Azuriom 1.2 or newer.
- No other plugin is needed.
- Works with every game supported by Azuriom.

## Settings

Everything is in **Unban appeals > Settings**.

### Page

- **Page title** and **sentence under the title**.
- **Reminder shown above the forms**: optional. For example what a good appeal contains, or what gets an appeal refused.

### Appeal rules

- **Waiting time before a new appeal**: in days, after a refusal (14 by default). 0: no waiting. In any case, one appeal at a time.
- **Minimum length of the explanation**: in characters (50 by default), to avoid one-line appeals.
- **Sanctions players can contest**: website ban, game ban, game mute, Discord sanction, other sanction. Uncheck the ones that do not apply to your server.

### Discord notification

1. In Discord, open **Channel settings > Integrations > Webhooks**, create a webhook and copy its address.
2. Paste it in **Webhook address**.
3. Optional: enter the identifier of the **role to mention** on each new appeal (right click on the role > Copy ID, with developer mode on).
4. Choose whether player replies in the thread are sent too. New appeals and decisions always are.

## Handling an appeal

Open **Unban appeals > Appeals**, then an appeal.

1. **Start the review** tells the player their appeal is being read. Replying to the player does it automatically.
2. **Reply** in the thread to ask a question. Turn on **Internal note** to leave a word for the rest of the staff, invisible to the player.
3. **Accept** or **Refuse**, with an optional message shown to the player.
   - For a website ban, the **Lift the website ban when accepting** box takes care of it.
   - For a sanction in game or on Discord, lift it yourself where it was given.
   - **Final refusal** prevents any new appeal for this sanction.
4. **Reopen the appeal** cancels a decision.

A logged-in player gets a notification on the website for each reply and for the decision.

## Website bans, in detail

This path uses the Azuriom bans (**Users > Bans**). A banned account cannot log in anymore, so:

- the player proves the account is theirs with its username and email address. The email is neither shown nor stored in the appeal;
- the error message is the same whether the username, the email or the ban is wrong, so nothing is revealed about accounts;
- the number of attempts is limited;
- the tracking page is reached through a secret link the player must keep. It is not indexed by search engines.

## Who can manage the plugin

Administrators, and any role you give the **Handle unban appeals** permission in **Users > Roles**.

## Support

A question, a bug, an idea: join the [Discord](https://discord.gg/4kV8pgC3Ck).

## Translations

English and French are included.

## Rights

**Copyright © 2026 Sliver91 - Limeris. All rights reserved.** See [LICENSE](LICENSE).

---

# Français

**Limeris.fr by Sliver91** · [limeris.fr](https://limeris.fr) · [Discord](https://discord.gg/4kV8pgC3Ck)

Plugin [Azuriom](https://azuriom.com) : un formulaire de contestation relié à la sanction du joueur, avec un fil de discussion entre le joueur et le staff. Fonctionne pour tous les jeux (Minecraft, FiveM, Rust, Garry's Mod…).

![Page d'une demande avec le fil de discussion](docs/appeal.jpg)

> **Vitrine uniquement.** Ce dépôt présente le plugin : il ne contient pas ses fichiers. **Prochainement disponible** sur le Market Azuriom. Suis les nouveautés sur [Discord](https://discord.gg/4kV8pgC3Ck).

## Captures

Les captures sont en anglais ; le plugin est livré en français et en anglais.

| | |
|---|---|
| ![Accueil](docs/home.jpg) **Accueil** : fonctionnement, tes demandes | ![Formulaire](docs/form.jpg) **Nouvelle demande** (sanction en jeu ou Discord) |
| ![Bannissement du site](docs/site-ban.jpg) **Bannissement du site** : demande sans connexion | ![Mode clair](docs/appeal-light.jpg) **Mode clair**, suit le thème installé |
| ![Liste admin](docs/admin-appeals.jpg) **Admin : liste des demandes** | ![Demande admin](docs/admin-appeal.jpg) **Admin : une demande**, notes internes et décision |
| ![Réglages](docs/admin-settings.jpg) **Admin : réglages** | ![Téléphone](docs/mobile.jpg) **Sur téléphone** |

<sub>Captures réalisées avec le thème gratuit Haze Limeris.</sub>

## Ce que voit le joueur

- **Deux parcours**, selon la sanction :
  - **Bannissement du site** : le joueur ne peut plus se connecter. Il fait sa demande avec le pseudo et l'adresse e-mail de son compte, et la demande est reliée automatiquement à son bannissement.
  - **Sanction en jeu ou sur Discord** (bannissement, mute, autre) : le joueur est connecté et décrit sa sanction.
- **Une demande par sanction**, et une seule demande à la fois.
- **Un fil de discussion** avec le staff, sur la page de sa demande.
- **L'avancement** en trois étapes : demande envoyée, examen par le staff, décision.
- **Un lien privé de suivi**, à garder : il permet de suivre la demande sans être connecté.
- **Un délai avant une nouvelle demande** après un refus, affiché avec la date.

La page reprend la police, les couleurs et le mode clair ou sombre du thème installé, quel qu'il soit.

## Ce que voit le staff

- La liste des demandes, filtrée par état, avec celles qui attendent une réponse en tête.
- Pour chaque demande : l'explication du joueur, la sanction, le fil de discussion et les autres demandes du même joueur.
- **Réponse au joueur** ou **note interne** que le joueur ne voit jamais.
- **Accepter** ou **refuser**, avec un message. Accepter peut lever le bannissement du site en même temps. Un refus peut être définitif.
- **Notification Discord** à chaque nouvelle demande, réponse d'un joueur et décision.

## Prérequis

- Azuriom 1.2 ou plus récent.
- Aucun autre plugin n'est nécessaire.


## Configuration

Tout se trouve dans **Débannissement > Réglages**.

### Page

- **Titre de la page** et **phrase sous le titre**.
- **Rappel affiché au-dessus des formulaires** : facultatif. Par exemple ce qu'une bonne demande doit contenir, ou ce qui entraîne un refus.

### Règles des demandes

- **Délai avant une nouvelle demande** : en jours, après un refus (14 par défaut). 0 : pas de délai. Dans tous les cas, une seule demande à la fois.
- **Longueur minimale de l'explication** : en caractères (50 par défaut), pour éviter les demandes d'une ligne.
- **Sanctions que les joueurs peuvent contester** : bannissement du site, bannissement en jeu, mute en jeu, sanction sur Discord, autre sanction. Décoche celles que tu ne veux pas proposer.

### Notification Discord

1. Dans Discord, ouvre **Paramètres du salon > Intégrations > Webhooks**, crée un webhook et copie son adresse.
2. Colle-la dans **Adresse du webhook**.
3. Facultatif : indique l'identifiant du **rôle à mentionner** à chaque nouvelle demande (clic droit sur le rôle > Copier l'identifiant, avec le mode développeur de Discord activé).
4. Choisis si les réponses des joueurs dans le fil sont envoyées aussi. Les nouvelles demandes et les décisions le sont toujours.

## Traiter une demande

Ouvre **Débannissement > Demandes**, puis une demande.

1. **Passer en examen** indique au joueur que sa demande est lue. Répondre au joueur le fait automatiquement.
2. **Répondre** dans le fil pour poser une question. Active **Note interne** pour laisser un mot au reste du staff, invisible pour le joueur.
3. **Accepter** ou **Refuser**, avec un message facultatif affiché au joueur.
   - Pour un bannissement du site, la case **Lever le bannissement du site en acceptant** s'en charge.
   - Pour une sanction en jeu ou sur Discord, lève-la toi-même là où elle a été donnée.
   - **Refus définitif** empêche toute nouvelle demande pour cette sanction.
4. **Rouvrir la demande** annule une décision.

Le joueur connecté reçoit une notification sur le site à chaque réponse et à la décision.

## Le bannissement du site, en détail

Ce parcours utilise les bannissements d'Azuriom (**Utilisateurs > Bannissements**). Un compte banni ne peut plus se connecter, donc :

- le joueur prouve que le compte est le sien avec son pseudo et son adresse e-mail. L'e-mail n'est ni affiché ni enregistré dans la demande ;
- le message d'erreur est le même que le pseudo, l'e-mail ou le bannissement soit en cause, pour ne rien révéler sur les comptes ;
- le nombre d'essais est limité ;
- la page de suivi est atteinte par un lien secret, que le joueur doit garder. Elle n'est pas référencée par les moteurs de recherche.

## Qui peut gérer le plugin

Les administrateurs, et tout rôle auquel tu donnes la permission **Traiter les demandes de débannissement** dans **Utilisateurs > Rôles**.



## Aide

Une question, un bug, une idée : rejoins le [Discord](https://discord.gg/4kV8pgC3Ck).

---

Demande de débannissement · **Limeris.fr by Sliver91**

**Copyright © 2026 Sliver91 - Limeris. Tous droits réservés.** Voir [LICENSE](LICENSE).
