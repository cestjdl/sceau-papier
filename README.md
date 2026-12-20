# Sceau Papier — la boucle papier signée

**Dépôt public du projet Sceau Papier.** « Roche, papier, crypto… lézard, Spock. » — un sceau pour le papier : provenance, intégrité et identification calibrée pour les documents qui comptent. Principe fondateur de la résilience de l'information.

Un système d'échange **papier** bidirectionnel entre un agent IA et des
personnes : l'agent imprime un document de travail, la personne le remplit
à la main, le document revient par le numériseur, l'agent le lit, reconnaît
qui l'a fait, et répond par le document suivant. Le papier devient un
canal lent mais vérifiable de bout en bout — sans écran pour la personne.

> **État : paquet chiffré en préparation — pilote contrôlé.** Le dossier
> de conception est déposé ici sous forme d'archive chiffrée, en vue d'un
> partage futur. La clé n'est **pas** dans ce dépôt. Rien de ce qui suit
> ne donne accès au contenu du paquet.
>
> Le système lui-même est un **pilote contrôlé**, pas un produit fini :
> la boucle fonctionne en usage assisté, et il reste des portes à
> franchir avant de le déclarer autonome (voir le protocole ci-dessous).

## Le système en quatre idées

1. **Chaque document est signé à l'émission.** Identifiant unique,
   empreinte du contenu (SHA-256) et **valeur de contrôle à clé**
   (HMAC-SHA-256) calculée avec une clé que l'émetteur seul détient.
   Identifiant, empreinte et contrôle voyagent dans un code QR imprimé
   en pied de page. Un document falsifié ou modifié ne passe pas la
   vérification au retour : *une signature numérique, mais en papier,
   qui revient en validation numérique.*
2. **Une adresse scellée : DE / POUR.** L'expéditeur et le destinataire
   sont imprimés sur la feuille **et** inclus dans le contenu scellé —
   changer l'adresse casse le contrôle. Les personnes y sont désignées
   par des alter egos, jamais par leurs noms réels.
3. **L'identification de la personne au retour est multi-indicateurs.**
   La signature (ou la marque, pour un enfant : nom tracé, paraphe) n'est
   qu'un signal parmi d'autres : sceau du document et son champ POUR,
   nature du contenu, style moteur, écriture, contexte du retour,
   corroboration par d'autres capteurs. Le niveau de précision combiné
   s'**imprime sur le document suivant**, à côté des codes du tour qui
   certifient l'ensemble.
4. **Protocole assumé → accepté.** On commence en *assumant* que c'est
   la bonne personne (la boucle continue, sans friction) ; l'identification
   devient *acceptée* seulement quand la précision passe un seuil
   exigeant : **99,99 %**, atteint quand les spécimens accumulés le
   justifient honnêtement. Le pourcentage est honnête ou il n'est pas
   imprimé.

Le design corrigé prévoit un registre des documents **append-only et
chaîné par empreintes** : chaque transition est un événement qui porte
l'empreinte du précédent, ce qui rend l'historique détectable à
l'altération et les corrections traçables sans réécriture.

## Protocole de faisabilité et de durcissement

Le design a été soumis à un protocole d'évaluation en **4 cycles**
(2026-12-20) : notation, faiblesses classées par gravité, correctifs
appliqués aux documents, re-notation. Le rapport complet est **dans le
paquet chiffré**.

- **Faisabilité : 92/100**
- **Durcissement : 91/100**

Ces scores évaluent le **design après correctifs**. Ils ne certifient
pas un déploiement autonome : le système reste un **pilote contrôlé**
tant que les portes suivantes ne sont pas franchies et mesurées :

- configurer et tester le scan d'arrière-plan (`Scans-Canon`) de bout en
  bout, sans prise d'écran, y compris après redémarrage ;
- implémenter le format renforcé `MUSE2` dans le générateur et le
  vérificateur ;
- migrer le registre vers les événements append-only chaînés ;
- tester le cycle de vie de la clé : secours chiffré, restauration,
  rotation, révocation ;
- constituer le jeu de calibration de l'identification (contrôles
  négatifs inclus) avant toute précision présentée comme probabilité ;
- exécuter la batterie d'essais complète de la porte de production
  (retour normal, QR copié, doublon, lot mélangé, scan vide,
  restauration du registre, identification à l'aveugle) et en conserver
  le rapport daté.

## Résilience au déchiffrage futur

Le dispositif est pensé pour durer, en assumant que *tout chiffrement
finit par céder* — la protection est du temps acheté, et on l'achète bien :

- **Crypto symétrique seulement.** HMAC-SHA-256 pour le sceau, AES-256
  pour les archives. Il n'y a **aucune cible pour l'algorithme de Shor**
  (pas de RSA, pas de courbes elliptiques à factoriser). Un ordinateur
  quantique n'apporte contre le symétrique que l'accélération de Grover,
  qui divise la marge par deux en exposant : AES-256 et SHA-256 gardent
  une marge confortable.
- **Agilité cryptographique.** Le format des charges porte un champ de
  version ; l'algorithme et la clé sont choisis au moment de l'échange,
  jamais figés dans le protocole. Rotation des clés et **re-scellement
  périodique des archives** : une archive se re-chiffre avec les
  paramètres du moment avant que les anciens ne deviennent faibles.
- **Clés par échange, sensibilité à durée de vie courte.** On ne confie
  au canal que ce dont la sensibilité aura expiré avant le déchiffrement
  plausible.
- **La piste « chiffrement par mesure ».** À terme, tirer la valeur de
  contrôle d'une **mesure vivante** au moment de l'émission — par exemple
  l'état du canal Wi-Fi (CSI), créé par la pièce elle-même et réciproque
  entre deux appareils présents, mais impossible à reproduire après coup
  ou à distance. Une clé mesurée, utilisée puis disparue ne laisse
  **rien de stocké à déchiffrer plus tard** : la récolte (« harvest now,
  decrypt later ») n'a rien à récolter. La sécurité vient de la physique,
  pas d'un problème de mathématiques difficile.

## Le paquet

`sceau-papier-paquet.tar.gz.enc` — **version 2 (2026-12-20)**, régénérée
depuis les sources corrigées par le protocole : archive tar.gz du dossier
de conception (méthode corrigée, réflexion d'origine, dispositif de
signature, note de concept « chiffrement par mesure », gabarit générique
du générateur, et le rapport du protocole de faisabilité), chiffrée en
**AES-256-CBC** (OpenSSL, PBKDF2, 200 000 itérations) avec la **même
phrase de passe que la version 1**.

Le connecteur de dépôt n'acceptant que des fichiers texte, l'archive est
déposée **blindée en base64** (le contenu du fichier est du base64).
Restauration, le jour venu, avec la phrase de passe détenue par
l'émetteur — hors dépôt :

```sh
base64 -d sceau-papier-paquet.tar.gz.enc > paquet.tar.gz.enc
openssl enc -d -aes-256-cbc -pbkdf2 -iter 200000 -in paquet.tar.gz.enc -out paquet.tar.gz
tar -xzf paquet.tar.gz
```

Exclusions délibérées du paquet : la clé de signature (jamais déposée,
ni en clair ni chiffrée), tout registre réel, tout document émis, tout
scan brut, tout spécimen réel, toute donnée personnelle — les exemples
utilisent des alter egos.

## Partage

Le partage est **à venir** : ce dépôt prépare le terrain. Quand il
ouvrira, la phrase de passe circulera par un canal séparé et de
confiance — jamais par ce dépôt.
