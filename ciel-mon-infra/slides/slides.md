## .[cover]
# Ciel, mon Infra !

/*
Installez vous bien confortablement !
*/

## (partie 1, vu tout ce que j'ai à dire sur le sujet)

/*
déso pas déso
*/

## Le problème avec le Cloud contemporain

(ou plutôt, "les problèmes"...)

## .[full-image]

!image(assets/unisuper-suppression.png,https://www.theguardian.com/australia-news/article/2024/may/09/unisuper-google-cloud-issue-account-access,1500,,,true)

/*
On peut vous le supprimer
*/

## .[full-image]

!image(assets/restrictions-github.png,https://techcrunch.com/2019/07/29/github-ban-sanctioned-countries/,1000,,,true)

/*
On peut vous le couper
*/

## .[full-image]

!image(assets/blocage-tiktok.png,https://www.20minutes.fr/societe/4146435-20250401-blocage-tiktok-decrete-gabriel-attal-nouvelle-caledonie-2024-juge-illegal,1200,,,true)

/*
Et ça n'arrive pas qu'au USA hein...
*/

## .[full-image]

!image(assets/social-media-rule-change.png,https://www.hollywoodreporter.com/business/digital/social-media-giants-top-creators-terms-of-service-1235228680/,1200,,,true)

/*
On change les règles du jeu quand ça nous arrange...
*/

## .[full-image]

!image(assets/terraform-leaky-abstractions.png,https://silvio.cloud/posts/terraform-in-production-part-3-the-module-dilemma-abstractions-and-versioning,1500,,,true)

/*
On change les règles du jeu quand ça nous arrange...

et sans oublier l'effet réseau qui est TERRIBLE
*/

## Et il y a les problématiques indirectes...

## Vous donnez des sous à des gens qui vont faire "des trucs" avec
(coucou ICE 👋)

## Vous donnez de la visibilité à des technologies + ou - ouvertes
(coucou Tailscale 👋)

## Vous alimentez des économies/grilles énergétiques qui sont + ou - sympatoches
(coucou Donald 👋)

## Bref:
# Y en a MARRE 😠

!image(assets/wdww.jpg,,800,,,true)

/*
Bref, vous payez pas cher juste parce c'est très souvent "up", ce qui est indirectement du pognon (maintenance, ops, etc.)
Mais vous le payez d'une manière ou d'une autre
*/

## Donc on va faire autrement, et si possible ensemble 😌

(en toute franchise ça me faisait aussi un nouveau créneau de stream 😛)

/*
Je crois de plus en plus dans le pouvoir des coïncidences
*/

## On ne va pas causer Dev, mais Archi

/*
Tfaçon, à part quelques permacodeurs et permacodeuses, plus personne ne Dev, non ?
*/

## Mes exigences fonctionnelles:

- **VPN** (et délimiter une partie *publique* d'une *privée*)
- **Forge** (code + workflows)
- **SSO** (jpp des mots de passe…)
- **Stocker** mon contenu (vidéos, shorts, blog, posts, messagerie, données sensibles, etc.)
- **Fédérer** mon contenu avec les plateformes diverses libres ou non ("Algorithmes"…)
- **Minimiser mes actions manuelles** autour de la gestion de mon contenu

## Mes exigences non-fonctionnelles:

- Vendor lock-in MINIMAL, voire nul
- **Sécurité maximale**, je ne veux pas laisser l'ombre d'une possibilité de PWNAGE
- **GitOps** car on veut le "minimum" de code et le maximum de "tuyauterie"
- Infrastructure a minima **européenne** (ptet même héberger ça chez moi, avec un **PRA**)
- **Monitoring** parce que sinon je suis aveugle

/*
- Je dois pouvoir débrancher un service pour le remplacer par un autre. Les standards (OIDC, Webauthn, etc.) avant tout<br>
- "Minimiser la maintenance, maximiser ma compréhension"<br>
- Automatiser tout ce qui peut l'être, notamment les backup<br>
- Rien en dur<br>
- Évoquer pourquoi j'ai choisi un Suisse comme infomaniak, spoiler la France ça craint<br>
- Up le plus souvent possible, mais j'en fais pas ma priorité absolute
*/

## Mes compromis

- Le **prix** n'est pas mon obsession. Je ne roule pas sur l'or, mais je comprends que tout a un prix
- Ça va me demander du **temps** et des **efforts** (mais la commu est là pour ça 💗)
- On y va progressivement, en expérimentant (merci le Streaming !) -> Pas de "ASAP ! 🤪"

## Alors, qu'est-ce qu'on a fait ?

## Obsidian .[split title-top text-left]
# Le centre de contrôle

<div class="content">
  <div>
    <strong>Bénéfices</strong>
    <ul>
      <li>C'est génial pour l'édition de Markdown (et donc dans git)</li>
      <li>
        Y a des plugins utiles comme Kanban ou Excalidraw (idéal pour un stream)
      </li>
      <li>Y a un plugin Neovim très bien 😍</li>
      <li>
        Parfaitement compatible avec un LLM (par ex. utilisé pour automatiser la
        recherche Web des solutions vs les exigences fonctionnelles et
        non-fonctionnelles)
      </li>
    </ul>
  </div>
  <div>
    <strong>Contraintes</strong>
    <ul>
      <li>
        C'est pas ultra-nécessaire si vous savez où vous allez (moi pas, donc
        bon 😅)
      </li>
    </ul>
  </div>
</div>

## Infomaniak .[split title-top text-left]
# L'infrastructure pure

<div class="content">
  <div>
    <strong>Bénéfices</strong>
    <ul>
      <li>Suisse 🇨🇭 (la fameuse neutralité, même si, bon c'est, pas chiffré E2E)</li>
      <li>Simple et sécurisé (Passwordless, firewall + filtrage IP, etc.)</li>
      <li>Support de technologies Open Sources telles <strong>rclone</strong> pour le Backup</li>
    </ul>
  </div>
  <div>
    <strong>Contraintes</strong>
    <ul>
      <li>Pas français (cocorico ? 🐓)</li>
      <li>Assez cher (et ça va TRIPLER bientôt 💸)</li>
      <li>Les maintenances sont parfois assez brutales (sécurité oblige)</li>
      <li>Leur récent passage en Bourse pourrait susciter des envies...contradictoires</li>
    </ul>
  </div>
</div>


## Pangolin .[split title-top text-left]
# Le VPN énervé

<div class="content">
  <div>
    <strong>Bénéfices</strong>
    <ul>
      <li>Basée sur <strong>Wireguard</strong></li>
      <li>Démarrable avec un <strong>compose.yml</strong></li>
      <li>Supporte le <strong>provisionnement</strong> avec des "blueprints"</li>
      <li>ACLs, <strong>OIDC et Passkeys</strong>. La totale</li>
      <li>Autoprovisionnement des <strong>certificats</strong> avec ACME/Letsencrypt</li>
      <li>Y a une GUI et une appli Android</li>
      <li>Déclarer un "site" consiste à déployer un conteneur dans le réseau cible ("hole punching")</li>
    </ul>
  </div>
  <div>
    <strong>Contraintes</strong>
    <ul>
      <li>Setup des sites/ressources pas forcément évident (vocabulaire spécifique, blueprints pas toujours clairs)</li>
      <li>Moins connu que Tailscale et consors, donc probablement moins supporté/attaqué (et donc potentiellement troué plus longtemps)</li>
      <li>Monitoring pas livré de base</li>
    </ul>
  </div>
</div>

## Forgejo .[split title-top text-left]
# La Forge ⚒️

<div class="content">
  <div>
    <strong>Bénéfices</strong>
    <ul>
      <li>Fork résolument open source de Gitea</li>
      <li>Forgejo Actions (basé sur les GHA)</li>
      <li>Support de l'OIDC</li>
      <li>HTMX 💓</li>
      <li>Support le mirroring de/vers GitHub (ma source de code actuelle)</li>
      <li>Alternatives: Tangled est trop neuf et l'atproto m'est encore obscur, Gitea a une entreprise derrière, Gitroot est trop peu connu</li>
    </ul>
  </div>
  <div>
    <strong>Contraintes</strong>
    <ul>
      <li>Découverabilité limitée par rapport à GitHub</li>
    </ul>
  </div>
</div>


## Rauthy .[split title-top text-left]
# L'IAM

<div class="content">
  <div>
    <strong>Bénéfices</strong>
    <ul>
      <li>OIDC et SSO</li>
      <li>Rust 🦀</li>
      <li>Support des passkeys et des comptes PASSWORDLESS 🔒</li>
      <li>Des release notes de zinzin écrites à la main</li>
      <li>Alternatives: Keycloak trop lourd, Goauthentic est pas mal mais c'est en Go, pocket-id est vraiment pas mal mais passwordless par défaut et ça m'a fait peur 😂
    </ul>
  </div>
  <div>
    <strong>Contraintes</strong>
    <ul>
      <li>Jeune. Volontaire, mais néanmoins jeune #EffetLindy</li>
    </ul>
  </div>
</div>


## Matrix (avec `continuwuity`) .[split title-top text-left]
# La communication rétro-futuriste

<div class="content">
  <div>
    <strong>Bénéfices</strong>
    <ul>
      <li>C'est le plus connu, et même si Activitypub et l'AtProto viendront aussi en leur temps, je voulais un réseau "qui a fait ses preuves" 💪</li>
      <li>Fédération prévue de base dans le protocole</li>
      <li>Orienté "communication temps réelle" et donc parfait candidat pour remplacer Discord (ma cible 🎯)</li>
    </ul>
  </div>
  <div>
    <strong>Contraintes</strong>
    <ul>
      <li>Nécessite d'avoir une "patte" ouverte sur le reste du monde pour la fédération, mais j'ai déjà le sujet avec LetsEncrypt (Pangolin)</li>
      <li>Les flux de fédération peuvent être…massifs suivant ce qu'on fait 🚚</li>
    </ul>
  </div>
</div>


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
