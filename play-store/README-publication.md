# Mon Coran – Lire & Écouter | Préparation Google Play

**Éditeur : Sync 30 Numérique** · **Prix : 0 € définitivement** · **Publicités : non** · **Achats intégrés : non**.

## Applications indépendantes

| Canal | Module | applicationId | Distribution |
| --- | --- | --- | --- |
| Personnel | `app` | `com.chk.coran` | APK signé GitHub Releases, mise à jour via SkillMajAuto |
| Google Play | `playApp` | `com.sync30.moncoran` | AAB signé et mises à jour exclusivement par Google Play |
| Test Play | `playApp` debug | `com.sync30.moncoran.dev` | APK QA distinct |

La version personnelle **ne doit pas être désinstallée**. Les données et favoris des deux packages sont séparés. Aucun transfert automatique des données n'est garanti.

## Branches et compilation

Source : `Chasmet/Coran`. Branche de préparation : `feature/play-sync30-coran-20261115`.
Branche principale distribuée : `main`.

- `./gradlew :app:assembleDebug` : APK personnel debug.
- `./gradlew :playApp:assembleDebug` : APK de test Google Play (différent).
- `./gradlew :playApp:bundleRelease` : AAB (sans signature valide si les secrets sont absents).
- Le workflow `.github/workflows/google-play.yml` déclenche la compilation de test sur la branche et utilise le signataire Coran existant via OIDC pour la release signée **uniquement sur main**.

**Ne jamais importer un AAB construit sur la branche sans signature confirmée.** La première release Play nécessite la comparaison de l'empreinte du certificat d'upload à la console, l'inspection du manifeste AAB, et la vérification du versionCode.

## Identité Play à verrouiller avant le premier import

