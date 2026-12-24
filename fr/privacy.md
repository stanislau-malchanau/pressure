---
title: Politique de confidentialité du carnet de tension
lang: fr
---

# Politique de confidentialité de Blood Pressure Diary & Report

*Ceci est une traduction. En cas de divergence avec la [version anglaise](../privacy), la version anglaise prévaut.*

Date d’entrée en vigueur : 2026-12-24

Cette politique explique comment Blood Pressure Diary & Report (affichée « Ma Tension » sur votre écran d’accueil, l’« App »), créée par Stanislau Malchanau (« nous »), traite vos informations. En bref : **nous ne collectons, ne vendons ni ne partageons vos données personnelles. Vos mesures restent sur votre iPhone, et dans l’app Santé d’Apple si vous la connectez. Aucun chiffre de tension ou de pouls n’est jamais envoyé, ni à nous, ni à nos statistiques, ni à qui que ce soit d’autre. L’App ne mesure pas la tension, n’est pas un dispositif médical et ne donne pas de conseils médicaux.**

## 1. Données conservées par l’App

L’App conserve sur votre appareil :

- vos mesures : la systolique et la diastolique, le pouls, la date, l’heure et le fuseau horaire, le bras, votre position, si votre tensiomètre a signalé un pouls irrégulier, et la provenance de la mesure (saisie, lue sur l’écran de votre tensiomètre ou reprise de Santé, avec le nom de l’app qui l’y a écrite) ;
- ce que vous ajoutez à une série : matin, journée ou soir, avant ou après un médicament, une note ;
- vos plans de mesure (par exemple 7 jours, matin et soir) et votre avancement dans ces plans ;
- ce que vous saisissez dans les Réglages : vos heures de lever et de coucher, votre bras et votre position habituels, l’objectif donné par votre médecin, les noms de vos médicaments, vos rappels, l’échelle de référence, la taille du texte, les sons et vibrations, le verrouillage par Face ID ;
- votre nom, uniquement si vous le tapez pour l’en-tête du rapport ;
- vos réponses aux questions du premier lancement.

Les mesures supprimées attendent 30 jours dans « Suppressions récentes », pour que vous puissiez les récupérer.

De nombreuses lois considèrent ces informations comme des données de santé. Elles ne quittent jamais votre appareil, sauf vers les endroits que vous choisissez vous-même : Santé (section 2) et un fichier que vous envoyez (section 8). Nous n’exploitons aucun serveur qui reçoit vos mesures, nous n’y avons pas accès, et l’App ne les envoie jamais à un service d’IA en ligne.

## 2. L’app Santé d’Apple

La connexion à Santé est facultative ; le carnet fonctionne sans elle. Si vous l’autorisez, l’App :

- écrit dans Santé la tension et le pouls de chaque mesure que vous ajoutez dans l’App ;
- lit dans Santé la tension et le pouls, pour que les mesures de l’app de votre tensiomètre (par exemple OMRON connect ou Withings) rejoignent le carnet ; elle peut être réveillée en arrière-plan lorsqu’une nouvelle mesure arrive ;
- lit vos pas et votre sommeil, uniquement si vous demandez à les comparer avec vos mesures sur la page « Observations » ;
- lit si l’Apple Watch vous a envoyé une notification d’hypertension possible, afin de pouvoir vous proposer une semaine de mesures à la maison à montrer à votre médecin.

