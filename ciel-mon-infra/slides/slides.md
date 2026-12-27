## .[cover]
# Ciel, mon Infra !

/*
Installez vous bien confortablement !
*/

## (partie 1, vu tout ce que j'ai à dire sur le sujet)

/*
déso pas déso
*/

## Le problème avec le "Cloud" contemporain

/*
*/

Ça ne vous appartient pas, donc du jour au lendemain:
on peut le couper de manière arbitraire
on peut changer le prix quand on veut
on peut regarder ce qu'il se passe dedans
les abstractions "suintent" méchamment dans votre code
l'effet réseau est terrible (en particulier sur tout ce qui est social)

## Et il y a les problématiques indirectes

vous donnez des sous à des gens qui vont faire "des trucs" avec
vous donnez de la visibilité à des technologies + ou - ouvertes
vous alimentez des économies/grilles énergétiques qui sont + ou - sympatoches

Bref, vous payez pas cher et c'est très souvent "up", ce qui est indirectement du pognon (maintenance, ops, etc.)
Mais vous le payez d'une manière ou d'une autre

## Moi, ça me gave, et vous ?

## Donc on va faire autrement, et si possible ensemble

(en toute franchise ça me faisait aussi un créneau de stream en plus 😛)

## On ne va pas causer Dev, mais Archi

## Mes exigences non-fonctionnelles:

