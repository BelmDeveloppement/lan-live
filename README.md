# LAN Live : application d'interaction (jeu 22)

© 2026 SAS BELM DEVELOPPEMENT. Tous droits réservés.

## Version v20 (moteur commun, règle 41)
- Le relais, le test final noté (tirage, ordre par étudiant, barème, correction, questions neutralisées) et les exports viennent du moteur commun `BelmDeveloppement/moteur-jeuxlive`, relié par sous-module (`vendor/moteur-jeuxlive`).
- Pseudo, nom et prénom sont saisis à l'inscription (nom et prénom réservés à l'enseignant, jamais affichés ni projetés). Réponses et identité transmises en clair par le relais (conservé 24 h), plus de chiffrement ECDH.
- Export ZIP `22-AAAA-MM-JJ.zip` : synthèse, classement avec deux notes sur 20 (test final et cours « au fil de l'eau »), détail par étudiant, classement par points de cours, détail des Questions de cours, signalements. Refusé sans la clé de la tour.
- Publication par GitHub Pages (workflow `Pages jeu 22` sur main).

## Version v19 (deck 500 diapos, 152 questions)
- 8 nouvelles questions (ACL, protocoles, STP) ; 4 schémas redessinés.
- Signaler (joueur et tour, hors ligne, revue du backlog), Rappel par page, Nouvelle partie, avatars et classement en barres, correction très détaillée dans la tour, QR « secours téléphone » (PC en premier), joueur non compté deux fois s'il change d'appareil.
- Test final noté : 50 questions tirées d'une banque de 600 (12 thèmes), barème +1 / −1/3 / 0, identité distincte du pseudo, données dans le navigateur de la tour, export ZIP .xlsx (convention exports).

Pages : `joueur.html`, `enseignant.html` (tour de contrôle, protégée par un code), `classement.html` (écran projeté).
Publier avec GitHub Pages (branche main, racine).

## Version v14 (deck 357 diapos)

- 144 questions numérotées 1 à 144, dont 6 questions « nuage de mots » (3 mots par étudiant, 50 points par mot attendu trouvé, synonymes acceptés, masquage et fusion de mots par l'enseignant, nuage en direct sur l'écran projeté).
- Nouvelle question sur l'injection LDAP (remplace la question sur le RDN).
- Diapo de réponse associée à chaque question : arriver dessus corrige automatiquement la question en cours (mode automatique).
- Lien depuis le PowerPoint vers `classement.html` sans paramètre : rouvre la dernière séance lancée sur ce navigateur.

## Version v17 (deck 471 diapos)
- Pages de cours ajoutées avant les questions qui utilisaient des notions non enseignées (commandes Linux et Windows, RADIUS, EAP, hachage, cycle de vie des identités) ; quatre exercices « À vous » avec corrigé ; pages AGDLP et rôles 802.1X déplacées avant leurs questions. Aucune question ajoutée ni renumérotée : seuls les numéros de pages changent.

## Version v16 (deck 456 diapos)
- Numéros de pages mis à jour (deux pages de cours LDAP ajoutées avant la question 65) ; aucune question ajoutée ni renumérotée.
- Les « Séries » et exercices en groupe du cours deviennent des exercices individuels (sans numéro de série dans le deck).

## Version v15 (deck 454 diapos)

- Le PowerPoint pilote les écrans : page de question = question ouverte ; page suivante (réponse) = clôture et correction envoyée aux joueurs. Commandes manuelles réservées au « Mode secours ».
- Drapeau « ⚑ tous ont répondu » sur la tour de contrôle et sur l'écran projeté ; la fin du chrono ne ferme plus la question.
- « Question N » (numéro du PowerPoint) affiché partout ; correction détaillée (démarche, pourquoi pas les autres, rôle, pilotage) sur la tour ; démarche et rôle sur l'écran joueur.
- Adresse joueur fixe : `joueur.html` sans paramètre ouvre la séance du cours (séance « réelle » à adresse fixe) ; `classement.html` sans paramètre ouvre la dernière séance (ou celle du cours).

## v19.1 (12/12/2026)
Banque de 600 questions rééquilibrée : la bonne réponse n'est plus repérable par sa longueur (28 % des cas contre 81 %), plus de précision entre parenthèses réservée à la bonne réponse, mots absolus répartis, répartition A/B/C/D 26/26/24/24 %.

## v19.2 (13/12/2026)
Signaler pendant le test final : le signalement reprend l'identifiant de la question de la banque (et sa position chez l'étudiant) ; case « Cette notion n'a pas été vue en cours » (type « Question non vue en cours ») ; dans la tour de contrôle, la question signalée est affichée avec sa bonne réponse et son explication, et le bouton « Neutraliser cette question » la retire du calcul de toutes les notes (note sur 20 recalculée sur les questions restantes, rétablissement possible, exports mis à jour : colonnes dédiées dans Signalements.xlsx, mention « neutralisée » dans les détails et la synthèse).

## v19.3 (13/12/2026)
Bouton « Aperçu joueur » dans la tour de contrôle (règle 39) : écran joueur en lecture seule, ouvert dans la TDC, qui suit la séance en direct avec le bandeau « Aperçu joueur · non compté ». Rien n'est envoyé au relais, aucun point, aucun joueur ajouté, rien n'est écrit dans le navigateur ; le bouton Signaler y est désactivé. Code de séance contrôlé (règle 40) : 16 caractères.

## v19.4 — correction de la banque de 600 questions
- Clés de réponse corrigées (B017, B021, B036, B071, B332) et question B177 reconstituée (une seule bonne réponse) ; distracteurs B127 et B223 remplacés ; formulations B437, B464, B494, B393, B569 précisées après vérification dans les sources.
- Seul le bloc chiffré de la banque change ; le code de la tour de contrôle est inchangé.

© 2026 SAS BELM DEVELOPPEMENT. Tous droits réservés.

## Correctif de reprise sur un autre appareil (test final)
Le jeu 22 gère la reprise par un alias (nouvel appareil → ancien identifiant, `G.al`) : aucune ligne en double. Défaut corrigé : le résultat du test final envoyé depuis le nouvel appareil était rejeté, car l'identifiant chiffré dans le message ne correspondait plus à l'identifiant remplacé par l'alias. La TDC garde désormais l'identifiant d'origine (`opid`) pour cette vérification.

© 2026 SAS BELM DEVELOPPEMENT. Tous droits réservés.

## v19.5 : synchronisation avec le PowerPoint v21
- Question 117 : la correction ne s'appuie plus sur « CNIL et ANSSI : 12 caractères » ; elle cite la délibération n° 2022-100 de la CNIL (80 bits d'entropie minimum, 12 caractères de 4 types en exemple équivalent). Énoncé reformulé en conséquence.
- Bouton Rappel : les pages « Rappel · … » sont intitulées « Synthèse · … » ; la page « Une ligne de /etc/shadow » affiche l'anatomie d'une ligne et le tableau des préfixes.
- Le code de la tour de contrôle est inchangé.

© 2026 SAS BELM DEVELOPPEMENT. Tous droits réservés.