Ce que l’App lit dans Santé reste sur votre iPhone. Les données de santé ne sont jamais utilisées pour la publicité ou le marketing, jamais vendues, jamais envoyées à nos statistiques d’utilisation (section 6), jamais stockées dans iCloud par l’App (section 3) et jamais partagées avec qui que ce soit. Santé conserve et synchronise ses propres données conformément à la Politique de confidentialité d’Apple (https://www.apple.com/legal/privacy/). Vous pouvez modifier à tout moment ce que l’App peut lire et écrire dans Réglages iOS > Confidentialité et sécurité > Santé > Ma Tension, ou dans l’app Santé.

## 3. iCloud

Si votre iPhone est connecté à iCloud, l’App peut synchroniser ceux de ses réglages qui ne disent rien de votre tension (par exemple les heures de lever et de coucher, le mode de rappel et votre bras habituel) par CloudKit d’Apple, dans la base de données privée de votre propre compte iCloud, afin de les retrouver sur un autre iPhone. Vos mesures, vos notes, vos médicaments et l’objectif de votre médecin ne sont jamais stockés dans iCloud par l’App ; sur un nouvel iPhone, les mesures reviennent de Santé, qui les transfère elle-même entre vos appareils. Nous ne pouvons ni voir ni lire vos données iCloud. Lorsqu’un réglage change, le service push d’Apple peut réveiller l’App pour qu’elle récupère la modification ; cette notification ne contient aucune de vos données. La sauvegarde iCloud de votre iPhone peut aussi inclure les données de l’App, selon les conditions d’Apple.

## 4. Notifications, widgets et Activités en direct

Les rappels de mesure sont programmés sur votre iPhone, et seulement si vous autorisez les notifications. Ils ne contiennent aucun chiffre. Les widgets lisent les données de l’App sur votre appareil ; sur l’écran verrouillé, ils masquent les chiffres jusqu’au déverrouillage de l’iPhone.

Si vous activez l’Activité en direct pour les matins et les soirs de votre plan de mesure, elle apparaît sur votre écran verrouillé à ces moments-là, même lorsque l’App n’est pas ouverte. Pour cela, l’App envoie à notre petit serveur relais le jeton push d’Apple qui permet de lancer l’Activité en direct, les heures que vous avez choisies et votre fuseau horaire. Aucune tension, aucun pouls, aucun nom, aucune adresse e-mail, aucun compte ni aucun identifiant d’appareil n’est envoyé. À l’heure dite, le serveur demande au service push d’Apple de lancer l’Activité en direct sur votre iPhone. Le serveur ne conserve le jeton et les horaires que tant que cette Activité en direct est activée, et les supprime lorsque vous la désactivez. Le serveur fonctionne sur Cloudflare Workers ; comme tout service internet, Cloudflare voit l’adresse IP d’une requête pendant qu’il la transmet et peut conserver pour une courte durée des journaux techniques à des fins de sécurité et de fiabilité, selon sa propre politique de confidentialité (https://www.cloudflare.com/privacypolicy/) ; nous ne conservons pas cette adresse. Si vous désactivez les Activités en direct de l’App dans Réglages iOS, rien n’est envoyé.

Si vous quittez l’App pendant la pause entre deux mesures, un compte à rebours reste sur votre écran verrouillé. Pour le mettre à jour et le retirer à temps, l’App envoie au même serveur le jeton push de ce compte à rebours, la phrase de la girafe et l’heure de fin ; le serveur les supprime aussitôt après. Les chiffres que vous venez de noter ne quittent pas votre iPhone. Désactiver les rappels dans l’App désactive les deux Activités en direct.

## 5. Achats

Les abonnements sont vendus et traités par Apple via l’App Store. Nous ne recevons pas vos informations de paiement. Apple indique à l’App si votre abonnement est actif, quelle formule vous avez choisie et son prix, si le renouvellement est activé et si une offre est disponible pour votre compte Apple. Apple indique aussi à notre serveur relais lorsqu’un abonnement est renouvelé, résilié, terminé ou remboursé ; nous n’utilisons ces informations que comme statistiques. La section 6 précise ce qui en est transmis à nos statistiques d’utilisation.

## 6. Statistiques d’utilisation et rapports de plantage

Pour savoir quelles fonctions aident et où l’App gêne, l’App envoie des signaux d’utilisation anonymes à TelemetryDeck, un service d’analyse de TelemetryDeck GmbH (Augsbourg, Allemagne) dont les serveurs sont dans l’UE. En dehors du moteur open source Godot, qui dessine le monde de la girafe et n’envoie rien, son code est le seul code de l’App qui ne vient ni d’Apple ni de nous.

Un signal désigne une action dans l’App : par exemple, qu’une étape du premier lancement a été terminée, ce qui vous gênait dans d’autres apps de suivi (dans une liste, comme « publicités » ou « données perdues »), quel plan de mesure a été commencé, si les rappels et Santé ont été activés, qu’une mesure a été ajoutée dans l’App (seulement comment : saisie ou lue sur l’écran du tensiomètre), qu’une fenêtre a été ouverte ou un rapport partagé, que l’écran d’abonnement ou une offre a été affiché, une formule choisie, ou un abonnement commencé, renouvelé, restauré, terminé ou remboursé, que l’App a demandé une évaluation ou, sous la forme d’un court code d’erreur, que quelque chose n’a pas fonctionné, par exemple que l’App Store ne répondait pas. Il est accompagné d’un horodatage arrondi à l’heure et d’informations techniques générales : les versions de l’App et d’iOS, le modèle de l’appareil, la langue, la région et le fuseau horaire, ainsi que des réglages d’affichage et d’accessibilité comme le mode sombre ou la taille du texte. Lorsqu’un abonnement commence ou se renouvelle, son signal indique aussi la formule, son prix converti en dollars américains, la devise et le pays de votre App Store, pour que nous puissions voir quelles formules sont choisies.

Un signal ne contient jamais votre tension, votre pouls, vos moyennes, l’objectif de votre médecin, vos médicaments, vos notes, la raison pour laquelle vous tenez le carnet, ce que l’App lit dans Santé, votre nom, votre adresse e-mail, votre compte Apple ou votre position. Votre installation n’est identifiée que par un identifiant aléatoire, que l’App combine à un sel cryptographique et hache avant l’envoi, de sorte que les signaux ne permettent pas de remonter jusqu’à vous ni de vous suivre d’une app à l’autre. TelemetryDeck ne conserve aucune adresse IP et n’utilise pas de cookies. Nous ne regardons ces signaux que comme des statistiques, pour améliorer l’App ; nous ne les vendons pas, ne les partageons pas avec des annonceurs et ne les utilisons pas pour vous suivre. L’App ne contient aucun code publicitaire ou de suivi et ne vous suit pas dans d’autres apps ou sur d’autres sites web.

Par ailleurs, si vous choisissez de partager des données d’analyse avec les développeurs d’apps dans Réglages iOS > Confidentialité et sécurité > Analyse et améliorations, Apple peut nous fournir des statistiques d’utilisation et des rapports de plantage agrégés et anonymes. Ils ne vous identifient pas.

## 7. Game Center

Si une session Game Center est ouverte sur votre iPhone, les succès obtenus pour la tenue régulière du carnet et pour les plans de mesure terminés sont transmis à Game Center d’Apple sous votre compte Game Center et traités conformément à la Politique de confidentialité d’Apple. Un succès indique seulement qu’une étape a été atteinte ; ni la tension ni le pouls ne sont envoyés, et il n’y a pas de classements. Nous ne recevons pas votre identité Game Center.

## 8. Appareil photo, Face ID et fichiers que vous envoyez

- **Appareil photo.** Si vous choisissez de lire les chiffres sur l’écran de votre tensiomètre, l’image est traitée sur votre iPhone, uniquement en mémoire vive. Elle n’est jamais enregistrée, jamais ajoutée à Photos et jamais envoyée où que ce soit.
- **Face ID ou Touch ID.** Si vous verrouillez le carnet, c’est iOS qui vérifie votre identité et répond à l’App uniquement par oui ou par non. L’App ne reçoit jamais les données de votre visage ou de votre empreinte.
- **Le rapport.** Le PDF pour votre médecin et le tableau CSV sont créés sur votre appareil et ne vont que là où vous les envoyez avec la feuille de partage. Ils contiennent les mesures, les heures, les remarques, les notes, les médicaments et l’objectif de la période choisie, ainsi que votre nom si vous l’avez tapé : ne les partagez donc qu’avec des personnes de confiance.

## 9. Informations de santé

L’App est un carnet pour les chiffres de votre propre tensiomètre et un rapport pour votre médecin. **L’iPhone ne mesure pas la tension, et l’App non plus.** L’App ne met sur vos mesures aucune étiquette comme « élevée » ou « stade 1 ». Les moyennes sont de l’arithmétique simple. La page sur la façon dont les médecins lisent les chiffres mesurés à la maison présente des échelles de référence publiées (American Heart Association, Société européenne de cardiologie, Société japonaise d’hypertension), et « Observations » décrit ce qui se voit dans vos mesures, à côté de travaux de recherche publiés ; il s’agit dans les deux cas d’informations générales, et non d’un jugement sur vous. L’App n’est pas un dispositif médical, ne diagnostique, ne traite et ne prévient aucune affection et ne donne pas de conseils médicaux. Parlez toujours à un médecin de votre tension et de vos médicaments.

## 10. Ce que l’App ne fait pas

L’App ne lit pas votre position, vos contacts, votre photothèque ni votre microphone, et elle n’a ni compte, ni connexion, ni publicité, ni messagerie, ni fil public.

## 11. Enfants

L’App ne s’adresse pas aux enfants de moins de 13 ans et ne collecte sciemment aucune information personnelle auprès de qui que ce soit, y compris des enfants de moins de 13 ans (ou de l’âge équivalent dans votre pays). Tout ce qu’une personne saisit reste sur son appareil et dans sa propre app Santé.

## 12. Conservation et suppression des données

Les données sont conservées aussi longtemps que vous les gardez. Vous pouvez supprimer une mesure dans l’App à tout moment ; elle attend 30 jours dans « Suppressions récentes », puis disparaît de l’App. Une mesure que l’App a écrite dans Santé y est supprimée au même moment (et réécrite si vous la récupérez) ; une mesure d’une autre app peut être masquée dans le carnet et supprimée dans l’app Santé. Vous pouvez supprimer tout ce que l’App conserve en supprimant l’App, et ses réglages dans iCloud dans Réglages iOS > [votre nom] > iCloud > Stockage > Ma Tension. Comme nous n’en détenons aucune copie, nous n’avons rien d’autre à supprimer. Les signaux d’utilisation sont anonymes et ne peuvent pas être rattachés à vous, et notre serveur relais ne conserve aucun horaire d’Activité en direct une fois que vous l’avez désactivée : il n’existe donc, ni d’un côté ni de l’autre, aucune donnée personnelle à rechercher ou à supprimer.

## 13. Vos droits

Selon l’endroit où vous vivez (par exemple en vertu du RGPD dans l’UE, du UK GDPR au Royaume-Uni, du CCPA/CPRA en Californie, du My Health My Data Act de l’État de Washington, de l’APPI au Japon, de la PIPA en Corée ou de la LGPD au Brésil), vous pouvez avoir le droit d’accéder à vos données personnelles, de les rectifier, de les supprimer ou de les transférer, ainsi que de vous opposer à leur traitement ou de le limiter. Comme nous ne détenons pas vos données, vous pouvez exercer ces droits directement sur votre appareil, dans Santé et dans iCloud, comme décrit ci-dessus ; le fichier CSV et l’exportation propre à Santé vous donnent vos mesures. Vous pouvez aussi nous contacter pour toute demande ou question, et déposer une réclamation auprès de l’autorité de protection des données de votre pays.

Nous ne vendons ni ne partageons d’informations personnelles au sens du CCPA/CPRA, et nous ne vendons pas de données de santé des consommateurs.

## 14. Modifications

Si cette politique change, nous mettrons à jour la date d’entrée en vigueur ci-dessus et, en cas de modification importante, nous vous en informerons dans l’App.

## 15. Contact

Stanislau Malchanau, Biélorussie
E-mail : 7tam.official@gmail.com