- Sécurité maximale, je ne veux pas laisser l'ombre d'une possibilité de PWNAGE
- le "minimum" de code, le maximum de "tuyauterie" -> Minimiser la maintenance, maximiser ma compréhension
- Automatiser tout ce qui peut l'être
- Rien en dur
- Infrastructure a minima européenne (et pourquoi j'ai choisi un Suisse comme infomaniak, spoiler la France ça craint)
- Up le plus souvent possible, mais j'en fais pas ma priorité absolute
- Le prix n'est pas mon obsession. Je ne roule pas sur l'or, mais je comprends que tout a un prix
- Vendor lock-in MINIMAL, voire nul: je dois pouvoir débrancher un service pour le remplacer par un autre. Les standards (OIDC, Webauthn, etc.) avant tout
- GitOps car c'est bien
- Backup simplissime, je ne veux pas avoir à galérer le jour J
- PRA à faire, car tout est possible, y compris basculer sur un serveur physique à la maison en cas de catastrophe

## Mes exigences fonctionnelles:

- Forge (stocker du code + Avoir des workflows sur ce code)
- Stocker mon contenu (vidéos, shorts, blog, posts, messagerie instantanée, etc.)
- Stocker des données sensibles (mots de passes, clés)
- Avoir une partie publique et une partie privée, inaccessible hors VPN
- Fédérer mon contenu avec les plateformes diverses et (a)variées.
- Minimiser mes interactions manuelles quand je créé ou publie du contenu
- Monitoring parce que sinon chuis aveugle

## Le déroulé

(et donc sur quoi je suis parti)

## Obsidian
# Le centre de contrôle

Pourquoi ?
  - C'est génial pour l'édition de Markdown
  - Y a des plugins utiles comme Kanban ou Excalidraw (idéal pour un stream)
  - Reste du markdown donc commitable (sauf le workspace.json DE SES MORTS)
  - Y a un plugin Neovim très bien
  - Parfaitement compatible avec un LLM (utilisé pour automatiser la recherche Web des solutions versus les exigences fonctionnelles et non-fonctionnelles)
Pourquoi pas ?
  - C'est pas ultra-nécessaire si vous savez où vous allez (moi pas, donc bon)

## Infomaniak
# L'infra

Pourquoi ?
  - Suisse (la fameuse neutralité, même si, bon c'est, pas E2E encrypted)
  - Prise en main très simple (et en passant kSuite/kDrive/kMeet c'est génial)
  - Support de technologies telles rclone pour le Backup
Pourquoi pas ?
  - Pas français (cocorico ?)
  - Assez cher (et ça va TRIPLER bientôt)
  - Les maintenances sont parfois assez violentes (et il y en a beaucoup en ce moment)

## Pangolin
# Le VPN

Pourquoi ?
  - Basée sur Wireguard (comme beaucoup de solutions)
  - Tailscale et autres solutions basées sur un SaaS (Netbird) -> Out.
  - Headscale m'a donné mal à la tête -> Out.
  - Supporte le provisionnement (donc proche du GitOps !) avec des "blueprints" (même si je ne l'ai vu que plus tard lol)
  - Démarrable avec un compose.yaml
  - OIDC et Passkeys
  - Autoprovisionnement des certificats avec ACME/Letsencrypt (ou autre service compatible). Game changer de pouvoir avoir le HTTPS en front 💓
  - Y a une GUI, c'est cool
  - Appli Android
  - ACLs
  - Déclarer un site consiste à déployer un conteneur Pangolin-CLI ou Newt avec les bon credentials, parfait pour du compose.yml
Pourquoi pas ?
  - Setup des ressources pas forcément évident (en particulier les différences entre publiques et privées)
  - Monitoring pas livré de base
  - Moins connu que Tailscale, donc probablement moins supporté/attaqué (et donc potentiellement troué plus longtemps)

## Forgejo
# La Forge

Pourquoi ?
  - Fork résolument open source de Gitea, avec une réelle volonté d'offrir une alternative à GitHub/Lab
  - Forgejo Actions (basé sur les GHA)
  - Support de l'OIDC
  - HTMX <3
  - Tangled est trop neuf et l'atproto m'est encore obscur, Gitea a une entreprise derrière, Gitroot est trop peu connu
  - Support le mirroring de/vers GitHub (ma source de code actuelle)
Pourquoi pas ?
  - Franchement je sais pas, ça coche toutes les cases 😅


## Rauthy
# L'IAM

Pourquoi ?
  - OIDC et SSO possible
  - Rust
  - Support des passkeys
  - (découvert entre-temps): support de comptes PASSWORDLESS 🤩
  - Des release notes de zinzin écrites à la main
Pourquoi pas ?
  - Jeune. Volontaire, mais néanmoins jeune
  - Keycloak trop lourd, Goauthentic est pas mal mais c'est en Go, pocket-id est vraiment pas mal mais passwordless par défaut et ça m'a fait peur 😂

## Matrix (et notamment `continuwuity`)
# La communication

Pourquoi ?
  - C'est le plus connu, et même si l'activitypub et l'atproto viendront aussi en leur temps je voulais un réseau "qui a fait ses preuves"
  - Fédération prévue dans le protocole
  - Orienté "communication temps réelle" et donc parfait candidat pour remplacer Discord (ma cible)
Pourquoi pas ?
  - Nécessite d'avoir une "patte" ouverte sur le reste du monde pour la fédération. Pas ma préférence niveau sécurité, mais j'ai déjà le "problème" avec letsencrypt (cf Pangolin)

## L'évolution

- Pangolin pour créer le "VPN" et les sites (beaucoup de click-ops)
- Forgejo-public et Forgejo-private pour commencer à déclarer des sites/ressources Pangolin
- Rauthy vient ajouter l'OIDC (et le SSO !) à tout ça (notamment avec ma Yubikey fraîchement acquise)
- Expérimentations avec les runners Forgejo. Bientôt sur Kubernetes avec kuranto ! (le plaisir du stream)
- On commence à variabiliser tout ça à l'aide de mise-en-place, fnox, et GNU password-store
- Matrix/Element/Continuwuity valident le concept
- La transition clickOps -> GitOps

## La roadmap

- Kubernetes et ArgoCD (ou Flux ?) pour du "vrai" GitOps
- Gestion des secrets en automatique (type OpenBao)
- Sauvegardes avec CNPG (ou simplement du SQLite, si ça se trouve sam suffit)
- Les futurs projets (atProto, ActivityPub, PeerTube, blog perso ou variante locale de Patreon/Tipeee)
- LocaLLMaxxing vu la dinguerie que sont les modèles openweight récents
- NixOs car Nix résoud tout les problèmes de configuration, fait revenir l'être aimé, répare les mobylettes, etc.

## Mes conclusions

- C'est si simple ! Pourquoi je ne l'ai pas fait avant ?
- Des projets plus matures que je ne le pensais
- mise-en-place + fnox + compose.yaml = <3
- L'importance des standards dans l'interopérabilité
- L'importance de The Twelve-Factor App (https://12factor.net/)
- L'automagie c'est MAL, encore et toujours
- Faire du build in public c'est génial. Interactions avec le Chat, les "pourquoi pas faire", et l'aspect communautaire (kuranto) c'est top !
- Faire du build in public c'est TERRIFIANT ! Et si je leake un mdp ? Et si je passe pour un boulet ? Remise en question à chaque stream !
- L'ipv6 c'est GALÈRE ! Un seul caillou et ça bloque. Oui "skill issue" mais ça ne devrait pas être une friction, en 2026
- J'ai tellement hâte d'avancer, je pense que c'est un virage radical à prendre aujourd'hui (autoritarisme)
- J'ai pas utilisé un seul LLM, à part côté Obsidian pour les recherches et faire de belles analyses EF/ENF


<!-- --------------------------------------------------------------------------- -->

## Le Permacodeur .[title-top text-left]
<div class="content">
    <div class="speaker">
        !image(assets/profil.jpg,,,,[speaker-photo])
        <h3>Stéphane TRÉBEL</h3>
        <ul>
            <li>Ancien costard-cravate des ERP 👔</li>
            <li>Burn-out puis reconverti dans le Web 🌍</li>
            <li>Rustacé avant que les LLMs trouvent ça cool 🦀</li>
            <li>Streameur/YouTubeur/Influenceur/etc. 💻 </li>
            <li>Fan des "jeux-travail" (Factorio, Satisfactory, GTNH, ...) 🎮 </li>
        </ul>
    </div>
</div>

## .[full-image]

!image(assets/combo-yt-twitch.webp,,1500)

## .[full-image]

!image(assets/permacodeur-aoc2026.png,,1500)

## .[full-image]

!image(assets/permacodeur-commentaire-articles-2026.png,,1500)

## .[full-image]

!image(assets/gt-software.svg,,1500)

/*
J'ai co-créé récemment avec mon camarade Alexandre un BUREAU D'ÉTUDE D'INGÉNIERIE LOGICIELLE, afin d'accompagner les entreprises éloignées du monde de la Tech dans leur TRANSFORMATION Numérique, afin qu'elles aussi bénéficient de tous ces formidables gains de productivité (que ce soit l'AUTOMATISATION DES PROCESS MÉTIER, les AVANTAGES DU CLOUD, les LLMs bien sûr, etc.)

Pour cela, on utilisera des MANIÈRES D'ANALYSER LES PROBLÉMATIQUES (donc on va s'intéresser à ce que les gens font plutôt que de leur vendre le dernier truc à la mode),

des MÉTHODES DE FORMULATION DE SOLUTIONS (donc on va structurer nos analyses avec les bonnes pratiques qui ont fait leurs preuves),

et pour finir des OUTILS DE CONCEPTION PLUS OU MOINS AUTOMATISÉS AVEC LES LLMs (on va itérer à tous les niveaux, pour clarifier le besoin et ensuite pour implémenter les solutions).

Comme vous le voyez, on n'écarte absolument pas l'humain, bien au contraire ! On le remet au centre de la réflexion.

Notre objectif, finalement, c'est de réaffirmer les standards industriels actuels concernant le développement logiciel et son exploitation. C'est une approche peut-être assez "old-school", structurée et procédurale, mais c'est une approche qui parle plus à nos clients. (Par exemple, on parlera plutôt de marge bénéficiaire et réglementation financière que des nouveaux langages et gestionnaires de paquets)
*/

## .[full-image]

<div class="final-slide flex-column">
  <div class="flex-row">
    <div class="flex-column">
      <span>Les liens 🤓</span>
      <img
        class="qr-code"
        src="assets/qr-code-linktree-moi.svg"
        alt="Mon Linktree qui regroupe tous les liens de cette conférence"
      />
    </div>
    <div class="flex-column">
      <span>Vos feedbacks 🫶</span>
      <img
        class="qr-code"
        src="assets/qr-jugsummercamp-2026.png"
        alt="QRCode vers la page de feedback de cette conf"
      />
    </div>
  </div>

  <div class="flex-row" style="margin-top: 10rem">
    <div class="flex-column" style="margin: 30px">
      <img
        src="assets/profil.jpg"
        alt="Moi <3"
        style="max-width: 10rem; clip-path: circle(5rem at center)"
      />
    </div>
    <div class="vertical-bar"></div>
      <div>
        <em>
          Vous avez sûrement quelque chose à partager. Trouvez votre voie/voix, et exprimez-vous !
        </em>
        😉
      </div>
    </div>
  </div>
</div>

/*
  À gauche tous mes liens de rézosocios, à droite le lien vers pour les feedbacks
*/
