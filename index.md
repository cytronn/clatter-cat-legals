---
layout: default
title: Clatter Cat, politique de confidentialité / privacy policy
---

# Clatter Cat : politique de confidentialité / privacy policy

[Français](#francais) · [English](#english)

<a id="francais"></a>

## Politique de confidentialité de Clatter Cat

Dernière mise à jour : 31 décembre 2026

Ce qui change : à partir de la version 0.1.5, les statistiques d'usage sont actives par défaut et se désactivent dans les réglages du jeu. Le jeu utilise la bibliothèque de PostHog, qui ajoute des informations techniques à chaque envoi, et envoie quelques événements de plus. Depuis le 31 décembre 2026, cette page détaille aussi ce que ces événements disent d'une partie : votre avancée, vos pauses, vos touchers sans effet et les indices du tutoriel (section 4). Un refus déjà donné est conservé. Les versions jusqu'à la 0.1.4 continuent de demander votre accord (fin de la section 4).

### 1. Qui nous sommes

Clatter Cat est un jeu pour Android édité par Arnaud Villani. Adresse postale : sur demande. Pour toute question sur vos données : arnaud.villani@gmail.com. Nous sommes responsables du traitement des statistiques décrites à la section 4.

### 2. Ce que le jeu ne fait pas

- Pas de compte, pas de connexion : nous ne vous demandons ni nom, ni e-mail, ni mot de passe.
- Pas de vente de vos données, pas de profil de joueur, pas d'enregistrement de votre écran ni de vos touchers.
- Pas d'accès à vos contacts, vos photos, vos fichiers, votre micro, votre caméra ni votre position.
- Cette version n'affiche aucune publicité et ne propose aucun achat (section 6).

### 3. Ce qui reste sur votre appareil

Le jeu enregistre sur votre appareil votre progression (niveaux gagnés et meilleurs résultats), vos étoiles, le nombre d'essais par niveau, vos annulations restantes, les explications et conseils déjà vus, vos réglages (sons, musique, vibrations, langue) et votre choix sur les statistiques. Il garde aussi un identifiant tiré au hasard (section 4).

Seulement quand les statistiques sont actives, il garde en plus le numéro du jour de votre dernier lancement (pour savoir si vous revenez), le niveau en cours avec le nombre de dés posés et sa durée (tant que vous ne l'avez ni terminé ni quitté), et ce dont la bibliothèque PostHog a besoin pour fonctionner. Tout cela est effacé quand vous désactivez les statistiques. Les versions jusqu'à la 0.1.4 gardent aussi les statistiques en attente d'envoi si le réseau a manqué.

Ces données sont effacées quand vous désinstallez le jeu ou effacez ses données dans les réglages d'Android.

### 4. Les statistiques d'usage (actives par défaut)

Les statistiques d'usage sont actives par défaut : le jeu ne vous pose pas de question au premier lancement. Vous pouvez les désactiver à tout moment dans les réglages du jeu, section « Confidentialité », avec le bouton « Statistiques ». Une fois désactivées, plus aucune statistique n'est enregistrée ni envoyée, et le jeu fonctionne de la même façon. Si vous aviez refusé avec une version précédente, votre refus est conservé.

Tant que les statistiques sont actives, le jeu envoie à notre prestataire PostHog :

- des événements de jeu : début de session (avec le plus haut niveau atteint, un mot qui dit si c'est votre premier lancement ou un retour et, pour un retour après au moins un jour, une tranche du nombre de jours : 1, 2 à 3, 4 à 7, 8 ou plus), niveau commencé, gagné ou perdu (numéro du niveau, chapitre, numéro de l'essai, règle du jeu que le niveau fait découvrir ou pratiquer, code court qui désigne le contenu du niveau, le même pour tous les joueurs), et niveau laissé ouvert quand le jeu a été fermé (envoyé au lancement suivant, avec le nombre de dés posés et la durée) ;
- à la fin d'un niveau, des totaux sur la partie : nombre de tours et de dés posés, durée en secondes, étoiles, cœurs perdus, objets sauvés et objectif du niveau, annulations utilisées et restantes, nombre de reprises après une défaite, nombre de touchers sans effet (coup refusé par les règles, ou annulation indisponible), nombre de pauses de 10 secondes ou plus sans toucher l'écran et durée de la plus longue ; pour une défaite, sa cause en un mot, par exemple plus de cœurs ou lune finie, ou le fait d'avoir quitté ou recommencé le niveau. Ce sont des nombres : ni l'endroit ni le moment de chaque toucher ne sont envoyés ;
- les indices du tutoriel : lequel s'affiche, à quel niveau, et en combien de secondes vous faites le geste montré ;
- les étapes de vos premiers lancements, tant que vous n'avez gagné aucun niveau : accueil affiché, niveau commencé, premier lancer, premier dé posé, premier niveau gagné, avec le temps écoulé en millisecondes ; et, si vous quittez le jeu avant la fin, la dernière étape et l'écran affiché ;
- un résumé quand le jeu passe en arrière-plan : le temps passé au premier plan, le nombre de niveaux gagnés pendant ce temps (aucun, un, deux ou trois, quatre ou plus), l'écran affiché, le niveau et le tour où vous en êtes et l'indice du tutoriel affiché, s'il y en a un ;
- un identifiant tiré au hasard, que le jeu crée lui-même et garde sur l'appareil. Il ne vient ni de votre appareil, ni de votre compte, ni de l'identifiant publicitaire. Les réglages du jeu l'affichent ;
- des informations techniques que la bibliothèque PostHog ajoute à chaque événement : le système (Android), le navigateur qui affiche le jeu et sa version, le type d'appareil et son modèle tels que ce navigateur les indique (ils peuvent être réduits à une valeur générique), la langue, la taille de l'écran et de la zone d'affichage, l'heure, des identifiants de session et de fenêtre tirés au hasard, un numéro tiré au hasard pour chaque événement et la version de la bibliothèque. Le jeu y ajoute un code court qui désigne la version installée, le même pour tous les joueurs de cette version.

Les envois ne comportent ni nom, ni e-mail, ni identifiant publicitaire, ni numéro de série. Le jeu en retire l'adresse de la page, le fuseau horaire et la chaîne complète d'identification du navigateur.

Ces envois passent par une connexion chiffrée (HTTPS) vers un seul serveur, eu.i.posthog.com. La bibliothèque n'enregistre ni votre écran, ni vos touchers, ne crée pas de profil et ne charge aucun script d'un autre serveur. Comme tout serveur, celui de PostHog reçoit l'adresse IP de l'appareil avec chaque envoi. Dans notre projet PostHog, l'adresse IP n'est pas conservée (réglage « Discard client IP data » activé) ; PostHog peut en déduire, avant de l'écarter, une localisation approximative (pays, région, ville) qu'il ajoute aux événements.

Nous utilisons ces informations pour une seule finalité : comprendre comment le jeu est joué, corriger les niveaux trop durs ou injustes et améliorer le jeu. Nous ne les utilisons pas pour vous identifier, vous contacter ou vous faire de la publicité.

Base légale : notre intérêt légitime à comprendre comment le jeu est joué et à l'améliorer (article 6, paragraphe 1, point f, du RGPD). Vous pouvez vous y opposer à tout moment, sans vous justifier, en désactivant les statistiques dans les réglages. Deux limites : la bibliothèque peut réécrire son identifiant aléatoire sur l'appareil jusqu'au lancement suivant, où il est effacé ; et si le réseau a refusé un envoi juste avant, elle peut le retenter quelques fois, depuis la mémoire seulement ; ces reprises sont perdues quand le jeu est fermé.

**Versions jusqu'à la 0.1.4.** Ces versions posent la question au premier lancement et n'envoient rien sans votre accord, qui est alors la base légale (article 6, paragraphe 1, point a, du RGPD). Elles envoient elles-mêmes, sans la bibliothèque de PostHog, les débuts de session, les niveaux commencés, gagnés ou perdus et les cartes affichées, avec l'heure, les identifiants tirés au hasard, la version du jeu et la plateforme. Vous retirez votre accord au même endroit, dans les réglages.

### 5. Notre prestataire PostHog

PostHog héberge ces données pour nous, dans l'Union européenne. Son avis de confidentialité : <https://posthog.com/privacy>. PostHog est une société américaine : des transferts hors de l'Espace économique européen ne sont pas exclus, par exemple pour son support.

### 6. Publicités et achats

Cette version de Clatter Cat n'affiche aucune publicité et ne propose aucun achat. Le jeu contient le composant publicitaire de Google (Google Mobile Ads) et la bibliothèque de facturation de Google Play, mais il ne les démarre pas : ils n'envoient rien. Avant d'activer des publicités ou un achat, nous mettrons cette page à jour et, là où la loi l'exige, le jeu vous demandera votre accord.

### 7. Durée de conservation

Les événements envoyés à PostHog ne sont pas conservés au-delà de ce qui est nécessaire à l'analyse du jeu, et au plus 2 ans. Sur votre appareil, les données restent jusqu'à ce que vous les effaciez ou désinstalliez le jeu.

### 8. Vos droits

Vous pouvez demander l'accès à vos données, leur rectification, leur effacement, la limitation ou l'opposition au traitement, et la portabilité. Vous pouvez désactiver les statistiques à tout moment dans les réglages, sans effet sur ce qui a été envoyé avant.

Écrivez-nous à arnaud.villani@gmail.com en indiquant l'identifiant affiché dans les réglages du jeu, section « Confidentialité » : nous ne connaissons ni votre nom ni votre e-mail, et c'est lui qui nous permet de retrouver vos événements et de les supprimer. Les versions jusqu'à la 0.1.4 ne l'affichent pas : indiquez alors la date et l'heure approximatives de vos parties et les niveaux joués. Nous répondons dans un délai d'un mois.

Vous pouvez aussi saisir l'autorité de protection des données de votre pays ; en France, la CNIL (<https://www.cnil.fr>).

### 9. Âge

Clatter Cat n'est pas destiné aux enfants de moins de 13 ans. Le jeu ne demande pas votre âge. Nous ne collectons pas sciemment de données sur les enfants de moins de 13 ans ; si vous pensez que c'est arrivé, écrivez-nous et nous supprimerons ces événements.

### 10. Modifications

Si nous changeons les données collectées ou leur usage, nous mettons cette page à jour, nous modifions la date ci-dessus et nous redemandons votre accord dans le jeu si la loi l'exige.

Ce texte décrit nos pratiques ; il ne constitue pas un conseil juridique.

---

<a id="english"></a>

## Clatter Cat privacy policy

Last updated: December 31, 2026

What changes: from version 0.1.5, usage statistics are on by default and can be turned off in the game settings. The game uses the PostHog library, which adds technical information to each request, and sends a few more events. Since December 31, 2026, this page also details what these events say about a game: your progress, your pauses, your taps with no effect and the tutorial hints (section 4). A refusal already given is kept. Versions up to 0.1.4 still ask for your consent (end of section 4).

### 1. Who we are

Clatter Cat is an Android game published by Arnaud Villani. Postal address: on request. For any question about your data: arnaud.villani@gmail.com. We are the controller of the statistics described in section 4.

### 2. What the game does not do

- No account, no sign-in: we never ask for your name, email or password.
- No sale of your data, no player profile, no recording of your screen or your taps.
- No access to your contacts, photos, files, microphone, camera or location.
- This version shows no ads and offers no purchases (section 6).

### 3. What stays on your device

The game stores on your device your progress (levels won and best results), your stars, the number of attempts per level, your remaining undos, the explanations and tips already seen, your settings (sounds, music, vibration, language) and your choice about statistics. It also keeps a random identifier (section 4).

Only while statistics are on, it also keeps the number of the day of your last launch (to know whether you come back), the level in progress with the number of dice placed and its duration (until you finish or leave it), and what the PostHog library needs to work. All of this is erased when you turn statistics off. Versions up to 0.1.4 also keep statistics waiting to be sent when the network failed.

This data is erased when you uninstall the game or clear its data in Android settings.

### 4. Usage statistics (on by default)

Usage statistics are on by default: the game does not ask you a question on first launch. You can turn them off at any time in the game settings, "Privacy" section, with the "Statistics" button. Once they are off, no statistics are recorded or sent, and the game works the same. If you declined with an earlier version, your refusal is kept.

While statistics are on, the game sends to our provider PostHog:

- game events: session start (with the highest level reached, a word saying whether this is your first launch or a return and, for a return after at least one day, a range of days: 1, 2 to 3, 4 to 7, 8 or more), level started, won or lost (level number, chapter, attempt number, the game rule the level introduces or practises, a short code for the level's content, the same for every player), and level left open when the game was closed (sent at the next launch, with the number of dice placed and the duration);
- at the end of a level, totals about the game: number of turns and of dice placed, duration in seconds, stars, hearts lost, objects saved and the level's goal, undos used and left, number of times you resumed after a loss, number of taps with no effect (a move the rules refuse, or an undo that is not available), number of pauses of 10 seconds or more without touching the screen and the length of the longest one; for a loss, its cause in one word, for example no hearts left or moon over, or the fact that the level was left or restarted. These are numbers: neither the place nor the time of each tap is sent;
- the tutorial hints: which one is shown, on which level, and how many seconds you take to make the gesture it shows;
- the steps of your first launches, as long as you have not won a level: home screen shown, level started, first roll, first die placed, first level won, with the time elapsed in milliseconds; and, if you leave the game before the end, the last step and the screen shown;
- a summary when the game goes to the background: the time spent in the foreground, the number of levels won during that time (none, one, two or three, four or more), the screen shown, the level and turn you are at and the tutorial hint shown, if any;
- a random identifier that the game creates itself and keeps on the device. It does not come from your device, your account or the advertising ID. The game settings display it;
- technical information the PostHog library adds to each event: the system (Android), the browser that displays the game and its version, the device type and model as that browser reports them (they may be reduced to a generic value), the language, the size of the screen and of the display area, the time, random session and window identifiers, a random number for each event and the library version. The game adds a short code for the installed version, the same for every player of that version.

What is sent contains no name, email, advertising ID or serial number. The game removes the page address, the time zone and the full browser identification string.

These requests go over an encrypted connection (HTTPS) to a single server, eu.i.posthog.com. The library does not record your screen or your taps, creates no profile and loads no script from another server. Like any server, PostHog's receives the device's IP address with each request. In our PostHog project the IP address is not stored (setting "Discard client IP data" on); before discarding it, PostHog may derive an approximate location (country, region, city) that it adds to the events.

We use this information for one purpose only: understanding how the game is played, fixing levels that are too hard or unfair, and improving the game. We do not use it to identify you, contact you or show you ads.

Legal basis: our legitimate interest in understanding how the game is played and improving it (GDPR, Article 6(1)(f)). You can object at any time, without giving a reason, by turning statistics off in the settings. Two limits: the library may write its random identifier on the device again until the next launch, when it is erased; and if the network refused a request just before, it may retry it a few times, from memory only; these retries are lost when the game is closed.

**Versions up to 0.1.4.** These versions ask the question on first launch and send nothing without your consent, which is then the legal basis (GDPR, Article 6(1)(a)). They send by themselves, without the PostHog library, session starts, levels started, won or lost and cards shown, with the time, the random identifiers, the game version and the platform. You withdraw your consent in the same place, in the settings.

### 5. Our provider PostHog

PostHog hosts this data for us, in the European Union. Its privacy notice: <https://posthog.com/privacy>. PostHog is a US company: transfers outside the European Economic Area cannot be ruled out, for example for its support.

### 6. Ads and purchases

This version of Clatter Cat shows no ads and offers no purchases. The game contains Google's ad component (Google Mobile Ads) and the Google Play billing library, but does not start them: they send nothing. Before turning on ads or a purchase, we will update this page and, where the law requires it, the game will ask for your consent.

### 7. How long data is kept

Events sent to PostHog are kept no longer than needed to analyse the game, and at most 2 years. On your device, data stays until you erase it or uninstall the game.

### 8. Your rights

You can ask for access to your data, its correction or erasure, restriction of or objection to processing, and portability. You can turn statistics off at any time in the settings, without affecting what was sent before.

Write to arnaud.villani@gmail.com with the identifier shown in the game settings, "Privacy" section: we know neither your name nor your email, and it is what lets us find your events and delete them. Versions up to 0.1.4 do not display it: in that case, give the approximate date and time of your games and the levels played. We answer within one month.

You can also complain to the data protection authority of your country; in France, the CNIL (<https://www.cnil.fr>).

### 9. Age

Clatter Cat is not intended for children under 13. The game does not ask for your age. We do not knowingly collect data from children under 13; if you think this happened, write to us and we will delete those events.

### 10. Changes

If we change the data collected or how it is used, we update this page, change the date above and ask for your consent again in the game where the law requires it.

This text describes our practices; it is not legal advice.
