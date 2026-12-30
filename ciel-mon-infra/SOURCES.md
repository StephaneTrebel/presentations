# Ciel, Mon Infra — dossier de sources

Notes de préparation de la conférence, hors deck. Les sources primaires servent à vérifier les faits ; les articles donnent le contexte et des exemples à raconter.

## 1. Souveraineté, opacité, sécurité et stabilité du cloud

### Souveraineté juridique — Health Data Hub et Microsoft

- [franceinfo, 19 mars 2024 — Pourquoi le stockage de données de santé des Français par Microsoft fait tiquer](https://www.franceinfo.fr/internet/on-vous-explique-pourquoi-le-stockage-de-donnees-de-sante-des-francais-par-microsoft-fait-tiquer_6431944.html).
- [Conseil d’État, 19 novembre 2024, décision n° 491644](https://www.conseil-etat.fr/fr/arianeweb/CE/decision/2024-11-19/491644).
- [Julien Lausson, Numerama, 23 avril 2026 — Le Health Data Hub choisit Scaleway](https://www.numerama.com/politique/2238809-adieu-microsoft-le-health-data-hub-passe-enfin-sur-un-cloud-francais-avec-scaleway.html).

La CNIL a autorisé pour trois ans l’hébergement de l’entrepôt de données de santé EMC2 chez Microsoft. Le Conseil d’État a rejeté le recours. La localisation et la juridiction du prestataire sont deux questions distinctes. Ni la controverse ni la décision ne prouvent un accès américain effectif. La sélection de Scaleway en 2026 ne vaut pas confirmation que la migration du Health Data Hub était achevée.

### Sécurité et opacité — Microsoft Exchange Online

- [Alexander Culafi, TechTarget, 3 avril 2024 — Cyber Safety Review Board slams Microsoft security failures](https://www.techtarget.com/news/Cyber-Safety-Review-Board-slams-Microsoft-security-failures/837289/).
- [Rapport officiel du Cyber Safety Review Board sur l’intrusion de l’été 2023](https://www.cisa.gov/resources-tools/resources/CSRB-Review-Summer-2023-MEO-Intrusion).

Le CSRB estime l’intrusion dans les messageries hébergées évitable. Il relève aussi une correction tardive du récit public de Microsoft et l’absence de journaux historiques exploitables pour plusieurs victimes. Déléguer l’exploitation ne doit pas signifier déléguer sa capacité à enquêter.

### Stabilité — UniSuper, AWS et le contre-exemple OVHcloud

- [Josh Taylor, The Guardian, 9 mai 2024 — Suppression de l’environnement UniSuper](https://www.theguardian.com/australia-news/article/2024/may/09/unisuper-google-cloud-issue-account-access) et [post-mortem Google Cloud](https://cloud.google.com/blog/products/infrastructure/details-of-google-cloud-gcve-incident).
- [Josh Taylor, The Guardian, 24 octobre 2025 — Panne AWS](https://www.theguardian.com/technology/2025/oct/24/amazon-reveals-cause-of-aws-outage) et [post-mortem AWS sur DynamoDB en Virginie du Nord](https://aws.amazon.com/message/101925/).
- [Dernières Nouvelles d’Alsace, 10 mars 2021 — Incendie d’OVHcloud à Strasbourg](https://www.dna.fr/faits-divers-justice/2021/03/10/strasbourg-important-incendie-dans-une-entreprise-situee-au-port-du-rhin) et [rapport du BEA-RI (PDF)](https://www.igedd.developpement-durable.gouv.fr/IMG/pdf/rapport_ovh_67_vdif_cle01cf13.pdf).

Chez UniSuper, une erreur du fournisseur a supprimé un environnement privé qui couvrait deux zones ; des membres ont été privés d’accès pendant plus d’une semaine. Des sauvegardes subsistaient, chez Google Cloud Storage et, selon *The Guardian*, chez un autre prestataire. Deux zones ne protègent pas nécessairement d’une suppression administrative commune. La panne régionale AWS illustre l’effet domino ; l’incendie d’OVHcloud rappelle qu’un hébergeur français ne remplace pas une copie hors site.

### Géopolitique — Sanctions américaines et GitHub

- [Rita Liao et Manish Singh, TechCrunch, 29 juillet 2019 — GitHub confirms it has blocked developers in Iran, Syria and Crimea](https://techcrunch.com/2019/07/29/github-ban-sanctioned-countries/).
- [Nat Friedman, GitHub, 5 janvier 2021 — GitHub is fully available in Iran](https://blog.github.com/news-insights/policy-news-and-insights/advancing-developer-freedom-github-is-fully-available-in-iran/).

GitHub a restreint certaines fonctions, dont l’accès aux dépôts privés, pour des utilisateurs visés par des restrictions liées aux sanctions. L’accès complet a été rétabli en Iran après obtention d’une licence américaine. Ce n’était ni une panne ni une fermeture complète de GitHub.

### Verrouillage — Le prix et la difficulté de sortir du cloud

- [Reuters, 31 juillet 2025 — Dominance of Amazon and Microsoft in cloud harming competition, UK says](https://www.reuters.com/legal/litigation/dominance-amazon-microsoft-cloud-harming-competition-uk-says-2025-07-31/) et [enquête de la CMA, rapport final](https://www.gov.uk/cma-cases/cloud-services-market-investigation#final-report).
- [Autorité de la concurrence, 29 juin 2023 — Avis sur le secteur du cloud](https://www.autoritedelaconcurrence.fr/fr/communiques-de-presse/informatique-en-nuage-cloud-lautorite-de-la-concurrence-rend-son-avis-sur-le).
- [Commission européenne — Data Act et frais liés au changement de fournisseur](https://digital-strategy.ec.europa.eu/en/factpages/data-act-explained).

Frais de sortie, barrières techniques et licences peuvent compliquer le changement d’hébergeur. Dans l’UE, le Data Act prévoit la suppression des frais liés au changement de fournisseur à partir du 12 janvier 2027 ; il ne rend pas les applications portables pour autant. Le lien Reuters a été identifié dans son flux ; le constat a été vérifié dans le dossier officiel de la CMA.

### Accroche streaming — Twitch écrit les règles du partage des revenus

- [Alex Weprin et J. Clara Chan, The Hollywood Reporter, 28 septembre 2022 — Social Media Giants to Top Creators: Your Terms of Service Have Changed](https://www.hollywoodreporter.com/business/digital/social-media-giants-top-creators-terms-of-service-1235228680/).
- [Twitch, 24 janvier 2024 — An Update to Several Streamer Payout Programs](https://blog.twitch.tv/en/2024/01/24/an-update-to-several-streamer-payout-programs/).

Twitch a annoncé en 2022 que certains partenaires bénéficiant du 70/30 passeraient à 50/50 au-delà d’un seuil de revenus d’abonnement. En 2024, Twitch a annoncé la suppression de ce plafond. Les conditions peuvent empirer ou s’améliorer : ce n’est pas le créateur qui décide.

> Je ne monte pas mon infra parce que je pense être meilleur qu’AWS. Je la monte pour choisir mes dépendances, garder une copie que je contrôle et savoir ce que je peux redémarrer sans demander la permission.

## 2. Censure, surveillance et répression : qui tient l’interrupteur ?

Distinguer **l’hébergeur qui suspend un service**, **la plateforme qui contrôle sa distribution**, **l’État qui bloque ou sanctionne**, et **le cloud qui fournit la capacité de stockage ou de traitement à un appareil de surveillance**. Les exemples ci-dessous n’impliquent ni la même intention ni le même cadre juridique.

### États-Unis — De la première à la seconde administration Trump

**2018–2026 · ICE et CBP : le cloud comme infrastructure de contrôle.** En 2018, le contrat Azure d’ICE a suscité une controverse pendant les séparations de familles ; Microsoft disait alors ne pas avoir connaissance d’un usage d’Azure à cette fin. En 2026, *WIRED* a dépouillé les marchés fédéraux à partir de 2023 : parmi les usages documentés d’AWS figurent l’hébergement du logiciel de gestion des enquêtes de Palantir et des systèmes internes d’ICE. *The Guardian* a obtenu des documents suggérant que le volume de données d’ICE sur Azure est passé d’environ 400 To en juillet 2025 à près de 1 400 To en janvier 2026. **Cette hausse ne révèle pas ce que contenaient les données ni si Azure traitait des données issues de la surveillance.** Les contrats ne commencent pas tous avec le retour de Trump.

- [Nitasha Tiku, WIRED, 18 juin 2018 — Microsoft’s Ethical Reckoning Is Here](https://www.wired.com/story/microsofts-ethical-reckoning-is-here/).
- [Caroline Haskins, WIRED, 3 mars 2026 — All the Ways Big Tech Fuels ICE and CBP](https://www.wired.com/story/how-big-tech-is-powering-trumps-immigration-crackdown/).
- [Harry Davies et Yuval Abraham, The Guardian, 17 février 2026 — ICE reliance on Microsoft technology surged amid immigration crackdown](https://www.theguardian.com/us-news/2026/feb/17/ice-microsoft-technology-immigration-crackdown).
- [Brennan Center for Justice, 29 juillet 2026 — DHS’s Domestic Surveillance, Data Collection, and Analytics Tools](https://www.brennancenter.org/our-work/research-reports/dhss-domestic-surveillance-data-collection-and-analytics-tools), inventaire indépendant des outils et des marchés publics.

**2021 · AWS et Parler : une décision privée à la couche hébergement.** Après l’assaut du Capitole, AWS a suspendu l’hébergement de Parler en invoquant des contenus incitant à la violence et une modération insuffisante. La plateforme n’a pas obtenu d’ordonnance provisoire obligeant AWS à rétablir le service. Illustration du pouvoir de l’hébergeur, **pas** d’une injonction du gouvernement Trump ni d’un jugement général sur la légalité de tout déplateformage. Apple et Google ont aussi retiré l’application de leurs boutiques : un autre levier.

- [Makenzie Holland, TechTarget, 11 janvier 2021, article mis à jour avec la décision en référé](https://www.techtarget.com/news/Parler-sues-AWS-seeks-restraining-order/847982/).

**2025 · Cour pénale internationale : des sanctions jusqu’à une messagerie.** Le décret de Donald Trump vise nommément le procureur Karim Khan. AP a rapporté qu’il avait perdu l’accès à sa messagerie hébergée par Microsoft. *Politico* cite Microsoft reconnaissant la déconnexion de l’agent sanctionné, mais affirmant que les services fournis à la CPI n’ont jamais été suspendus. Les modalités précises de la déconnexion ne sont pas établies par ces articles. **Ne pas dire « Microsoft a coupé la CPI ».**

- [Maison-Blanche, décret du 6 février 2025](https://www.whitehouse.gov/presidential-actions/2025/02/imposing-sanctions-on-the-international-criminal-court/).
- [Associated Press, 15 mai 2025 — Les sanctions entravent les travaux de la CPI](https://apnews.com/article/icc-trump-sanctions-karim-khan-court-a4b4c02751ab84c09718b1b95cbd5db3) ; accès direct bloqué lors de la vérification, récit recoupé avec *Politico* et *Lawfare*.
- [Sam Clark, Politico, 4 juin 2025 — Microsoft didn’t cut services to International Criminal Court, its president says](https://www.politico.eu/article/microsoft-did-not-cut-services-international-criminal-court-president-american-sanctions-trump-tech-icc-amazon-google/).

**2025 · ICEBlock : pression de l’État sur la distribution.** Apple a retiré l’application de signalement participatif des opérations d’ICE de l’App Store après les démarches de l’administration Trump. Apple a invoqué la sécurité des agents. Le créateur a contesté l’action de l’administration en justice au titre du Premier amendement. Le dépôt de la plainte n’établit pas l’illégalité du retrait. **Ce n’est pas une coupure de cloud** : l’intérêt est de montrer qu’auto-héberger un service ne suffit pas si l’accès à ton public dépend d’un magasin d’applications.

- [Johana Bhuiyan, The Guardian, 3 octobre 2025 — Apple removes ICE tracking apps after pressure from Trump administration](https://www.theguardian.com/us-news/2025/oct/03/apple-removes-iceblock-app-trump).
- [Susanna Granieri, First Amendment Watch, 9 décembre 2025 — Recours du créateur d’ICEBlock](https://firstamendmentwatch.org/iceblock-app-maker-sues-trump-administration-over-its-pressure-on-apple-to-remove-app/).

### Surveillance de masse — Le cas le plus directement documenté

**2025 · L’unité israélienne 8200 et Azure.** Une enquête conjointe de *The Guardian*, *+972 Magazine* et *Local Call* documente le stockage à grande échelle d’enregistrements d’appels de Palestiniens dans Azure. Microsoft a annoncé en septembre avoir désactivé **certains** services de stockage et d’IA pour une unité du ministère israélien de la Défense ; ce n’est pas la fin de toutes ses relations avec ce ministère. L’enquête situe la mise en service du système en 2022 : ce n’est pas une mesure de Trump. C’est le cas où le lien entre un cloud et une capacité de surveillance est documenté le plus directement dans cette sélection.

- [Harry Davies et Yuval Abraham, The Guardian, 6 août 2025 — Israel relying on Microsoft cloud for expansive surveillance of Palestinians](https://www.theguardian.com/world/2025/aug/06/microsoft-israeli-military-palestinian-phone-calls-cloud).
- [Les mêmes, The Guardian, 25 septembre 2025 — Microsoft coupe certains services](https://www.theguardian.com/world/2025/sep/25/microsoft-blocks-israels-use-of-its-technology-in-mass-surveillance-of-palestinians).
- [Human Rights Watch, 10 octobre 2025 — Analyse et demandes de garanties](https://www.hrw.org/news/2025/10/10/israel/palestine-microsoft-should-avoid-contributing-rights-abuses).

### France et Union européenne — Des leviers déjà utilisés, pas seulement envisagés

**2024–2025 · TikTok en Nouvelle-Calédonie : blocage d’une plateforme entière.** Le gouvernement français a bloqué l’accès pendant les émeutes de mai 2024. Le Conseil d’État a annulé cette décision en avril 2025 : la coupure complète n’était pas bornée au temps nécessaire à la recherche de solutions moins attentatoires. Il a néanmoins admis qu’une interruption puisse être légale sous des conditions strictes en cas de circonstances exceptionnelles. **Blocage d’accès décidé par l’État, pas résiliation d’un hébergement.**

- [20 Minutes, 1er avril 2025 — Le blocage décrété par Gabriel Attal jugé illégal](https://www.20minutes.fr/societe/4146435-20250401-blocage-tiktok-decrete-gabriel-attal-nouvelle-caledonie-2024-juge-illegal).
- [Conseil d’État, 1er avril 2025, décision n° 494511](https://www.conseil-etat.fr/fr/arianeweb/CE/decision/2025-04-01/494511) ; [lecture critique de La Quadrature du Net, partie au recours](https://www.laquadrature.net/2025/04/02/blocage-de-tiktok-en-nouvelle-caledonie-le-conseil-detat-se-derobe-en-faveur-de-larbitraire/).

**2025 · Nayara Energy : des sanctions européennes suivies d’une coupure de cloud en Inde.** Microsoft a suspendu puis rétabli ses services à un raffineur indien lié à des intérêts russes, inscrit sur une liste de sanctions de l’UE. Nayara a saisi la Haute Cour de Delhi, puis a retiré sa requête après le rétablissement des services fin juillet. **Les sources ne montrent pas que Bruxelles ait spécifiquement ordonné à Microsoft de couper le cloud** ; le cas montre ce qui peut arriver quand le prestataire interprète et applique un régime de sanctions.

- [Soibam Rocky Singh, The Hindu, 30 juillet 2025 — Retrait du recours après le rétablissement](https://www.thehindu.com/news/cities/Delhi/microsoft-restores-services-delhi-hc-closes-nayara-energys-plea/article69872774.ece).
- [Theodore Christakis, Lawfare, 29 septembre 2025 — When Governments Pull the Plug](https://www.lawfaremedia.org/article/when-governments-pull-the-plug), analyse comparée Nayara/CPI et distinction entre sanction et ordre de coupure.

**2022–2025 · Règlement européen sur les contenus terroristes en ligne : une heure pour agir.** Le règlement 2021/784 permet à une autorité compétente d’enjoindre à un hébergeur de retirer un contenu qualifié de terroriste ou d’en bloquer l’accès dans l’UE dans l’heure. En juin 2025, le Conseil d’État a rejeté le recours contre le décret d’application français. Il relève que le délai empêche en pratique de faire suspendre l’injonction par un juge avant son exécution, mais considère que les voies de recours prévues restent suffisantes. **Ce n’est pas un pouvoir général de retrait de n’importe quel contenu.**

- [Conseil d’État, 16 juin 2025, décision n° 478441](https://www.conseil-etat.fr/fr/arianeweb/CE/decision/2025-06-16/478441).
- [Landot & associés, 21 juin 2025 — Analyse juridique de la décision](https://blog.landot-avocats.net/2025/06/21/validation-du-regime-retrait-des-contenus-a-caractere-terroristes-qui-se-trouvent-sur-internet-au-terme-dun-combat-contentieux-plus-subtil-quil-ny-parait-plus-douteux-aussi-/).

### Fil possible sur scène

**ICEBlock → unité 8200 → Nayara.** Qui décide si ton public peut te joindre ? Qui décide de ce que permettent les données hébergées ? Qui peut te couper un service en vertu d’une décision prise à l’étranger ? Reprendre la main sur l’hébergement élimine un intermédiaire ; ça ne supprime ni les obligations légales, ni les blocages réseau, ni la dépendance à un canal de distribution.

## 3. Pouvoir économique : quand le fournisseur est aussi concurrent

Parler de **captation de valeur**, de **vente liée** ou d’**éviction** selon le mécanisme observé. « Prédation » peut résumer l’angle de la conférence, mais ces sources ne démontrent ni une stratégie unique ni des prix prédateurs au sens juridique.

### AWS et Elastic — Transformer un logiciel libre en service concurrent

AWS commercialisait un service managé fondé sur Elasticsearch. Elastic lui reprochait notamment la confusion commerciale autour de la marque ; en 2021, l’éditeur a abandonné Apache 2.0 pour les nouvelles versions concernées d’Elasticsearch et de Kibana. AWS a alors lancé OpenSearch à partir de la dernière version sous Apache 2.0, et a présenté le fork comme un moyen de préserver une option libre. Le litige sur la marque a fait l’objet d’un accord en 2022. En 2024, OpenSearch a rejoint la Linux Foundation et Elastic a annoncé l’ajout d’une option AGPL pour les parties libres du code. **Le fork sous Apache 2.0 n’est pas, en soi, une appropriation illégale ; le sujet économique est la capacité d’un hyperscaler à vendre le service via sa propre distribution et à concurrencer l’éditeur.**

- [Christina Cardoza, SD Times, 22 janvier 2021 — Amazon responds to Elastic changing its open-source software license](https://sdtimes.com/open-source/amazon-responds-to-elastic-changing-its-open-source-software-license/).
- [Shay Banon, Elastic, 19 janvier 2021 — Why we had to change Elastic licensing](https://www.elastic.co/blog/why-license-change-AWS) et [AWS, 12 avril 2021 — Introducing OpenSearch](https://aws.amazon.com/blogs/opensource/introducing-opensearch/) : positions des deux parties.
- [Elastic, 16 février 2022 — Accord sur la marque](https://www.elastic.co/blog/elastic-and-amazon-reach-agreement-on-trademark-infringement-lawsuit) ; [Elastic, août 2024 — Annonce de l’option AGPL](https://www.elastic.co/blog/elasticsearch-is-open-source-again) ; [Linux Foundation, septembre 2024 — Transfert d’OpenSearch](https://www.linuxfoundation.org/press/linux-foundation-announces-opensearch-software-foundation-to-foster-open-collaboration-in-search-and-analytics).

### Microsoft et Azure — Rendre l’offre du concurrent moins attractive par les licences

Le régulateur britannique constate en 2025 que, pour certains produits, **le prix de licence payé par AWS ou Google à Microsoft peut dépasser le prix que Microsoft facture à certains de ses propres clients cloud**. Il relève aussi des restrictions de portabilité des licences et conclut à un effet défavorable sur la concurrence au Royaume-Uni. Côté européen, le groupement CISPE a négocié en 2024 un accord prévoyant le retrait de sa plainte en échange d’engagements de Microsoft. AWS, Google Cloud et Alibaba Cloud ne bénéficiaient pas de cet accord. **Un accord avec des plaignants ne vaut ni jugement sur les pratiques ni résolution générale du problème.**

- [Reuters, 31 juillet 2025 — Les conclusions de la CMA sur la concurrence dans le cloud](https://www.reuters.com/legal/litigation/dominance-amazon-microsoft-cloud-harming-competition-uk-says-2025-07-31/) ; [CMA, résumé de la décision, § 29–36 (PDF)](https://assets.publishing.service.gov.uk/media/688b20e6ff8c05468cb7b120/summary_of_final_decision.pdf).
- [Reuters, 10 juillet 2024 — Accord pour régler la plainte du CISPE](https://www.reuters.com/technology/microsoft-clinches-deal-settle-cispe-antitrust-complaint-2024-07-10/) ; [CISPE, 11 juillet 2024 — Texte de l’annonce et périmètre de l’accord](https://www.cispe.cloud/cispe-and-microsoft-agree-settlement-in-fair-software-licensing-case/). Accès direct aux articles Reuters bloqué lors de la vérification ; les faits retenus sont dans les sources primaires.

### Microsoft Teams et Slack — Distribuer son produit avec la suite déjà achetée

Après la plainte de Slack, la Commission européenne a estimé à titre préliminaire que l’intégration de Teams à Microsoft 365 et Office 365 avait pu lui donner un avantage de distribution que les concurrents ne pouvaient pas reproduire, aggravé par les limites d’interopérabilité. En septembre 2025, elle a rendu contraignants des engagements sur des offres moins chères sans Teams, l’interopérabilité et la portabilité des données. **C’est une décision d’engagements, pas une constatation d’infraction.** Exemple de SaaS et de distribution, pas d’hébergement IaaS.

- [franceinfo, 12 septembre 2025 — Microsoft échappe à une amende de l’UE liée à Teams](https://www.franceinfo.fr/monde/europe/union-europeenne/regles-de-concurrence-microsoft-echappe-a-une-amende-de-l-ue-liee-a-son-application-de-visioconference-teams_7488004.html).
- [Commission européenne, 12 septembre 2025 — Engagements rendus contraignants (PDF)](https://ec.europa.eu/commission/presscorner/api/files/document/print/en/ip_25_2048/IP_25_2048_E).

### Amazon, Alphabet et Microsoft — Financer les développeurs d’IA et leur vendre le calcul

Le rapport de la FTC de janvier 2025 étudie Microsoft–OpenAI, Amazon–Anthropic et Alphabet–Anthropic. Il relève des engagements substantiels de dépenses cloud et, selon les accords, des restrictions ou conditions concernant d’autres partenaires, ainsi qu’un accès à des renseignements commerciaux ou techniques sensibles. **Le financeur est aussi le fournisseur auquel une partie des dépenses est promise.** Le rapport décrit des risques pour l’accès au calcul et la mobilité des développeurs ; ce n’est ni une condamnation ni une description garantie des contrats actuels.

- [Anthony Ha, TechCrunch, 18 janvier 2025 — FTC says partnerships like Microsoft-OpenAI raise antitrust concerns](https://techcrunch.com/2025/01/18/ftc-says-partnerships-like-microsoft-openai-raise-antitrust-concerns/).
- [FTC, 17 janvier 2025 — Staff Report on AI Partnerships & Investments](https://www.ftc.gov/reports/ftc-staff-report-ai-partnerships-investments-6b-study) ; accès direct bloqué lors de la vérification, constats recoupés avec [l’analyse de Squire Patton Boggs, 24 janvier 2025](https://www.squirepattonboggs.com/insights/publications/ftc-report-on-ai-sector-illuminates-future-enforcement/).

### Microsoft et Activision Blizzard — Racheter le contenu qui fait vivre un service de streaming

La CMA a bloqué le projet initial en 2023 parce qu’elle craignait que Microsoft contrôle des jeux importants pour des services concurrents de cloud gaming. Elle a ensuite autorisé une opération modifiée : Ubisoft obtient les droits de diffusion en cloud gaming **hors Espace économique européen** sur les jeux PC et console d’Activision couverts par l’accord. La fenêtre de quinze ans concerne les nouveaux titres couverts, pas la seule durée d’exploitation de leurs droits. **Le cas établit un risque d’éviction en cas de rachat sans modification, pas que Microsoft aurait déjà coupé l’accès à ces jeux.**

- [Dan Milmo, The Guardian, 13 octobre 2023 — Microsoft completes $69bn deal to buy Call of Duty maker](https://www.theguardian.com/business/2023/oct/13/microsoft-deal-to-buy-call-of-duty-maker-activision-blizzard-cleared-by-uk).
- [CMA, 13 octobre 2023 — Autorisation après la cession des droits cloud](https://www.gov.uk/government/news/microsoft-concession-a-gamechanger-that-will-promote-competition).

### Deux repères qui évitent les raccourcis

- **Crédits cloud : risque, pas preuve de prédation.** L’[Autorité de la concurrence française](https://www.autoritedelaconcurrence.fr/fr/communiques-de-presse/informatique-en-nuage-cloud-lautorite-de-la-concurrence-rend-son-avis-sur-le) signale en 2023 le risque qu’une jeune entreprise construise chez l’acteur qui l’a subventionnée au démarrage, alors qu’un plus petit hébergeur ne peut pas offrir le même montant. La [CMA, § 22](https://assets.publishing.service.gov.uk/media/688b20e6ff8c05468cb7b120/summary_of_final_decision.pdf), reconnaît le risque mais ne conclut pas qu’en 2025, en l’état, ces crédits nuisent à la concurrence au Royaume-Uni.
- **La désignation n’est pas une condamnation.** En décembre 2026, la [Commission européenne a désigné AWS et Azure comme contrôleurs d’accès au titre du DMA](https://france.representation.ec.europa.eu/informations-et-evenements/informations/la-commission-designe-les-services-en-nuage-damazon-et-de-microsoft-au-titre-du-reglement-sur-les-2026-12-08_fr). C’est l’application d’un régime d’obligations, pas la preuve que toute pratique citée ci-dessus est abusive. [The Register, 8 décembre 2026](https://www.theregister.com/paas-and-iaas/2026/12/08/brussels-slaps-aws-and-azure-with-cloud-gatekeeper-status/5315268).

**Sur scène : Elastic → licences Microsoft → Activision.** Le premier montre comment le fournisseur peut devenir ton concurrent ; le deuxième, comment une licence peut changer le prix de l’alternative ; le troisième, comment le contrôle d’un catalogue peut décider quels services de streaming ont une chance de décoller.