- Nom choisi et confirmé par capture Play Console : Mon Coran – Lire & Écouter
- La fiche **Mon Coran – Lire & Écouter** existe dans Play Console (tableau de bord et fiche française en brouillon vérifiés le 15/11/2026). Le module Play utilise `com.sync30.moncoran` ; vérifier que l'identifiant est accepté à l'import du premier AAB.
- App : oui ; Free : oui ; Billing : non ; ads : non
- API cible : 36 ; Android min 24 pour la version Play (à confirmer contre l'artefact)
- Catégorie suggérée : Livres et références
- Éditeur public : Sync 30 Numérique (compte Organisation)
- Contact : vérifier sur l'application Play le site et l'email professionnels réellement actifs avant de les enregistrer
- Ne pas reprendre mécaniquement les anciens liens PNTR ou Render : ils divergent dans les dossiers datés

## Checklist avant une soumission

1. Tests GitHub Actions verts, vérification du paquet, de la signature et du versionCode.
2. Test réel sur téléphone : 3 langues, 114 sourates, lecture, favoris, cache, lecteur audio, téléchargement, arrêt/reprise, hors réseau.
3. Tester les permissions et notification du service audio Android 14–16.
4. Confirmer les droits des traductions et récitations et afficher les crédits. Source Al Quran Cloud et les auteurs respectifs.
5. Politique de confidentialité **propre au Coran**, accessible en HTTPS.
6. Déclaration Data safety basée sur le trafic réseau réel vers `api.alquran.cloud` et CDN, sans réponse inventée.
7. Assets véritables : icône 512x512, bannière 1024x500 et captures originales en français/anglais/arabe.
8. Fiche Play enregistrée, IARC, public cible, pays, statut commercial (trader) et déclarations correctes.
9. AAB uploadé, release soumise, statut « en cours d'examen », puis « Production Active » séparément confirmés.
10. Vérifier installation depuis Play, données et mises à jour.

## État vérifié au 15 novembre 2026 (18 h, France)

- **FAIT** : application « Mon Coran – Lire & Écouter » retrouvée sur la console Google Play. La fiche principale en français est en **brouillon** et comporte déjà le nom, la description courte et la description longue (respectivement 26/30, 73/80 et 1237/4000 caractères dans la console).
- **FAIT** : code Play séparé du canal personnel, avec package `com.sync30.moncoran`, API cible 36, 0 publicité, 0 achat intégré et mises à jour externes désactivées.
- **TESTÉ** : workflow de préparation GitHub Actions **exécution n° 12**, statut **success**, branche `feature/play-sync30-coran-20261115`, commit `092838fcd8afdab3affd37711e747ede504582db` ; archive APK QA `coran-play-test-12`. La compilation de contrôle de l'AAB n'est **pas** une validation de signature.
- **FAIT (inventaire local CHK)** : `Categories/Images/application/application religieuse/application Coran/image visuel et logo/Play_Store_Prepa` contient `01_Logo_Mon_Coran_512x512.png` (512×512), `02_Banniere_Mon_Coran_1024x500.png` (1024×500) et les captures `tmp_03_Accueil.jpg`, `tmp_04_Francais.jpg`, `tmp_05_Anglais.jpg`, `tmp_06_Arabe.jpg`. La capture Accueil mesure 935×1920, soit un ratio de plus de 2:1 : vérifier les quatre captures avant import (préférer 1080×1920 sans déformer l'interface).
- **BLOQUÉ / À FAIRE** : l'ancienne tentative de signature distante sur la branche a renvoyé HTTP 403 (exécution n° 11) ; le workflow a été corrigé pour ne signer qu'à partir de `main`. **Aucun AAB signé Play n'a été vérifié ou importé.**
- **À FAIRE** : valider les droits des traductions et récitations, publier la politique de confidentialité propre à l'application sur une URL HTTPS, vérifier le contenu du formulaire Data safety et finaliser les déclarations de Console.
- **À FAIRE** : téléverser l'icône, la bannière et les captures conformes, enregistrer la fiche, contrôler la signature AAB, tester en interne, puis seulement envisager la soumission.
- **STATUT** : la PR `#1` reste en **brouillon** ; la branche `main`, le package personnel et son canal de mises à jour ne sont pas modifiés par cette préparation. Google Play **non publié** ; aucune revue Google en cours n'a été constatée.
- **SÉCURITÉ** : aucun certificat privé, jeton ou mot de passe ajouté aux notes ou au dépôt.

## Suivi complémentaire du 15 novembre 2026 — 19 h 45

- **FAIT ET VÉRIFIÉ** : dans Play Console pour « Mon Coran – Lire & Écouter », le formulaire **Ads / Publicités** a été enregistré sur **« No, my app does not contain ads »**. Vérification après rechargement : radio « No » encore sélectionné. Retour au tableau de bord : **« 1 of 11 complete »**, rubrique Ads cochée.
- **NON VALIDÉ** : formulaire **Sign in details** : option « No » (aucune partie restreinte, pas de compte ni de paiement) sélectionnée à l'écran mais non persistante au rechargement ; tableau de bord resté à 1/11. Ne pas annoncer cette tâche terminée.
- **BLOQUÉ** : navigation vers le formulaire « Government apps » sans résultat confirmé ; navigateur Android partagé avec d'autres onglets et actions concurrents. Ne pas rejouer de clic incertain sans inspection de la page.
- **FAIT, NON DÉPLOYÉ** : politique `coran-confidentialite.html` créée dans `Chasmet/sync30`, commit `12a46035faeb9099d4766e596a2d29e7808d7e62`. L'URL `https://sync30.onrender.com/coran-confidentialite.html` a répondu HTTP 404 au contrôle. L'accès Render demande explicitement une sélection d'espace de travail confirmée par le propriétaire ; aucun service Render n'a été modifié. Ne PAS inscrire une URL en HTTP 404 dans Play Console.
- **TESTÉ** : Google Play CI n° 16, commit `2d83e528af96ac11a506454b3a92c152c49b1d21`, terminé success avec APK de test. Pas d'AAB signé release ; signature réservée à main.
- **RESTE** : confirmer l'espace Render, rendre la politique accessible publiquement en HTTPS, finaliser 10 tâches Play Console, vérifier licences de contenus audio/traductions, obtenir et valider l'AAB release signé, tester la piste interne, soumettre puis vérifier le statut exact. Branche `main` et package personnel `com.chk.coran` préservés.


## Reprise du 15 novembre 2026 — contrôle après 21 h (heure de France)

- **TESTÉ — Play Console : 5/11 tâches cochées.** Après navigation sur le tableau de bord de *Mon Coran – Lire & Écouter* (ID application 4972931573060769119), les tâches Sign in details, Ads, Government apps, Financial features et **Health** apparaissent cochées. Health était auparavant incertaine : la sauvegarde est maintenant confirmée par le tableau de bord.
- **TESTÉ — Store settings :** type d'application **App** et catégorie **Books & Reference** affichés après chargement de la page réelle ; la catégorie est persistée, inutile de la refaire. Les champs email, téléphone, site des coordonnées de la fiche apparaissent encore vides ; aucun enregistrement de contact confirmé.
- **RESTE :** Privacy policy, Content rating, Target audience, Data safety, Store settings (coordonnées), Store listing (confirmation finale). La déclaration de transparence des visuels IA doit aussi être relue.
- **FAIT — Code :** ajout d'un bouton « Politique complète » dans la fenêtre Confidentialité des réglages de la variante Play. Il ouvre l'URL prévue https://sync30.onrender.com/coran-confidentialite.html. Commit `aceeb24087c576d78035e0d347a9c1cc2527c084`; fichier relu sur la branche. Le paquet personnel existant n'a subi aucune installation/désinstallation.
- **TEST DOCUMENTAIRE — droits :** conditions d'Al Quran Cloud consultées (https://alquran.cloud/terms-and-conditions). Le texte coranique est utilisable avec fidélité et attribution ; les traductions et les récitations restent sous droits de leurs auteurs, et les enregistrements sont autorisés pour des usages personnels/éducatifs sous les conditions du fournisseur. Les crédits nominaux sont déjà visibles dans les réglages et la proposition de fiche. Le test sur APK final et le contrôle des éditions/audio restent nécessaires.
- **CONFIDENTIALITÉ / RENDER :** fichier HTML présent sur GitHub `Chasmet/sync30` branche main ; URL publique non revalidée en HTTP 200 durant cette reprise. Ne pas renseigner une URL non vérifiée sur Play. L'API Render a révélé un espace de travail « My Workspace » mais demande une confirmation préalable de sélection avant de consulter ou modifier les services ; aucune mutation Render effectuée.
- **SIGNATURE :** workflow de CI de préparation vérifié ; signature release strictement réservée à main. Aucun nouveau certificat ni AAB signé contrôlé, aucun envoi à Play et aucune publication.
- **NOTES CHK :** CHK Agent Browser a retourné « Navigateur hors ligne » à la lecture des notes. La présente section GitHub conserve les observations en attendant leur synchronisation vers les notes CHK. Ne pas annoncer que les notes Android ont été actualisées.


## État confirmé 16 novembre 2026 — Console Google Play

- **FAIT — Play Console** : les 11 formalités initiales sont enregistrées. Transition vérifiée : Target audience coché à 10/11, puis sauvegarde de Data safety et disparition des formalités initiales du tableau de bord. Pistes de test déverrouillées ; ceci ne signifie pas publication.
- **Data safety enregistrée** : App interactions (Collected + Shared), données nécessaires aux fonctionnalités, requêtes HTTPS, aucun compte, demandes de suppression via https://sync30.onrender.com/coran-confidentialite.html. Trafic réel et pratiques des tiers à vérifier.
- **Fiche Play** : catégorie Books & Reference, contact professionnel et politique HTTPS enregistrés ; français, icône, bannière et 4 captures ; IARC et autres déclarations cochés. Produit Free, sans publicité, achat ni abonnement.
- **Dernier contrôle CI connu** : run GitHub Actions n°18, commit 97fb83911bcfc39f7678565704e3a688c3ffd2b2, artefact coran-play-test-18 = APK QA uniquement. Ne pas confondre bundle de contrôle et AAB release signé.
- **TEST INTERNE** : 0/3 tâches terminées au tableau de bord : tester(s), nouvelle release puis confirmation. Aucun AAB signé téléversé.
- **SIGNATURE** : .github/workflows/google-play.yml ne signe que sur branche main avec signataire OIDC existant et vérification SHA-256. Ne pas fusionner la PR préparatoire avant validation des licences et tests. AAB release signé non produit/vérifié.
- **LICENCES** : Al Quran Cloud autorise les textes fidèles avec attribution mais les traductions/récitations appartiennent à leurs titulaires. Vérifier droits pour publication par entreprise individuelle, même sans publicité et gratuite.
- **PERSONNELLE** : préserver com.chk.coran et ses données ; com.sync30.moncoran (public) et com.sync30.moncoran.dev (test) restent distincts.
- **NON FAIT** : test réel AAB signé, piste interne active, soumission en revue, publication en production.


## Promotion et état vérifié — 28 novembre 2026

- **FAIT / VÉRIFIÉ (Google Play Console CHK Browser Local 3)** : l'application publique « Mon Coran – Lire & Écouter » est désormais en **Production**, package `com.sync30.moncoran`, dernière mise à jour indiquée **16/11/2026** ; carte d'accueil : **1 appareil actif mensuel**, acquisition des appareils « – » (chiffre indisponible, ne pas assimiler à zéro).
- **FAIT / VÉRIFIÉ (fiche publique)** : `https://play.google.com/store/apps/details?id=com.sync30.moncoran` accessible ; nom, éditeur Sync 30 Numérique, catégorie Livres et références, application gratuite sans publicité, abonnement ni achat intégré. Compteur public « 0+ téléchargements » : ne pas convertir en nombre exact.
- **FAIT (prospection éditoriale via Gmail, 3 confirmations SENT)** : 3 prises de contact individuelles envoyées à AJIB.fr, Oumma.com et Al-Kanz.org, avec le lien Google Play vérifié. Objet : demande d'essai, découverte éditoriale ou modalités de partenariat sans engagement de dépenses. Aucun placement ni retour de ces médias encore confirmé ; aucune campagne publicitaire achetée.
- **FAIT (site promotionnel)** : commit `bda1d5eacc1fa919b2261698ed17b1eccc38f056` sur `Chasmet/sync30/main`, fichier `applications/mon-coran.html`. Ajout métadonnées Open Graph et Twitter, balisage SoftwareApplication, FAQ sur gratuité/hors connexion/langues, liens de partage WhatsApp et Telegram. **Source GitHub relue** ; déploiement public et indexation/aperçus sociaux à vérifier distinctement.
- **PRÉCAUTION** : `com.chk.coran` (APK personnel) et `com.sync30.moncoran` (Play) sont deux modules séparés dans le même dépôt ; aucune mutation ni désinstallation de l'APK personnel.
- **CONFIDENTIALITÉ** : la fiche Play publique déclare collecte et partage de la catégorie « Activité dans l'application ». Les documents d'audit rappellent l'usage de fournisseurs audio/texte tiers. Une vérification ultérieure du trafic réel et de la déclaration reste recommandée ; ne jamais promettre « aucune donnée partagée ».
- **BLOQUÉ (notes CHK)** : connexion des notes CHK Agent Browser indisponible (« Navigateur hors ligne »), donc journal conservé dans ce fichier pour reprise. Ne pas annoncer la synchronisation des notes Android.
- **RESTANT À FAIRE** : suivre les réponses des 3 médias ; mesurer les acquisitions via Play Console ; vérifier le site déployé après le commit et les clics sociaux ; préparer des publications courtes et tester leur conversion sans sollicitation abusive ou faux avis.


## Promotion batch de 30 — 28 novembre 2026

- **FAIT / VÉRIFIÉ :** campagne de prospection éditoriale pour la version Google Play `com.sync30.moncoran`, avec le message approuvé par le propriétaire, envoyée en **30 emails individuels**. Gmail a renvoyé **30 IDs de messages** et le statut d'envoi pour chaque destinataire, répartis en 3 lots de 10. Aucun échec immédiat signalé.
- **DÉDOUBLONNAGE :** 30 adresses professionnelles distinctes identifiées sur des sites d'organisations ou documents publics et vérifiées avant envoi par recherche `in:sent`, sans précédent trouvé ; les 3 médias contactés précédemment (AJIB, Oumma, Al-Kanz) ont été exclus du lot.
- **CIBLES :** Al Arab TV ; Mosquée Essalam Gaillon ; Mosquée Antony ; Mosquée Al Hijra La Roche-sur-Yon ; Mosquée Le Bourget ; Mosquée de l'Union Montpellier ; Centre Ibn Khaldoun Rennes ; Mosquée Hautepierre Strasbourg ; Mosquée Badr Lille-Moulins ; Mosquée Salam Strasbourg ; Centre Musulman Marseille ; ACTTL Lille ; Grande Mosquée Nantes (AIOF) ; Mosquée Aïcha Montpellier ; Mosquée Rahma Toulouse ; Mosquée Mirail Toulouse ; Mosquée Al Fajr Marseille ; Grande Mosquée Strasbourg ; Grande Mosquée Tours ; Mosquée Limoges Nord ; AMO45 Orléans ; Grande Mosquée Clermont-Auvergne ; Mosquée En Nour Nice ; AMMOI La Courneuve ; CIMG Clermont-Ferrand ; Association El Imane Dijon ; CCIFC Besançon ; UMR Bourgogne-Franche-Comté ; Grande Mosquée Amiens ; RAMF presse.
- **CONTENU :** titre « Découverte de Mon Coran – Application Android 100 % gratuite » ; présentation des 114 sourates, langues français/arabe/anglais, audio et lecture hors connexion, absence de publicité/abonnement/achat intégré ; URL officielle `https://play.google.com/store/apps/details?id=com.sync30.moncoran`. Proposition de partage volontaire, suggestions d'amélioration et possibilité de ne recevoir aucune relance.
- **IMPORTANT :** le statut Gmail SENT n'est pas une preuve de remise ni d'ouverture ; aucun téléchargement supplémentaire attribué à la campagne n'a été vérifié. Ne pas promettre de réponse, de publication éditoriale ni de nombre d'installations.
- **CONFIDENTIALITÉ :** aucune liste d'adresses ni identifiant Gmail de message n'est ajouté au dépôt public ; ceux-ci restent uniquement dans le compte Gmail connecté et le compte rendu de la conversation.
- **BLOQUÉ :** notes CHK Android indisponibles (navigateur hors ligne lors de la dernière tentative). Cette annexe GitHub est la reprise durable du suivi en attendant la synchronisation.
- **RESTE À FAIRE :** lire les éventuels retours / rejets de distribution ; respecter les oppositions ; mesurer les visites/installations en Play Console, idéalement via liens de campagne traçables conformes au RGPD. Pas de relance non demandée et pas de nouvel envoi automatique créé.


## Promotion — deuxième lot de 30 nouveaux contacts — 28 novembre 2026

- **FAIT / VÉRIFIÉ :** 30 emails professionnels individuels envoyés en 3 lots de 10, confirmations Gmail comportant 30 identifiants distincts et réponses SENT. Les destinataires sont 30 organismes religieux/culturels identifiés via des adresses publiques ; aucune adresse de particulier n'a été cherchée ou utilisée.
- **FAIT / DÉDOUBLONNAGE :** recherche Gmail préalable en trois groupes `in:sent` sans résultats pour les 30 adresses de ce nouveau lot ; les 30 organismes sont différents des 30 organisations contactées lors de la campagne précédente ainsi que des 3 médias initiaux.
- **ORGANISMES CONTACTÉS :** Grande Mosquée de Lyon ; Mosquée Es-Salem Lyon ; Mosquée de Gerland Lyon ; Grande Mosquée de Metz ; Centre Culturel et Islamique de Brest ; Fédération des Musulmans-Français d’Alsace-Lorraine ; Mosquée de Versailles ; Association Culturelle des Musulmans de Quimper ; Conseil départemental du culte musulman de la Loire ; Mosquée Emir Abdel-Kader Annecy ; Solidarité Musulmane de Caux-Austreberthe ; Association Salem Annecy ; Centre An-Nour Mulhouse ; Mosquée de Draveil ACMD ; Mosquée de Talence ; Mosquée de Muret ; Association des Musulmans Unis de Grenoble ; Mosquée de Cherbourg ; Grande Mosquée d’Angers ; Mosquée de Massy ; Mosquée de Villejuif ; Mosquée Foi et Unicité Sarcelles ; Mosquée Sahaba Créteil ; Institut Français de Civilisation Musulmane Lyon ; Association Islamique et Culturelle du Calvados ; Mosquée de Cholet ; Grande Mosquée d’Évry-Courcouronnes ; Mosquée Lumière et Piété Nîmes ; Mosquée Okba Ibn Nafaa Nanterre ; Centre cultuel Poissy La Coudraie.
- **OBJET :** « Découverte de Mon Coran – Application Android 100 % gratuite » ; message présenté de manière personnalisée à chaque organisme, reprenant le modèle approuvé (114 sourates, français/arabe/anglais, récitations, écoute hors connexion après téléchargement, gratuit sans publicité/abonnement/achats intégrés). Lien Google Play officiel : `https://play.google.com/store/apps/details?id=com.sync30.moncoran`. Possibilité de refuser toute relance.
- **BILAN CUMULÉ :** 3 prises de contact initiales (AJIB.fr, Oumma.com, Al-Kanz.org), 30 emails dans le premier lot, 30 emails dans le deuxième lot, soit **63 envois Gmail confirmés** pour la promotion de cette application à ce stade. Ce nombre ne démontre ni la bonne remise ni la lecture et ne correspond pas à un nombre de téléchargements.
- **PROTECTION / DONNÉES :** ne pas enregistrer les emails publics ni les IDs Gmail dans le dépôt public. Pas de campagne payante ni d'emails adressés à des individus ciblés en raison de leur religion.
- **À FAIRE :** détecter les rebonds, respecter les refus, lire les éventuelles réponses, mesurer les installations/référents dans Google Play Console, éviter les relances ou doubles envois. Les notes CHK Android doivent être synchronisées si le navigateur redevient accessible.


## Promotion — troisième lot de 30 contacts professionnels — 28 novembre 2026

- **FAIT / VÉRIFIÉ (Gmail) :** 30 emails individuels envoyés, chaque envoi confirmé par un identifiant de message Gmail, en trois lots de 10 (10/10 + 10/10 + 10/10). Aucun échec immédiat retourné par l'API. Recherche Gmail préalable `in:sent` sur chacune des 30 adresses, aucun envoi antérieur détecté.
- **DESTINATAIRES (noms d'organisations, adresses exclues du dépôt public) :**
  - Série 1 : Mosquée de Blagnac ; Centre musulman de Vaulx-en-Velin ; Grande Mosquée de Belfort ; CIMG Belfort ; Mosquée Assalam de Quetigny ; Mosquée de Tremblay-en-France ; ACFM Rouen ; Association des Musulmans du Havre ; Mosquée de Persan ; CIVE Val d’Europe.
  - Série 2 : Institut IESIP Paris ; Institut Al Firassa ; Association Lillah ; Institut L’Arche de Noé ; ACM Pontault-Combault ; Les Marches du Savoir ; Association Nour ; Centre El Houda Villerupt ; Madrassah An Nour Bondy ; Mosquée de Nogent-sur-Oise.
  - Série 3 : Ulucami Goussainville ; Centre culturel franco-turc Bourg-en-Bresse ; AIFML Lauterbourg ; Sendaara Mulhouse ; ACMEF Fresnes ; UCMA Aube ; Mosquée Al Houda Lille ; ACCJMV Toulon / Pont du Las ; Association École Okba Ibn Nafaa Nanterre ; Centre Al Ihssane Château-Thierry.
- **MESSAGE :** modèle validé (« Découverte de Mon Coran – Application Android 100 % gratuite ») personnalisé au nom de la structure ; 114 sourates, texte arabe, traductions FR/EN, audio, favoris, hors connexion après téléchargement, gratuit sans publicités/achats intégrés/abonnement. Lien : `https://play.google.com/store/apps/details?id=com.sync30.moncoran`. Proposition de partage volontaire et absence de relance si non pertinent.
- **BILAN CUMULÉ** de cette campagne : 3 premiers médias (AJIB/Oumma/Al-Kanz) + 30 premier lot + 30 deuxième lot + 30 troisième lot = **93 envois Gmail confirmés** au total. Ces confirmations ne prouvent ni la délivrabilité, ni l'ouverture, ni les téléchargements.
- **PROTECTION :** aucun nom d'individu, aucune adresse de destinataire ni identifiant Gmail conservé dans ce dépôt GitHub public ; la sélection s'est concentrée sur des contacts professionnels publiquement accessibles. Respecter les refus/oppositions, éliminer les éventuels rebonds des prochains envois.
- **RESTANT À FAIRE :** vérifier les rebonds / réponses de la campagne, les nouveaux appareils/installations Google Play et la réalité d'éventuelles retombées (sans inventer le ROI). Synchronisation des notes CHK Android à retenter seulement si l'application connectée est accessible ; ne pas annoncer les notes mises à jour sans confirmation.


## Transmission de campagne de prospection — 30 novembre 2026 (aucun nouvel envoi après l'arrêt demandé)

- **PÉRIMÈTRE** : promotion de l'application publique `Mon Coran – Lire & Écouter` (`com.sync30.moncoran`), éditeur Sync 30 Numérique. Objectif demandé pour la session X : 5 nouvelles réponses pertinentes, non du spam.
- **FAIT / TESTÉ — X** : **4 réponses écrites avec le compte `@SkypieaC` ont été publiées et observées dans les fils pendant la session du 30/11/2026** :
  1. `https://x.com/Smariamasow/status/1805907036594737438` (discussion autour d'une application de lecture).
  2. `https://x.com/b_savared/status/2030010994982863202` (demande de recommandation d'une application Coran).
  3. `https://x.com/rayanoff_/status/1907520013772238901` (recherche d'une application en français sur téléphone).
  4. `https://x.com/MawahibuLiebe/status/2124531086592209129` (demande récente d'application pour lire et écouter le Coran).
- **ATTENTION DOUBLON** : lors de la vérification de la discussion `@b_savared`, une réponse antérieure de `@SkypieaC` était également visible. La méthode exige donc une recherche des réponses déjà existantes **avant** d'envoyer. Cela ne fait pas 5 nouveaux envois.
- **BILAN** : **4/5 nouvelles réponses publiées et vérifiées pendant la session**, 1 manque. Le propriétaire a ensuite demandé l'arrêt de la prospection pour la journée. Aucun autre message à publier sans nouvelle demande.
- **MÉTHODE OUTIL** : recherche ciblée X, ouverture du statut exact, ouverture de la réponse `button[data-testid="reply"]`, rédaction dans `textarea[aria-label="Texte du post"]`, publication `button[data-testid="tweetButton"]`, puis **lecture du fil pour vérifier la réponse**. Ne jamais relancer un clic de publication au seul motif d'un timeout : inspecter la discussion pour détecter une éventuelle publication déjà réussie. Le navigateur CHK Browser Local 3 a pu être utilisé avec succès ; certaines commandes ont toutefois rendu « délai dépassé » malgré un message ensuite visible.
- **MÉTHODE UNIVERSELLE** : document utilisateur `Methode_Universelle_Prospection_Applications_Sync30.pdf`, pour toutes les applications Sync 30 Numérique : ciblage par besoin explicite, message personnalisé transparent, lien vérifié, dédoublonnage, publication et vérification, mesure séparée des clics et installations, conformité anti-spam.
- **GMAIL / FAIT** : contrôle du 30/11 : **90 messages** avec l'objet « Découverte de Mon Coran – Application Android 100 % gratuite » retrouvés dans **Envoyés** (trois lots de 30), auxquels s'ajoutent les **3 premiers médias** AJIB, Oumma et Al-Kanz consignés antérieurement. **Total historique : 93 envois confirmés** ; aucune déduction sur les lectures ou installations. Une réponse automatique d'accusé de réception de la Mosquée En-Nour de Nice a été lue, sans réponse humaine ou accord commercial confirmé.
- **GOOGLE PLAY** : dernier état confirmé dans ce dossier le **28/11** : Production, `com.sync30.moncoran`, fiche publique `https://play.google.com/store/apps/details?id=com.sync30.moncoran`, gratuit, sans publicités ni achats intégrés. Compteur public et appareils actifs de ce contrôle ne sont pas des statistiques de conversion; les métriques fraîches Play Console restent à lire.
- **SITE** : `Chasmet/sync30/main/applications/mon-coran.html` relu le 30/11, liens de promotion et partage présents. Déploiement public, indexation et performance non confirmés lors de ce contrôle.
- **RESTE À FAIRE** : à la prochaine demande, trouver **une nouvelle discussion différente**, contrôler l'absence de réponse antérieure, envoyer seulement une réponse pertinente, vérifier sa présence, puis atteindre 5/5. Surveiller les retours réels Gmail et Play Console ; ne pas inventer de clics ou de téléchargements. Vérifier les exigences de transparence des traitements de données et des sources audio/traductions.
- **NOTES CHK** : dernière indisponibilité connue de l'app Android/notes : « Navigateur hors ligne » ; conserver le présent fichier comme journal durable tant que la synchronisation CHK n'est pas confirmée.

## Registre maître « promouvoir mes applications » — 30 novembre 2026

- **FAIT :** dossier confidentiel PDF « promouvoir mes applications.pdf » et registre CSV anti-doublons « promouvoir_mes_applications_registre_antidoublons.csv » générés et contrôlés dans la conversation propriétaire. **Ne pas téléverser leurs 93 adresses dans le dépôt public.**
- **GMAIL VÉRIFIÉ :** requête `in:sent "Mon Coran" after:2026/10/01` → **93 messages** au 28/11/2026 vers **93 adresses distinctes**, dont 90 sujets standards et 3 premiers médias (AJIB, Oumma, Al-Kanz). Aucun doublon d'adresse dans ces 93 messages.
- **X VÉRIFIÉ PENDANT LA SESSION :** **4 nouveaux commentaires** du compte `@SkypieaC` observés sur les fils `@Smariamasow`, `@b_savared`, `@rayanoff_`, `@MawahibuLiebe`. Autre commentaire plus ancien déjà présent sous `@b_savared`. Objectif historique **4/5**, campagne arrêtée à la demande de l'éditeur. Les quatre liens et messages complets sont dans le PDF privé et la section « Transmission de campagne » ci-dessus.
- **RUSH STUDIO / À VÉRIFIER :** cinq médias technologiques cités dans l'historique (DroidSoft, Journal du Geek, Tech'Croute, JustGeek, AppBrain). Les notes anciennes sur les envois se contredisent et la recherche Gmail actuelle ne retrouve aucun message « Rush Studio » : ne pas les compter comme envois confirmés, mais contrôler avant toute relance.
- **RESTE :** utiliser le PDF/CSV privé avant tout nouveau contact, distinguer « envoyé », « publié visible », « réponse », « clic », « installation ». Aucun nouvel envoi fait lors de la création de ce dossier.


## Prospection X — reprise 1er décembre 2026

- **CONTEXTE :** reprise autorisée par le propriétaire après l'arrêt de la veille. Cible : terminer le 5e commentaire X de la campagne Mon Coran.
- **FAIT / CONTRÔLÉ :** registre privé PDF et CSV du 30/11 consultés ; quatre réponses X déjà vérifiées et 93 emails distincts déjà envoyés. **Nouvelle publication trouvée :** `https://x.com/_sfenj/status/2127403009986458039` (30/11/2026, recherche d'une application Coran pour tablette). Le compte `@_sfenj` et ce fil ne figurent pas dans les quatre cibles antérieures.
- **SAISIE VÉRIFIÉE :** formulaire X de réponse au fil ci-dessus ouvert et rempli dans CHK Browser Local 3 avec ce message : « Si ta tablette est sous Android, tu peux essayer Mon Coran – Lire & Écouter. Je l’ai développé : 114 sourates, arabe/français/anglais et audio. Gratuit, sans pub. https://play.google.com/store/apps/details?id=com.sync30.moncoran ».
- **ENVOI INCERTAIN :** clic `button[data-testid="tweetButton"]` tenté le 01/12 ; le connecteur a **dépassé le délai** sans confirmer le résultat. Inspection après le clic : page `https://x.com/compose/post`, texte encore présent dans le formulaire, bouton Répondre désactivé. Inspection ultérieure du fil et du profil X impossible à confirmer car CHK Browser Local 3 n'était **plus au premier plan** (statut `foreground=false`, pages X vides). **Ne pas compter comme envoyé.**
- **MESURE ACTUELLE :** toujours **4/5 commentaires officiellement confirmés**. Le cinquième est **en attente de vérification** et pourrait être en cours ou en brouillon. Ne pas cliquer de nouveau sur Envoyer avant vérification de `@SkypieaC` dans le fil ou le profil, pour éviter un doublon.
- **PROCHAINE ACTION :** lorsque CHK Browser Local 3 est de nouveau au premier plan, inspecter `https://x.com/_sfenj/status/2127403009986458039` et `https://x.com/SkypieaC/with_replies`. Si le commentaire est visible, marquer 5/5 ; s'il n'est pas publié, revenir au brouillon et soumettre une seule fois après contrôle. Aucune action sur Google Play ni changement de code pendant cette reprise.


### Contrôle complémentaire du 1er décembre 2026 — 12 h 45 (France)
- **FAIT / CONTRÔLÉ** : nouvelle inspection CHK Browser Local 3 au sujet du cinquième commentaire X pour `@_sfenj`, publication `https://x.com/_sfenj/status/2127403009986458039`.
- **ÉTAT RÉEL** : `foreground=false` (application CHK Android en arrière-plan) ; onglet de rédaction de réponse `https://x.com/compose/post` toujours présent et texte déjà saisi ; bouton « Répondre » désactivé ; contrôle de page : `disabled_buttons=3`, `busy_indicators=2`, `dom_blocked_suspected=true`. La réponse n'est **pas vérifiable publiquement** à cette étape. Recherche publique exacte sur le web sans résultat indexé, ce qui ne démontre ni présence ni absence.
- **MESURE** : maintenir **4/5 réponses vérifiées**, cinquième envoi **INCERTAIN**. Ne pas renouveler le clic risquant un doublon. Aucune autre promotion ni nouveau message envoyé lors du contrôle.
- **BLOQUÉ / PROCHAINE ACTION** : ouvrir CHK Browser Local 3 au premier plan sur téléphone, charger la discussion ou le profil `@SkypieaC/with_replies`, chercher le commentaire, puis seulement si son absence est confirmée et le brouillon actif décider d'un envoi unique.


### Contrôle supplémentaire du 1er décembre 2026 — envoi X encore non confirmé
- L'utilisateur a demandé de continuer. Nouveau contrôle **CHK Browser Local 3** : moteur accessible, mais `foreground=false` ; onglet sélectionné `https://x.com/compose/post` pour la réponse à `@_sfenj`, non affiché sur le téléphone (`shown=false`).
- Tentative de lecture publique sans connexion via recherche web : aucune preuve de publication retrouvée ; absence d'indexation ne démontre **pas** que le message n'a pas été envoyé.
- Contrôle externe alternatif impossible (service tiers TinyFish à crédits insuffisants, aucune opération démarrée). Aucun nouveau clic d'envoi, aucun nouveau message publié ou confirmé dans cette reprise.
- **Statut maintenu : 4/5 confirmés**. Cinquième publication `https://x.com/_sfenj/status/2127403009986458039` **non confirmée**, brouillon encore présent selon dernier contrôle. Prochaine vérification : remettre CHK Agent Browser Android au premier plan puis chercher `@SkypieaC` dans le fil cible avant toute nouvelle action pour ne pas envoyer de doublon.


### Contrôle du 1er décembre 2026 — 15 h 08 (France)
- **FAIT** : à la demande « Continue », nouveau contrôle de la cinquième réponse X `@_sfenj` sur `https://x.com/_sfenj/status/2127403009986458039`.
- **BLOQUÉ** : CHK Browser Local 3 répond mais `foreground=false` ; la session web courante a été remplacée par des onglets Google Play Console/Gmail/GitHub/Drive, les anciens onglets X ont disparu. Tentative d'ouvrir la publication dans un nouvel onglet : échec « Navigation interrompue · onglet fermé ou sélection modifiée ». Le moteur CHK Agent Browser historique est `online=false`. Recherche publique ne fournit aucune preuve de la publication.
- **SÉCURITÉ** : aucun clic de soumission réitéré et aucune modification des applications ou de Play Console. **Statut maintenu : 4/5 commentaires X vérifiés, cinquième envoi incertain.**
- **RESTANT** : récupérer une session Android CHK stable au premier plan, ouvrir le fil et rechercher `@SkypieaC` avant tout nouvel envoi. Ne pas compter comme publication un texte laissé en brouillon ou un clic à résultat inconnu.
