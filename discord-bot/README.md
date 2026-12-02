# Bot Discord PayPal et Litecoin

Bot Python utilisant `discord.py` et le préfixe `!`.

## 1. Configurer les liens et l'adresse

Dans `config.py`, modifie les valeurs :

- `PAYPAL_LINK` : ton lien PayPal complet, commençant par `https://`
- `LITECOIN_ADDRESS_SHIN` : l'adresse Litecoin envoyée par `!ltc`
- `LITECOIN_ADDRESS_YASKO` : l'adresse Litecoin envoyée par `!ltcy`
- `VOUCH_PROMPT` : le texte envoyé au client par `!vch`

Enregistre le fichier après modification.

## 2. Ajouter le token dans les Secrets

Dans Replit, ouvre **Tools > Secrets** et ajoute :

- Nom : `DISCORD_TOKEN`
- Valeur : le token de ton bot Discord

Ne colle jamais ce token dans `config.py`, dans le chat ou dans un fichier du projet.

## 3. Activer l'intention nécessaire sur Discord

Dans le portail développeur Discord, ouvre ton application, puis **Bot** et active
**Message Content Intent**. Les commandes avec le préfixe `!` en ont besoin.

Quand tu ajoutes le bot à ton serveur, donne-lui les permissions nécessaires
pour voir les salons, envoyer des messages, intégrer des liens et gérer les rôles.

## 4. Installer et lancer

Dans le Shell du projet, lance une fois :

```sh
python3 -m pip install -r discord-bot/requirements.txt
```

Après avoir ajouté `DISCORD_TOKEN` dans Secrets, lance le bot avec :

```sh
python3 discord-bot/main.py
```

Tu peux aussi choisir le workflow **Discord Bot** dans Replit pour le démarrer
et consulter ses journaux.

## Garder le bot actif 24 h/24

Le projet est configuré pour une Reserved VM (`deploymentTarget = "vm"`), adaptée
aux bots qui doivent rester connectés. Le workflow **Discord Bot** lance le
processus dans le workspace, mais ne garantit pas à lui seul une disponibilité
continue.

Avant de publier, ajoute aussi `DISCORD_TOKEN` dans **Publishing > Production app
secrets** : le secret du workspace de développement n'est pas transféré
automatiquement. Vérifie le coût mensuel affiché pour la machine choisie, puis
clique sur **Publish** pour démarrer le bot en continu.

## Commandes

- `!ppl` envoie le lien PayPal configuré.
- `!ltc` envoie l'adresse « Shin Addy » configurée.
- `!ltcy` envoie l'adresse « Yasko Addy » configurée.
- `!verifysetup @Rôle` publie un panneau de vérification dans le salon courant.
- `!ticketsetup #Catégorie @Staff Option 1 | Option 2` configure et publie
  un panneau de tickets à choix multiples.
- `!vchsetup #salon` configure le salon de publication des vouches; sans argument,
  la commande affiche le salon actuel.
- `!vch` envoie le texte de vouch séparément, propose une note de 1 à 5 étoiles,
  puis publie le vouch avec le nom Discord et la photo de profil du client. Le
  ticket est supprimé seulement après réception du vouch et d'une note.

Si une valeur est encore vide ou invalide, le bot explique quel réglage corriger.

## Configurer les tickets

Un administrateur lance la commande dans le salon où le panneau doit apparaître :

```text
!ticketsetup #Tickets @Staff Commande / paiement | Support général | Autre demande
```

Remplace `#Tickets` par une catégorie Discord, `@Staff` par le rôle qui doit
voir les tickets, puis écris de 1 à 25 options séparées par `|`. Pour inclure
l'option choisie **Commande / paiement**, ajoute-la à cette liste avec les autres
types que tu veux proposer. Les options peuvent être ajoutées ou renommées en
relançant la commande. Les réglages sont gardés après le redémarrage.

Le bot doit pouvoir gérer les salons dans la catégorie et publier des embeds dans
le salon du panneau. Le menu crée un salon privé pour le membre et le staff; un
membre ne peut avoir qu'un seul ticket ouvert à la fois. Le bouton **Fermer le
ticket** masque le salon au membre et conserve l'historique pour le staff.

## Publier les vouches

1. Crée le salon où tu veux afficher les vouches. Un administrateur lance
   `!vchsetup #vouches` en mentionnant le salon; le réglage est conservé.
2. Autorise le bot à voir ce salon, à envoyer des messages et à intégrer des liens.
3. Dans un ticket, un membre du staff ayant la permission **Gérer les messages**
   lance `!vch`. Le bot doit aussi pouvoir gérer les salons; pour un ticket dans
   un fil, il doit pouvoir gérer les fils.
4. Le bot envoie `+rep FastToken Boost ❤️‍🩹` dans un message séparé, puis affiche
   les explications en français et en anglais avec les boutons de note.
5. Le client choisit une note, copie exactement `+rep FastToken Boost ❤️‍🩹` et
   l'envoie dans le ticket comme nouveau message. Le bot vérifie que le texte
   correspond exactement, puis publie un embed dans le
   salon configuré avec la note, son nom Discord et sa photo de profil, puis
   supprime le ticket.

Le bot informe le client en français et en anglais avant l'envoi que son nom et
sa photo seront publics et que le ticket sera supprimé après publication. Sans
note, le ticket n'est pas supprimé. Il retire les mentions Discord et ne recopie
pas les pièces jointes. La demande reste en attente au redémarrage du bot et
expire après 15 minutes.

## Vérification des nouveaux membres

1. Crée un rôle de membre vérifié dans les paramètres du serveur.
2. Place le rôle du bot au-dessus de ce rôle et vérifie qu'il a la permission
   **Gérer les rôles**.
3. Dans le salon où les nouveaux membres se vérifieront, lance
   `!verifysetup @RôleVérifié` en mentionnant le rôle. Seuls les administrateurs
   peuvent publier ce panneau.
4. Dans les permissions des salons privés, cache-les à `@everyone` et autorise
   le rôle vérifié à les voir.

Le bouton attribue le rôle au membre et les panneaux restent actifs après un
redémarrage du bot.
