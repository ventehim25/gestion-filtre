# 📖 BIBLE FILTROPRO — 10 ans, argent maximum, simplicité maximum

> **Le document unique.** Tu le relis chaque trimestre pendant 10 ans. Il répond toujours à trois questions : **quoi construire, dans quel ordre, et combien ça rapporte.**
>
> Trois lois gravées en tête de toutes les pages :
> **Loi 1.** L'argent le plus facile est celui que tu as déjà gagné mais pas encaissé (**impayés**).
> **Loi 2.** Le deuxième argent le plus facile dort dans ton stock (**rotation**).
> **Loi 3.** Le client le moins cher est celui qui revient tout seul (**garages fidélisés, Google**).
> Tout le reste — nouveaux clients, nouvelles villes, nouveaux services — vient APRÈS ces trois lois.
>
> Et une règle d'usage : **si une fonctionnalité demande plus de 2 gestes ou une explication, elle est mal conçue.** On la redessine ou on la jette.
>
> **Dernière mise à jour : 18/07/2026** — **TOUTES les idées des phases 1-2 sont en ligne** ✅ : §4.1 (14/07), §4.3/§4.11-§4.16 (18/07, SQL `idees_bible_19_24.sql` collé ✓), puis §4.2 dormant, §4.4 bilan hebdo, §4.5 fiche produit, §4.6 commandes garages + chargement (page `/commandes`), §4.7 prédictif, §4.8 catalogue public SEO (`/c/…` + sitemap), §4.9 paliers, §4.10 rappels vidange — **SQL à coller : `supabase/idees_bible_2eme_vague.sql`**. Reste côté commerçant : taguer les clients, fiche Google Business (idée 25). Prochaines constructions = phase 3 (abonnement réappro, mode livreur) quand les seuils du §5.3 sont atteints.

---

# 1. VISION 10 ANS — trois trajectoires

Les trois trajectoires ne sont pas des choix : elles se **cumulent**. T1 tout de suite, T2 dès le mois 2, T3 en tâche de fond. Chacune finance la suivante.

## T1 · Le comptoir augmenté (années 0-2 — la fondation, obligatoire)

**L'idée.** Tu restes seul, mais l'app fait le travail d'un comptable, d'un agent de recouvrement et d'un gestionnaire de stock. Aujourd'hui tu perds de l'argent par trois fuites invisibles : les impayés qui traînent (ton bénéfice dort chez les autres), la marge mal facturée (prix garage donné à un client comptoir dans la précipitation), et le capital gelé dans du stock qui ne bouge plus. T1 colmate les trois.

**Ta journée (année 1).** 7h30, tu ouvres l'app. L'accueil te dit : *« 3 clients à relancer (4 200 MAD) — 2 filtres à recommander — objectif du jour : 1 100 MAD de bénéfice »*. Tu tapes une fois sur chaque relance, WhatsApp part tout seul. Tu vends au comptoir : le scan trouve la boîte, le prix du client s'applique tout seul selon son segment, une pastille discrète te confirme que la marge est bonne. Le vendredi 18h, ton bilan de la semaine arrive sur WhatsApp. Zéro cahier, zéro calcul de tête, zéro nuit à compter.

**Revenu estimé.** +30 à 50 % de **bénéfice net à volume constant**. Ce n'est pas de la magie : si tu portes 15 000 MAD d'impayés permanents, que tu perds 2-3 points de marge sur la moitié des ventes par improvisation de prix, et que 10 000 MAD dorment en stock mort, la somme récupérable dépasse largement 1 500-3 000 MAD/mois.

**Premier pas concret.** Les relances d'impayés améliorées (semaine 1, spec §4.1). La page `/rappels` existe déjà — il faut la brancher sur WhatsApp en un tap et l'amener sur l'accueil.

## T2 · Le grossiste des garages (années 1-5 — le moteur de croissance)

**L'idée.** Tes tournées cessent d'être de la prospection pour devenir des **livraisons vendues d'avance**. Les garages t'envoient leur liste par WhatsApp (« 2 oe667/6, 1 hu7032z, 4 wl 7510 »), l'app la transforme en vente préparée, ton téléphone te dit exactement quoi charger dans le véhicule. Le garage qui trouve plus simple de commander chez toi que d'appeler ton concurrent… commande chez toi.

**Ta journée (année 3).** La veille au soir, 8 commandes WhatsApp sont déjà converties en ventes préparées, les garages sont passés en statut « préparée » sur la carte. Le matin, l'app te sort la liste de chargement : « 12× OE667/6 · 6× HU7032Z · 4× WL 7510 », cases à cocher. Tu livres, tu encaisses, chaque garage a son plafond de crédit et son badge de fiabilité — tu ne te poses plus la question « je lui fais crédit ou pas ? », le chiffre est sous tes yeux. À ~30 garages actifs, tu lances le service payant « réappro automatique » : tu passes AVANT qu'ils commandent, parce que l'app connaît leur consommation.

**Revenu estimé.** ×2 à ×4 le volume actuel, plus une **rente d'abonnements** : 30 garages × 149 MAD/mois ≈ 4 500 MAD/mois récurrents, avant même de vendre une pièce. C'est à ce moment que tu embauches un livreur — l'app lui donne le circuit et les quantités, les prix d'achat et le capital restent masqués (l'œil existe déjà). Toi tu gardes les achats, les prix et la relation.

**Premier pas concret.** Le parseur de commandes WhatsApp (mois 2-3, spec §4.6).

## T3 · La plateforme pièces auto Maroc (années 3-10 — le billet à cent millions, contrôlé)

**L'idée.** Ton actif le plus sous-estimé n'est pas ton stock : c'est ta **table `applications`** — les vraies compatibilités véhicule↔filtre (données Filtron réelles, 82 véhicules pour certaines références), en français, pour le parc roulant marocain. Personne au Maroc ne l'offre proprement en ligne. Publiée en catalogue public, chaque page attire sur Google le garagiste ou le particulier qui tape « filtre huile Berlingo 1.5 BlueHDi » — gratuitement, pour toujours, pendant que tu dors.

**Ta journée (année 7).** Le catalogue reçoit des milliers de visites par mois. Les demandes de prix arrivent sur ton WhatsApp sans que tu aies prospecté. Des confrères d'autres villes paient pour être listés sur TES pages (ou te versent une commission sur les contacts). Tu ne portes plus les cartons : tu pilotes les données, les prix et le réseau. « FiltroPro » n'est plus une boutique, c'est une marque et une infrastructure.

**Revenu estimé.** Le commerce (T1+T2) **plus** des revenus de plateforme : listings payants (des confrères à 200-500 MAD/mois), commissions 3-5 % sur les mises en relation, licence des données de compatibilité à d'autres commerçants.

**Premier pas concret.** Le catalogue public SEO (mois 4-6, spec §4.8) — coût quasi nul, il réutilise des données que tu possèdes déjà.

---

# 2. LES IDÉES QUI RAPPORTENT — classées par (argent × simplicité)

## 2.1 Le classement

| # | Idée | Argent | Quand ça paye | Effort | Geste utilisateur |
|---|------|--------|---------------|--------|-------------------|
| 1 | ✅ Relances impayés WhatsApp 1-tap | 💰💰💰 | Semaine 1 | S | 1 tap |
| 2 | ✅ Prix par segment (comptoir/garage/gros) | 💰💰💰 | Immédiat, permanent | S | 0 geste après le taggage |
| 3 | ✅ Limite de crédit + badge fiabilité payeur | 💰💰 | Au premier impayé évité | S | 0 geste |
| 4 | ✅ Promo stock dormant 60 j | 💰💰 | Chaque trimestre | S | 1 tap |
| 5 | ✅ Marge visible à la vente (garde-fou) | 💰💰 | Immédiat | S | 0 geste |
| 6 | ✅ Bilan hebdo WhatsApp (bouton /stats) | 💰 (pilotage) | Chaque vendredi | S | lire |
| 7 | ✅ Commande WhatsApp → vente préparée | 💰💰💰 | Mois 2-3 | M | coller + valider |
| 8 | ✅ Liste de chargement (onglet /commandes) | 💰💰 (temps) | Mois 3 | S | lire + cocher |
| 9 | ✅ Réappro prédictif (jours de stock restants) | 💰💰 | Mois 3-4 | M | lire + commander |
| 10 | ✅ Catalogue public SEO (/c/…) | 💰💰💰 | Mois 6-12 (composé) | M | 0 geste |
| 11 | ✅ Fidélité paliers garages (remise trimestrielle) | 💰💰 | Mois 6 | S | 1 tap pour valider |
| 12 | ✅ Rappel vidange client final | 💰💰💰 | Mois 6-9 | M | 1 tap |
| 13 | ✅ Fiche produit WhatsApp | 💰 | Immédiat | S | 1 tap |
| 14 | Abonnement « réappro auto » garages | 💰💰💰 | Année 2+ | L | — |
| 15 | Mode livreur (embauche sans perte de contrôle) | 💰💰 | Année 2-3 | M | — |
| 16 | 💡 BONUS — Achats groupés entre confrères | 💰💰 | Année 3+ | L | — |
| 17 | Marketplace / listings payants confrères | 💰💰💰 | Année 4+ | L | — |
| 18 | ✅ Pack vidange (filtre + huile en 1 tap) | 💰💰💰 | Immédiat | S | 1 tap |
| 19 | ✅ Registre « j'ai pas » (ventes perdues) | 💰💰💰 | Dès le 1er mois | S | 1 tap |
| 20 | ✅ Kit véhicule (huile + air + habitacle du même véhicule) | 💰💰 | Immédiat | M | 1 tap |
| 21 | ✅ Clients endormis (« à réveiller ») | 💰💰 | Chaque mois | S | 1 tap |
| 22 | ✅ Devis WhatsApp 1-tap (valable 7 j) | 💰💰 | Immédiat | S | 1 tap |
| 23 | ✅ Diffusion arrivages/promos (statut WhatsApp) | 💰💰 | Chaque semaine | S | 1 tap + partager |
| 24 | ✅ Parrainage garages (avoir 100 MAD) | 💰💰 | Mois 2-3 | S | 1 choix |
| 25 | 💡 BONUS — Fiche Google Business (zéro code, à faire par MOI) | 💰💰 | Mois 1-3 | S | 1 h un dimanche |

**Comment lire ce tableau :** les idées 1-6 sont la trajectoire T1 (l'argent déjà gagné), 7-12 ouvrent T2 (la croissance), 10 et 17 construisent T3 (la plateforme). L'ordre du tableau EST l'ordre de construction. **✅ = déjà en ligne** (idées 1-2-3 livrées le 14/07/2026). L'idée 18 est arrivée avec la catégorie Huile moteur : elle se classe en réalité juste derrière les relances — à construire en phase 1.

## 2.2 Détail des idées (problème → solution → argent → geste)

### Idée 1 · Relances impayés WhatsApp — *l'idée n° 1, sans débat*

- **Le problème.** « Je te paye la prochaine fois » — et la prochaine fois c'est dans 45 jours. Cet argent est TON bénéfice, déjà gagné, qui dort chez les autres. Et relancer au téléphone, c'est gênant socialement — donc tu ne le fais pas, ou trop tard. La page `/rappels` liste déjà les impayés, mais lister ne suffit pas : il faut que l'action tienne en un tap.
- **La solution.** L'app te montre chaque matin sur l'accueil qui relancer (cadence J+7, J+15, J+30) et envoie un WhatsApp poli pré-écrit, FR ou darija, en un tap. Le message écrit n'est pas gênant : c'est « l'application » qui rappelle, pas toi. C'est même un signe de sérieux.
- **Pourquoi ça rapporte.** Si tu portes 15 000 MAD d'impayés en permanence et que les relances raccourcissent le délai moyen de 30 à 15 jours, tu libères ~7 500 MAD de trésorerie **en continu** — que tu réinvestis en stock qui tourne à ~40 % de marge. Effet composé toute l'année : c'est plusieurs milliers de MAD de bénéfice annuel, sur de l'argent déjà gagné.
- **Le geste.** Accueil → carte « À relancer » → tap sur le bouton WhatsApp du client. Le message part, le client sort de la liste 7 jours. C'est tout.
- **Effort : S** — spec §4.1.

### Idée 2 · Prix par segment — *la marge qui se répare toute seule*

- **Le problème.** Au comptoir, tu improvises le prix. Le garage fidèle mérite −8 %, le client de passage paye plein tarif — mais dans la précipitation tu donnes parfois le prix garage à tout le monde, ou tu oublies quelle remise tu avais accordée à qui. Chaque erreur = marge brûlée, invisible, quotidienne.
- **La solution.** Chaque client a un type (comptoir / garage / gros) avec sa remise en % ; à la vente, dès que tu choisis le client, le bon prix s'applique **tout seul** sur chaque ligne — modifiable à la main si besoin.
- **Pourquoi ça rapporte.** +2 à 3 points de marge sur la moitié de tes ventes. Sur 40 000 MAD de CA mensuel, c'est 400-600 MAD/mois récupérés sans aucun effort — 5 000-7 000 MAD/an. Et dans l'autre sens : le garage qui voit que « son » prix est toujours le même, sans discussion, te fait confiance et arrête de négocier chaque ligne.
- **Le geste.** Zéro au quotidien. Tu tagues une fois tes 20 meilleurs clients (15 minutes sur ton téléphone), ensuite c'est automatique pour toujours.
- **Effort : S** — spec §4.1 (même migration que l'idée 1).

### Idée 3 · Limite de crédit + badge fiabilité

- **Le problème.** Le garage qui doit déjà 4 000 MAD et qui recharge le camion. Tu n'oses pas dire non de tête, parce que tu n'as pas le chiffre sous les yeux au moment exact de la vente — et dire « attends, je vérifie mon cahier » casse la relation.
- **La solution.** Un plafond de crédit par client ; à la vente, si le nouveau total dépasse, un bandeau rouge non bloquant : « ⚠ dépasse sa limite de 800 MAD ». Plus un badge automatique calculé sur l'historique réel : 🟢 paye en moins de 7 jours, 🟠 7-30 jours, 🔴 plus de 30 jours.
- **Pourquoi ça rapporte.** Une seule créance douteuse évitée (2 000-5 000 MAD chez un garage qui « disparaît ») paye dix ans de cette fonctionnalité. Et le bandeau te donne une excuse sociale parfaite : « l'application me bloque, régularise d'abord un peu » — ce n'est pas toi qui refuses, c'est le système.
- **Le geste.** Zéro — l'alerte vient à toi au moment exact où tu en as besoin.
- **Effort : S** — spec §4.1.

### Idée 4 · Promo stock dormant

- **Le problème.** Chaque filtre immobile depuis 60 jours et plus est du capital gelé. 10 000 MAD de stock mort à 40 % de marge potentielle = 4 000 MAD de bénéfice que tu ne feras JAMAIS s'il ne bouge pas — pendant que les best-sellers, eux, attendent que tu aies la trésorerie pour les recommander.
- **La solution.** L'app détecte les dormants (aucune vente depuis 60 jours, stock > 0), les trie par valeur immobilisée, propose un prix promo (−15 %) et un message WhatsApp prêt à diffuser (statut WhatsApp, groupes de garages).
- **Pourquoi ça rapporte.** Libérer 10 000 MAD dormants = 10 000 MAD réinvestis dans OE667/6 et compagnie qui tournent chaque mois. Mieux vaut −15 % aujourd'hui que 0 % pour toujours. À chaque trimestre, cette liste te rend 2 000-5 000 MAD de trésorerie.
- **Le geste.** 1 tap « Promo −15 % » par produit, ou 1 tap « Promo WhatsApp » pour diffuser la liste (le bouton existe déjà côté produits).
- **Effort : S** — spec §4.2.

### Idée 5 · Marge visible à la vente

- **Le problème.** Dans la précipitation, une remise de trop et tu vends À PERTE sans le voir — le prix d'achat n'est pas sous tes yeux, surtout sur les variantes de marque dont les coûts diffèrent (le Mann coûte plus cher que le Flag).
- **La solution.** Sur chaque ligne de vente, un point de couleur discret : 🟢 marge normale, 🟠 marge < 15 %, 🔴 prix sous le coût d'achat. Personne d'autre que toi ne comprend le code couleur — le client en face ne voit qu'un petit point.
- **Pourquoi ça rapporte.** Les ventes à perte accidentelles disparaissent complètement. Si ça t'arrive ne serait-ce que 2 fois par mois sur un panier de 150 MAD, c'est ~1 000 MAD/an sauvés, et surtout : la certitude de ne jamais travailler pour rien.
- **Le geste.** Zéro. Le point est là, tu le vois ou pas.
- **Effort : S** — spec §4.3.

### Idée 6 · Bilan hebdo automatique

- **Le problème.** Tu pilotes au ressenti. Les mauvaises semaines se voient trois semaines trop tard, quand la trésorerie coince déjà.
- **La solution.** Chaque vendredi, un message WhatsApp à toi-même (d'abord déclenché par un bouton, plus tard automatique) : bénéfice réel de la semaine, % encaissé/vendu, total impayés + le plus vieux, top 3 des ventes, valeur du stock dormant, comparaison avec la semaine précédente.
- **Pourquoi ça rapporte.** Indirect mais décisif : c'est le tableau de bord (§7) qui vient à toi au lieu que tu ailles le chercher. Une dérive détectée avec 3 semaines d'avance, c'est une décision (relance, promo, stop crédit) prise à temps.
- **Le geste.** Lire un message le vendredi soir.
- **Effort : S** — spec §4.4.

### Idée 7 · Commande WhatsApp → vente préparée — *la porte de la trajectoire T2*

- **Le problème.** Les garages t'appellent ou t'envoient des listes en vrac ; tu notes sur un papier ; tu oublies une ligne ; la tournée part incomplète ; le garage déçu commande la fois suivante chez celui qui n'oublie pas.
- **La solution.** Tu colles le message WhatsApp du garage dans l'app. Le parseur reconnaît les références ligne par ligne (insensible aux espaces et à la casse, variantes de marque comprises : « hu7032z » → Mann, rattaché au produit Filtron OE667/6, au prix de la variante Mann). Ce qui est reconnu devient une **vente préparée** liée au client du garage ; ce qui ne l'est pas s'affiche en rouge pour choix manuel — **jamais de devinette sur une référence**.
- **Pourquoi ça rapporte.** Zéro oubli = zéro vente ratée. Mais le vrai mécanisme est ailleurs : ça rend la commande **facile côté garage**. Le garage qui sait que « j'envoie ma liste sur WhatsApp et c'est réglé » commande plus souvent chez toi que chez le concurrent qu'il faut appeler et faire répéter. C'est de la part de marché structurelle : 5 garages qui passent d'une commande par mois à trois, à 300 MAD de panier et 35 % de marge, c'est ~2 000 MAD/mois de bénéfice en plus.
- **Le geste.** Copier le message dans WhatsApp → le coller dans l'app → valider. Deux gestes.
- **Effort : M** — spec §4.6.

### Idée 8 · Liste de chargement par tournée

- **Le problème.** Le matin, tu charges le véhicule de mémoire. Un carton oublié = « je te l'apporte la prochaine fois » = une vente en pause qui devient souvent une vente perdue.
- **La solution.** L'app agrège toutes les ventes préparées des garages de la tournée du jour en une seule liste : « 12× OE667/6 · 6× HU7032Z · 4× WL 7510 », groupée par catégorie, cases à cocher pendant que tu charges.
- **Pourquoi ça rapporte.** Fini les allers-retours (du gasoil et des heures) et les livraisons incomplètes. Une heure gagnée par tournée × 2-3 tournées/semaine = une demi-journée par semaine rendue au comptoir ou à la prospection.
- **Le geste.** Lire et cocher.
- **Effort : S** — spec §4.6 (même chantier que l'idée 7).

### Idée 9 · Réappro prédictif

- **Le problème.** La rupture sur une référence qui tourne est la pire perte du métier : le client va en face, ET il apprend le chemin d'en face. Le `stock_min` fixe actuel ne suffit pas — il ne connaît pas la vitesse réelle de chaque référence.
- **La solution.** L'app calcule la vitesse réelle de vente (90 derniers jours) et affiche les **jours de stock restants** : « OE667/6 : 8 j restants — suggère d'en commander 20 ». Liste triée par urgence, groupée par fournisseur habituel, consultable au moment où tu passes ta commande.
- **Pourquoi ça rapporte.** Chaque rupture évitée sur un best-seller préserve la marge du mois sur cette référence ET le client. Si OE667/6 te rapporte 400 MAD/mois de marge, une rupture de 10 jours coûte ~130 MAD + le risque du client perdu. Sur 10 références qui tournent, c'est structurel.
- **Le geste.** Lire la liste en passant ta commande fournisseur. Rien à saisir.
- **Effort : M** — spec §4.7.

### Idée 10 · Catalogue public SEO — *l'actif qui travaille pendant que tu dors*

- **Le problème.** Tes nouveaux clients viennent uniquement du bouche-à-oreille et des tournées — des canaux qui coûtent ton temps, la ressource que tu n'as pas. Pendant ce temps, des gens tapent chaque jour sur Google « filtre huile Duster 1.5 dCi » et tombent sur rien d'utile au Maroc.
- **La solution.** Une page publique par référence : réf, photo, dimensions, **liste des véhicules compatibles** (ta table `applications`), marques équivalentes, bouton « Demander le prix sur WhatsApp ». **Sans prix affiché** : le prix se discute au Maroc, et la visite doit se convertir en conversation WhatsApp — là où tu vends.
- **Pourquoi ça rapporte.** Le SEO est **composé** : chaque page publiée travaille pour toujours, sans budget pub. Dans 12 mois, « filtre huile DS3 Crossback Maroc » = toi. Un seul client Google par jour à 100 MAD de panier ≈ 36 000 MAD/an de CA nouveau, coût d'acquisition zéro. Et c'est la fondation de la trajectoire T3 : le jour où ce catalogue a du trafic, il devient une plateforme.
- **Le geste.** Zéro — ça tourne seul une fois construit.
- **Effort : M** — spec §4.8.

### Idée 11 · Fidélité paliers garages

- **Le problème.** Rien ne récompense le garage fidèle, et rien ne le retient le jour où un concurrent passe avec −5 %. La fidélité non structurée est fragile.
- **La solution.** Des paliers trimestriels automatiques : > 3 000 MAD/trimestre → −5 % ; > 8 000 → −8 % ; > 15 000 → −10 %. L'app calcule le CA réel de chaque client et te **suggère** la mise à jour de sa remise — tu valides d'un tap (jamais automatique : c'est du prix). Tu annonces les paliers aux garages : ils connaissent la règle du jeu.
- **Pourquoi ça rapporte.** Le garage qui sait qu'il lui manque 900 MAD pour atteindre le palier −8 % **concentre ses achats chez toi** au lieu de les répartir. La remise s'autofinance par le volume déplacé de chez tes concurrents vers toi — c'est le même mécanisme que les grossistes pros, à ton échelle.
- **Le geste.** 1 tap pour valider une suggestion de palier, une fois par trimestre.
- **Effort : S** — spec §4.9 (calcul sur données existantes).

### Idée 12 · 💡 BONUS — Rappel vidange client final (*l'idée qui attache les garages pour toujours*)

- **Le problème.** Le garage oublie de rappeler ses clients pour la vidange → il perd la main-d'œuvre, tu perds le filtre. Personne ne tient cet agenda, parce que c'est fastidieux.
- **La solution.** À la livraison (ou à la vente), toi ou le garage notez en 5 secondes : « Dacia de Ahmed, vidange aujourd'hui ». Dans 5 mois, l'app te dit : « rappelle au garage que la Dacia de Ahmed est due ». Un tap → WhatsApp au garage : « Salam, la Dacia de Ahmed arrive à sa vidange — je te livre le filtre ? ».
- **Pourquoi ça rapporte.** Chaque rappel converti = 1 filtre vendu + de la main-d'œuvre offerte au garage. **Le garage gagne un client rappelé, toi tu gagnes la pièce — et le garage ne peut plus te quitter : c'est TON app qui nourrit SON agenda.** À 30 garages × 3-4 rappels convertis/mois × ~30 MAD de marge par filtre, c'est ~3 000 MAD/mois de flux permanent, plus la fidélité structurelle qui n'a pas de prix.
- **Le geste.** À la vente : 1 champ texte optionnel (5 secondes). Cinq mois plus tard : 1 tap.
- **Effort : M** — spec §4.10.

### Idée 13 · 💡 BONUS — Fiche produit WhatsApp (le vendeur silencieux)

- **Le problème.** On te demande dix fois par jour « t'as le filtre pour … ? » — tu réponds par un « oui » sec ou une photo floue de la boîte.
- **La solution.** Un tap sur un produit → message WhatsApp prêt : photo, référence, dimensions, « compatible avec : … » (3-4 véhicules de `applications`), ton numéro. Tu réponds par une fiche pro en 5 secondes.
- **Pourquoi ça rapporte.** Ça convertit mieux qu'un « oui » (le client voit la boîte, les compatibilités, il fait confiance), et chaque fiche transférée dans un groupe WhatsApp de garagistes est de la pub gratuite signée FiltroPro.
- **Le geste.** 1 tap depuis la fiche produit.
- **Effort : S** — spec §4.5.

### Idée 18 · 🆕 Pack vidange — *filtre + huile sur la même visite*

- **Le problème.** Le client (ou le garage) t'achète le filtre OE667/6 à ~30 MAD… et achète le bidon d'huile à 300 MAD ailleurs. Or une vidange, c'est TOUJOURS les deux ensemble — tu laisses partir la plus grosse ligne du ticket. L'huile est maintenant au catalogue (Castrol, Motul, Total, Mannol, Fanfaro, Pemko, Kansler) : il faut qu'elle sorte systématiquement avec le filtre.
- **La solution.** À la vente, dès qu'un filtre à huile entre dans le panier, l'app propose discrètement « 🛢️ + l'huile ? » avec les huiles en stock — un tap et la ligne s'ajoute (remise du client appliquée, pastille de marge comprise).
- **Pourquoi ça rapporte.** C'est le panier multiplié par 5 à 10 **sur une visite déjà payée**. La marge huile (15-25 %) est plus faible en %, mais énorme en absolu : ~45-70 MAD par bidon contre ~12 MAD sur le filtre seul. Si 10 vidanges par semaine passent au pack, c'est **+2 000 à 2 500 MAD de marge par mois** — sans un client de plus, sans un geste de plus qu'un tap.
- **Le geste.** 1 tap sur la suggestion qui apparaît toute seule. Rien à chercher, rien à configurer.
- **Effort : S** — spec §4.11.

### Idée 19 · 🆕 Registre « j'ai pas » — *l'étude de marché gratuite que tu jettes chaque jour*

- **Le problème.** Chaque jour, on te demande 3-5 références que tu n'as pas. Tu dis « j'ai pas », le client va en face, et l'information disparaît. C'est la meilleure étude de marché possible — de la demande RÉELLE, avec le client devant toi — et elle part à la poubelle.
- **La solution.** Quand la recherche ne trouve rien (ou que tu n'as pas le stock), un bouton « ❌ J'ai pas » enregistre la référence demandée en 1 tap. À la 3ᵉ demande de la même référence, l'app te dit : « OE667/6 demandé 3× ce mois → stocke-le ».
- **Pourquoi ça rapporte.** Une référence ajoutée sur demande réelle est une vente quasi garantie à ~40 % de marge, ET un client qui apprend que « lui, il a » — il revient et il le dit. 5 références identifiées par mois × 2-3 ventes chacune × 12 MAD de marge ≈ **150-400 MAD/mois qui composent** : le mois suivant elles vendent encore. Au bout d'un an, ton stock est sculpté par la demande de TA ville, pas par le catalogue du fournisseur.
- **Le geste.** Le client demande → tu cherches → pas trouvé → 1 tap « ❌ J'ai pas » (la réf est déjà tapée dans la recherche, rien à ressaisir). La liste triée par fréquence t'attend dans `/reappro`.
- **Effort : S** — spec §4.12.

### Idée 20 · 🆕 Kit véhicule — *la vente croisée par la donnée que toi seul possèdes*

- **Le problème.** Le client vient pour le filtre à huile du Duster. Les filtres air et habitacle du MÊME véhicule, il les changera « plus tard » — c'est-à-dire ailleurs. Tu as pourtant dans `applications` la liste exacte des filtres de chaque véhicule : la donnée est là, elle ne vend pas.
- **La solution.** À la vente, quand le filtre ajouté est lié à un véhicule, l'app affiche les AUTRES filtres compatibles du même véhicule **en stock** : « Ce véhicule prend aussi : filtre air {réf} · habitacle {réf} — ajouter ? ». Jamais de devinette : uniquement les compatibilités de la table `applications`.
- **Pourquoi ça rapporte.** +1 filtre sur 1 vente sur 5, c'est +12-20 MAD de marge par occurrence. À 15 ventes de filtres/jour, ça fait **~900-1 800 MAD de marge/mois** sur des clients déjà devant toi. Pour les garages : le kit complet (huile + air + habitacle + bidon) monte le panier vidange de 30 à 450+ MAD.
- **Le geste.** 1 tap par filtre suggéré. La rangée s'ignore sans friction.
- **Effort : M** — spec §4.13.

### Idée 21 · 🆕 Clients endormis — *le client qui a disparu sans bruit*

- **Le problème.** Un garage qui commandait chaque mois s'arrête. Tu ne le remarques que 6 mois plus tard — il est déjà installé chez le concurrent. Un client régulier perdu = 200-500 MAD de marge mensuelle évaporée en silence.
- **La solution.** Le miroir exact des relances impayés (déjà livrées) : une carte accueil « 😴 À réveiller » — clients avec ≥ 3 achats dans l'historique et AUCUN achat depuis 45 jours. Un tap → WhatsApp : « Salam {nom} 🙏 Ça fait un moment ! Dis-moi ce qu'il te faut, je te prépare ça » (+ la promo en cours s'il y en a une).
- **Pourquoi ça rapporte.** Réveiller UN garage régulier par mois = 200-500 MAD/mois de marge récupérée, en continu. Coût : un tap. C'est la rétention la moins chère qui existe — et le message arrive souvent pile quand le concurrent a fait une erreur.
- **Le geste.** Accueil → carte « À réveiller » → tap WhatsApp. Le client sort de la liste 30 jours.
- **Effort : S** — spec §4.14.

### Idée 22 · 🆕 Devis WhatsApp — *l'écrit vend mieux que le marchandage*

- **Le problème.** « Fais-moi un prix pour cette liste » — tu réponds de tête, le garage compare, rappelle, tu as oublié ce que tu avais dit. Pas de trace = pas de relance = négociation recommencée à zéro à chaque fois.
- **La solution.** Le panier de `/ventes` peut sortir en **devis** au lieu d'une vente : un tap « 📄 Devis WhatsApp » compose un message propre (lignes, remise du client déjà appliquée, total, « valable 7 jours ») et l'envoie au client.
- **Pourquoi ça rapporte.** Un prix écrit avec une validité **ferme la porte au marchandage ligne par ligne** (+1-2 points de marge préservés) et convertit mieux : le garage transfère ton devis à son client final pour valider la réparation — c'est lui qui vend pour toi. Et le devis non conclu à J+5 est une relance toute prête.
- **Le geste.** Composer le panier comme d'habitude → 1 tap « Devis » au lieu de « Vendre ». Rien d'autre.
- **Effort : S** — spec §4.15.

### Idée 23 · 🆕 Diffusion arrivages & promos — *le statut WhatsApp, ta vitrine gratuite*

- **Le problème.** Tu reçois de la marchandise, personne ne le sait. Tes 300+ contacts WhatsApp (clients, garages, confrères) regardent les statuts tous les jours — et tu ne publies rien, ou un effort manuel irrégulier.
- **La solution.** Un bouton « 📣 Arrivages » compose automatiquement le message de la semaine : produits reçus/réapprovisionnés depuis 7 jours + promos en cours (`prix_promo`), format propre avec ton numéro. Tu le partages en statut WhatsApp et dans ta liste de diffusion garages.
- **Pourquoi ça rapporte.** Le statut WhatsApp est le canal marketing le plus vu au Maroc et il est **gratuit**. 2-3 ventes déclenchées par semaine à 100-300 MAD de panier ≈ **1 000-3 000 MAD/mois de CA** pour 1 tap hebdomadaire. Régularité = les clients prennent l'habitude de checker TON statut avant d'acheter.
- **Le geste.** Vendredi : 1 tap « Arrivages » → partager. 30 secondes.
- **Effort : S** — spec §4.16.

### Idée 24 · 🆕 Parrainage garages — *tes meilleurs commerciaux travaillent déjà pour toi gratuitement*

- **Le problème.** Tes garages contents parlent de toi… quand ça se présente. Rien ne les motive à le faire activement, et tu ne sais jamais qui t'a amené qui.
- **La solution.** Une règle simple, annoncée à tous : « amène-moi un garage, tu as **100 MAD d'avoir** à sa première commande ». À la création d'un client garage, tu choisis le parrain ; à la première vente du filleul, l'app crée l'avoir du parrain et te le rappelle à sa prochaine vente (« avoir 100 MAD à déduire »).
- **Pourquoi ça rapporte.** Un garage actif vaut 200-500 MAD de marge PAR MOIS ; tu l'acquiers pour 100 MAD **une seule fois**, payés uniquement au succès. Il n'existe pas de coût d'acquisition plus bas — et le filleul arrive pré-vendu par quelqu'un qu'il croit.
- **Le geste.** À la création du garage : 1 choix dans une liste « parrainé par… ». Le reste est automatique.
- **Effort : S** — spec §4.15 (même chantier que l'avoir).

### Idée 25 · 💡 BONUS — Fiche Google Business (zéro ligne de code, une heure un dimanche)

- **Le problème.** Quelqu'un tape « pièces auto » + ta ville sur Google Maps : tu n'existes pas. Tes concurrents non plus, souvent — la place est à prendre gratuitement.
- **La solution.** Créer la fiche Google Business « FiltroPro » : photos de la boutique et des rayons, horaires, lien `wa.me`, lien vers le catalogue public `/c/` quand il sera en ligne (§4.8). Demander un avis 5★ aux 10 meilleurs clients (un message WhatsApp chacun).
- **Pourquoi ça rapporte.** « Filtre à huile près de moi », « pièces auto {ta ville} » : la fiche Maps capte ce trafic **avant même le SEO**. 1-2 nouveaux clients par semaine qui savent où tu es et t'écrivent direct sur WhatsApp. Coût : zéro, pour toujours. Et la fiche + le catalogue se renforcent mutuellement sur Google.
- **Le geste.** Aucun dans l'app — une heure de configuration, puis répondre aux avis.
- **Effort : S** — pas de spec : c'est TOI qui la fais, pas Opus.

### Idées 14-17 · Année 2 et au-delà (résumé — détails et seuils au §5)

- **14 · Abonnement « réappro auto » garages.** Le garage abonné (149 MAD/mois) ne commande plus : TU passes avec ce qu'il faut, calculé sur sa consommation réelle. NE PAS lancer avant ~30 garages actifs et 6 mois d'historique fiable — la rente exige une confiance déjà installée. C'est le premier revenu qui ne dépend pas d'un carton porté.
- **15 · Mode livreur.** Un écran restreint : circuit + quantités + encaissements à noter. Prix d'achat, marges et capital masqués (le mécanisme « œil » existe déjà). Tu embauches sans ouvrir tes chiffres — la condition pour grandir sans perdre le contrôle.
- **16 · 💡 BONUS — Achats groupés confrères.** Ta donnée de réappro te dit QUOI grouper ; 3-4 confrères qui commandent ensemble obtiennent 5-10 % chez le fournisseur. Toi tu organises, donc tu prends la meilleure part — et tu apprends qui sont les confrères sérieux (futurs clients de la marketplace).
- **17 · Marketplace / listings payants.** Quand le catalogue public fait un vrai trafic (≥ 500 visites/mois), les confrères paieront pour y apparaître. Commencer par UN pilote dans UNE ville où tu ne livres pas : aucune cannibalisation, et tu apprends le métier de plateforme sans risquer le tien.

---

# 3. FEUILLE DE ROUTE

## Phase 1 — 0-6 mois : ENCAISSER (trajectoire T1)

**Chantiers (6) :** ① ✅ relances impayés 1-tap (§4.1 — livré 14/07/2026) · ② ✅ prix par segment + limite de crédit + badge (§4.1 — livré) · ③ 🆕 pack vidange filtre + huile (§4.11) · ④ promo stock dormant (§4.2) · ⑤ marge visible (§4.3) · ⑥ bilan hebdo (§4.4) — et en bonus rapide la fiche produit WhatsApp (§4.5).
**Renforts rapides à glisser entre deux chantiers (effort S, gain immédiat) :** registre « j'ai pas » (§4.12) · clients endormis (§4.14) · devis WhatsApp (§4.15) · diffusion arrivages (§4.16) · fiche Google Business (idée 25 — toi, pas Opus).
**Résultat attendu :** impayés divisés par 2, +2-3 points de marge, stock dormant liquidé une première fois, zéro vente à perte. Ordre de grandeur : **+1 500 à 3 000 MAD de bénéfice/mois à volume constant**.
**Signal de passage à la phase 2 :** deux mois de suite avec encaissé/vendu ≥ 85 % ET impayés totaux < 1 mois de bénéfice.

## Phase 2 — 6-24 mois : CROÎTRE (T2 + graine de T3)

**Chantiers (5) :** ① commande WhatsApp → vente préparée + liste de chargement (§4.6) · ② réappro prédictif (§4.7) · ③ catalogue public SEO (§4.8) · ④ fidélité paliers (§4.9) · ⑤ rappel vidange (§4.10).
**Renforts croissance :** kit véhicule (§4.13) · parrainage garages (§4.15) — les deux nourrissent directement le nombre de garages actifs (chiffre n° 5 du tableau de bord).
**Résultat attendu :** 20-40 garages en commande régulière, tournées vendues d'avance, premières demandes entrantes depuis Google. Ordre de grandeur : **CA ×1,5 à ×2**.
**Signal de passage :** ≥ 30 garages actifs/mois ET catalogue ≥ 500 visites/mois.

## Phase 3 — 2-5 ans : L'ÉCHELLE

**Chantiers (4) :** ① abonnement « réappro auto » (idée 14) · ② mode livreur + première embauche (idée 15) · ③ achats groupés confrères (idée 16) · ④ deuxième zone de tournée (ou petit dépôt relais).
**Résultat attendu :** 4 000-10 000 MAD/mois de revenus récurrents d'abonnements + volume doublé grâce au livreur, pendant que toi tu passes aux achats, aux prix et à la donnée.
**Signal de passage :** les abonnements couvrent le salaire du livreur (~3 000-4 000 MAD/mois).

## Phase 4 — 5-10 ans : LA PLATEFORME (T3)

**Chantiers (3) :** ① marketplace pilote dans 1 ville non couverte · ② listings payants / commissions sur mise en relation · ③ licence des données de compatibilité (API ou export payant pour d'autres commerçants).
**Résultat :** FiltroPro n'est plus une boutique avec une app — c'est une **infrastructure** que le marché utilise. Toi tu possèdes les trois choses non copiables : la donnée, la marque, le réseau.

---

# 4. SPÉCIFICATIONS TECHNIQUES POUR OPUS (Claude Code)

> ## §4.0 Rappels permanents — à inclure mentalement dans CHAQUE spec
>
> - **CLI Supabase bloqué** (Smart App Control Windows) : le SQL ci-dessous est écrit dans un fichier `supabase/*.sql` et **collé à la main par l'utilisateur** dans l'éditeur SQL web (https://supabase.com/dashboard/project/wehsvgoolozqzxsgwibb/sql/new). Le SQL doit être **idempotent** (`create table if not exists`, `add column if not exists`, `drop policy if exists`) et se terminer par `notify pgrst, 'reload schema';` (sinon erreur « Could not find the table … in the schema cache »).
> - Les **données** (insert/update/delete, RPC) passent par un script Node `@supabase/supabase-js` avec la clé anon (scripts `_*.mjs` jetables, à supprimer après).
> - Supabase limite à **1000 lignes/requête** → toujours paginer avec `.range()`.
> - La classe CSS `.input` est **`w-full`** : elle écrase `w-28`/`flex-1` dans une rangée flex → pour les formulaires multi-champs, **grille avec libellés** (un `.input` par cellule), jamais de largeur Tailwind sur `.input`.
> - Thème **sombre doré**, bilingue **FR/AR (RTL)** via `useLang()`, devise **MAD**. PWA avec cache : après déploiement, prévenir l'utilisateur de **recharger** l'app.
> - **Ne JAMAIS inventer une référence de pièce.** Exemples autorisés dans le code/tests : OE667/6 (Filtron), HU7032Z (Mann), WL 7510 (WIX), Z555 (Flag).
> - **Commit + push après chaque modification** (`git add` + `git commit` + `git push origin master`, via l'outil Bash à cause des espaces du dossier). Build : `npm run build` avec Node préfixé au PATH ; déploiement `vercel --prod --yes`.
> - Bénéfices : toujours basés sur `sale_items.cout_unitaire` avec fallback `products.prix_achat` (et pour une variante, `equivalences.prix_achat`).

---

## §4.1 Segments clients, limite de crédit, relances (idées 1-2-3) — ✅ LIVRÉ le 14/07/2026

> **Fait** (commit b7ae4b0) : SQL `supabase/clients_segments.sql` appliqué ; `/clients` (type + remise + limite + badge fiabilité basé sur l'âge de la dette en cours) ; accueil (carte « À relancer », WhatsApp 1-tap, masquage 7 jours) ; `/ventes` (remise auto sur chaque ligne, bandeau limite de crédit non bloquant). Le solde client est désormais **calculé en direct** depuis les ventes (commit b8f5240) — ne plus se fier à `clients.solde_du` stocké. La spec d'origine est conservée ci-dessous pour référence.

**Instructions pour Opus — copiable tel quel :**

```
Implémente les segments clients, la limite de crédit et les relances WhatsApp (Bible §4.1).

1) SQL à fournir dans supabase/clients_segments.sql (je le collerai dans l'éditeur web) :
```

```sql
alter table clients add column if not exists type text not null default 'comptoir';      -- 'comptoir' | 'garage' | 'gros'
alter table clients add column if not exists remise_pct numeric not null default 0;      -- remise en %, appliquée à la vente
alter table clients add column if not exists limite_credit numeric not null default 0;   -- 0 = pas de limite
alter table clients add column if not exists derniere_relance date;                      -- masque le client de la liste 7 jours
notify pgrst, 'reload schema';
```

```
2) Page /clients — fiche client : ajouter dans le formulaire (grille avec libellés,
   un .input par cellule — PAS de largeurs Tailwind sur .input) :
   - sélecteur « Type » : Comptoir / Garage / Gros (FR/AR),
   - champ « Remise % » (nombre),
   - champ « Limite crédit (MAD) » (nombre, 0 = illimité).
   Afficher sur la carte client un badge fiabilité calculé :
   délai moyen entre sale.date et le passage à statut 'paye' sur les 6 derniers mois
   (paginer sales avec .range()) → 🟢 < 7 j, 🟠 7-30 j, 🔴 > 30 j.

3) Accueil (/) — carte « À relancer » :
   clients avec solde_du > 0 ET (derniere_relance null OU derniere_relance < aujourd'hui − 7 j),
   triés par ancienneté de la plus vieille vente non soldée (statut != 'paye').
   Chaque ligne : nom, montant dû, âge de la dette, bouton WhatsApp (réutiliser src/lib/whatsapp.ts)
   avec message pré-rempli selon la langue :
   FR : « Salam {nom} 🙏 Petit rappel : il reste {solde} MAD chez FiltroPro. Merci ! »
   AR : équivalent en arabe.
   Après le tap : derniere_relance = date du jour → le client sort de la liste 7 jours.
   Montants masquables par l'œil existant.

4) Page /ventes — à la sélection du client :
   - appliquer remise_pct au prix de chaque ligne (arrondi à l'entier, champ modifiable à la main) ;
   - si limite_credit > 0 ET solde_du + total panier > limite_credit :
     bandeau rouge NON bloquant « ⚠ dépasse sa limite de {dépassement} MAD » ;
   - afficher le badge fiabilité 🟢🟠🔴 à côté du nom du client.

5) La page /rappels existante reste (vue détaillée) ; la carte accueil est le raccourci quotidien.
Contraintes : §4.0 de la Bible. Commit + push.
```

## §4.2 Promo stock dormant (idée 4) — ✅ LIVRÉ le 18/07/2026 (onglet 💤 Dormant dans /reappro)

**Instructions pour Opus — copiable tel quel :**

```
Implémente la détection du stock dormant et la promo 1-tap (Bible §4.2). Pas de SQL.

1) Page /reappro — ajouter un onglet « Dormant » (l'onglet réappro actuel reste) :
   - Charger les sale_items des 90 derniers jours (joindre sales pour la date ;
     paginer avec .range(), limite 1000) → construire le set des product_id
     ET des equivalence_id vendus.
   - Dormant = produit (stock > 0) ou variante (equivalences.stock > 0)
     absent du set ET créé depuis > 60 jours (created_at du produit).
   - Trier par valeur immobilisée décroissante : stock × prix_achat
     (pour une variante : equivalences.stock × equivalences.prix_achat,
     fallback products.prix_achat).
   - Afficher : référence, marque, stock, valeur immobilisée (masquable par l'œil),
     dernière vente (« jamais » ou date).

2) Actions :
   - bouton par ligne « Promo −15 % » → products.prix_promo = round(prix_vente × 0,85) ;
   - bouton global « 📣 Promo WhatsApp » → réutiliser la génération de message promo
     existante de /produits avec la liste des dormants en promo.

3) Ajouter le total « Valeur dormante » en tête d'onglet (masquable),
   et le même chiffre dans /stats.
Contraintes : §4.0. Commit + push.
```

## §4.3 Marge visible à la vente (idée 5) — ✅ LIVRÉ le 18/07/2026

**Instructions pour Opus — copiable tel quel :**

```
Ajoute la pastille de marge sur chaque ligne de vente (Bible §4.3). Pas de SQL.

Page /ventes : sur chaque ligne du panier, un petit <span> rond coloré (aucun texte) :
- coût = equivalences.prix_achat si une variante est choisie, sinon products.prix_achat
  (même logique que le cout_unitaire figé à l'enregistrement) ;
- 🔴 rouge si prix_unitaire < coût (vente à perte) ;
- 🟠 orange si marge < 15 % du prix ;
- 🟢 vert sinon.
Discret : un point de 8 px, pas de libellé, pas de tooltip — seul l'utilisateur
connaît le code. Recalculer à chaque modification du prix ou de la quantité.
Contraintes : §4.0. Commit + push.
```

## §4.4 Bilan hebdo WhatsApp (idée 6) — ✅ LIVRÉ le 18/07/2026 (bouton dans /stats)

**Instructions pour Opus — copiable tel quel :**

```
Ajoute le bilan hebdomadaire en un tap (Bible §4.4). Pas de SQL.

Page /stats — bouton « 📊 Mon bilan de la semaine » :
compose un message texte (FR) et l'ouvre via wa.me (numéro de l'utilisateur,
stocké dans localStorage à la première utilisation, modifiable dans /parametres) :
- bénéfice de la semaine (lundi → aujourd'hui, base cout_unitaire,
  fallback prix_achat — réutiliser les calculs existants de /stats) ;
- encaissé / vendu en % ;
- total impayés + âge de la plus vieille créance ;
- top 3 des produits vendus (quantités) ;
- valeur du stock dormant (calcul §4.2) ;
- comparaison avec la semaine précédente (bénéfice, en % : ▲ / ▼).
Paginer toutes les requêtes (.range()).
Étape 2 (plus tard, ne pas bloquer) : cron Vercel + notification push PWA le vendredi 18h.
Contraintes : §4.0. Commit + push.
```

## §4.5 Fiche produit WhatsApp (idée 13) — ✅ LIVRÉ le 18/07/2026 (bouton vert dans /produits)

**Instructions pour Opus — copiable tel quel :**

```
Ajoute la fiche produit WhatsApp 1-tap (Bible §4.5). Pas de SQL.

Page /produits — sur chaque fiche produit, bouton « 📤 Fiche WhatsApp » :
compose et ouvre un message wa.me (sans destinataire → l'utilisateur choisit) :
- nom FR + référence + marque (ex : « Filtre à huile Filtron OE667/6 ») ;
- dimensions si présentes ;
- « Compatible : » + les 4 premières applications (marque modèle moteur) +
  « … et X autres véhicules » si plus ;
- variantes disponibles (marques des equivalences avec stock > 0, SANS prix) ;
- « 📞 FiltroPro — {téléphone depuis /parametres} ».
Ne JAMAIS inventer une compatibilité : uniquement la table applications.
Contraintes : §4.0. Commit + push.
```

## §4.6 Commande WhatsApp → vente préparée + liste de chargement (idées 7-8) — ✅ LIVRÉ le 18/07/2026 (page /commandes, SQL `idees_bible_2eme_vague.sql`)

**Instructions pour Opus — copiable tel quel :**

```
Implémente le parseur de commandes WhatsApp et la liste de chargement (Bible §4.6).

1) SQL à fournir dans supabase/garages_client.sql :
```

```sql
alter table garages add column if not exists client_id uuid references clients(id);
notify pgrst, 'reload schema';
```

```
2) Nouvelle page /commandes (lien depuis l'accueil et /tournees) :
   - sélecteur du garage (liste garages) ;
   - textarea « Colle le message du garage » ;
   - parseur, ligne par ligne :
     a. normaliser : majuscules, retirer TOUS les espaces (réutiliser la logique
        de recherche insensible aux espaces déjà présente : wl7510 ↔ WL 7510) ;
     b. extraire la quantité : « 2 oe667/6 », « oe667/6 x2 », « oe667/6 ×2 »,
        « oe667/6 *2 » — défaut 1 ;
     c. matcher la référence normalisée contre products.reference
        ET equivalences.reference (normalisées pareil, paginer .range()) ;
        match sur une équivalence → mémoriser equivalence_id + prix de la variante.
   - Rendu : ligne reconnue = verte (réf, désignation, marque, qté, prix) ;
     ambiguë (plusieurs matches) ou inconnue = ROUGE avec mini-recherche manuelle.
     NE JAMAIS choisir à la place de l'utilisateur — jamais de devinette de référence.
   - Bouton « Valider la commande » :
     * si garages.client_id est vide → bouton « Créer le client depuis ce garage »
       (copie nom/téléphone/ville, type 'garage') puis lier ;
     * créer une sale statut 'en_attente' (montant_paye 0) avec les sale_items
       (equivalence_id, cout_unitaire figé, prix = prix variante × (1 − remise client)) ;
     * NE PAS décrémenter le stock à la préparation — le stock se décrémente
       à la livraison (passage en payé/partiel), comme le flux de vente actuel ;
     * passer le garage en statut 'preparee'.

3) Liste de chargement — dans /tournees, bouton « 📦 Chargement du jour » :
   agréger les sale_items des ventes 'en_attente' des clients liés aux garages
   du jour sélectionné (garages.jour) ; afficher « qté × référence (marque) »
   groupé par catégorie, avec cases à cocher (état local, pas de table).
Contraintes : §4.0. Commit + push.
```

## §4.7 Réappro prédictif (idée 9) — ✅ LIVRÉ le 18/07/2026 (onglet 📈 Prédictif dans /reappro)

**Instructions pour Opus — copiable tel quel :**

```
Implémente le réappro prédictif (Bible §4.7). Pas de SQL.

Page /reappro — onglet « Prédictif » (l'onglet stock_min actuel reste) :
- Charger les sale_items des 90 derniers jours (paginer .range()) ;
- par produit ET par variante : vitesse = quantité vendue ÷ 90 (unités/jour) ;
- jours restants = stock ÷ vitesse (∞ si vitesse 0 → exclu de la liste) ;
- suggestion de commande = ceil(vitesse × 30) − stock (couverture 30 jours), min 0 ;
- afficher : référence, marque, stock actuel, « X j restants », suggestion,
  trié par jours restants croissant, filtre rapide « < 15 j » ;
- grouper par fournisseur habituel = dernier fournisseur_id utilisé dans
  les sale_items de ce produit (fallback « — ») ;
- bouton « 📤 Commande WhatsApp » par groupe fournisseur : message listant
  « qté × référence » à envoyer au téléphone du fournisseur.
Contraintes : §4.0. Commit + push.
```

## §4.8 Catalogue public SEO (idée 10) — ✅ LIVRÉ le 18/07/2026 (/c/[réf] + sitemap.xml + robots.txt, hors service worker)

**Instructions pour Opus — copiable tel quel :**

```
Implémente le catalogue public SEO (Bible §4.8). Pas de SQL.

1) Route publique /c/[reference] (App Router, rendu serveur) :
   - generateStaticParams paginé sur products (.range() par 1000) +
     revalidate 86400 (ISR 24 h) ;
   - la référence dans l'URL est encodée (OE667/6 → OE667%2F6) : prévoir
     la normalisation/décodage, et une variante slug sans caractères spéciaux ;
   - contenu : référence + marque + catégorie (FR), photo (FilterImage),
     dimensions, tableau des véhicules compatibles (table applications :
     marque, modèle, moteur, années — paginer), marques équivalentes
     (equivalences.marque + reference) SANS AUCUN PRIX ;
   - disponibilité : « ✅ Disponible » si stock > 0 sinon « Sur commande » —
     JAMAIS le chiffre exact du stock, JAMAIS les prix d'achat/vente ;
   - bouton principal « 💬 Demander le prix sur WhatsApp » → wa.me du commerçant,
     message pré-rempli « Salam, prix et dispo du {référence} ? » ;
   - metadata SEO : title « Filtre {catégorie} {référence} {marque} — compatible
     {1er véhicule} — Maroc | FiltroPro », description avec 3 véhicules,
     openGraph avec l'image.

2) /sitemap.xml généré depuis products (paginer) ; robots.txt autorisant /c/
   et interdisant le reste de l'app.

3) Le service worker (sw.js) NE DOIT PAS intercepter /c/ (pages publiques
   toujours fraîches pour Google et les visiteurs).

4) Lien discret « Catalogue » dans le footer de l'accueil.
Aucune donnée sensible exposée. Contraintes : §4.0. Commit + push.
```

## §4.9 Fidélité paliers garages (idée 11) — ✅ LIVRÉ le 18/07/2026 (suggestions sur les fiches /clients)

**Instructions pour Opus — copiable tel quel :**

```
Implémente les paliers de fidélité trimestriels (Bible §4.9). Pas de SQL.

Page /clients — pour les clients type 'garage' ou 'gros' :
- calculer le CA du trimestre en cours par client (paginer sales .range()) ;
- palier suggéré : ≥ 3000 MAD → 5 % ; ≥ 8000 → 8 % ; ≥ 15000 → 10 % ; sinon 0 ;
- si palier suggéré ≠ remise_pct actuelle : badge « 💡 Suggestion : passer à X % »
  avec bouton 1-tap « Appliquer » (update remise_pct) et bouton « Ignorer » ;
- JAMAIS automatique sans validation : c'est du prix ;
- afficher la progression vers le palier suivant : « encore 900 MAD pour −8 % »
  (aussi utilisable en argument de vente au garage) ;
- bouton « 📤 Annoncer » : WhatsApp au garage « Salam {nom}, tu es passé au
  palier −{X}% chez FiltroPro 🎉 » ou « il te manque {Y} MAD ce trimestre
  pour le palier −{X}% ».
Contraintes : §4.0. Commit + push.
```

## §4.10 💡 Rappel vidange client final (idée 12) — ✅ LIVRÉ le 18/07/2026 (après-vente + carte accueil, SQL `idees_bible_2eme_vague.sql`)

**Instructions pour Opus — copiable tel quel :**

```
Implémente les rappels vidange (Bible §4.10).

1) SQL à fournir dans supabase/rappels_vidange.sql :
```

```sql
create table if not exists rappels_vidange (
  id uuid primary key default gen_random_uuid(),
  created_at timestamptz not null default now(),
  garage_id uuid references garages(id),
  client_id uuid references clients(id),
  vehicule text not null,            -- « Dacia Dokker de Ahmed » (texte libre, 5 secondes)
  date_prevue date not null,         -- défaut : +5 mois
  fait boolean not null default false
);
alter table rappels_vidange enable row level security;
drop policy if exists rappels_all on rappels_vidange;
create policy rappels_all on rappels_vidange for all using (true) with check (true);
notify pgrst, 'reload schema';
```

```
2) Page /ventes — après l'enregistrement d'une vente à un client type 'garage' :
   petit bloc optionnel repliable « 🔔 Rappel vidange » : 1 champ texte
   (« Dacia Dokker de Ahmed ») + date pré-remplie à +5 mois (modifiable).
   Enregistrer → insert rappels_vidange lié au client (et au garage si lié).
   Ignorer = aucun geste, le bloc n'oblige à rien.

3) Accueil — carte « 🔔 Vidanges à rappeler » : rappels non faits avec
   date_prevue ≤ aujourd'hui + 7 j ; chaque ligne : véhicule, garage, bouton
   WhatsApp « Salam, la {vehicule} arrive à sa vidange — je te livre le filtre ? » ;
   après le tap → fait = true (avec petit undo 5 s).
Contraintes : §4.0. Commit + push.
```

## §4.11 Pack vidange — filtre + huile (idée 18) — ✅ LIVRÉ le 18/07/2026

**Instructions pour Opus — copiable tel quel :**

```
Implémente la suggestion « pack vidange » filtre + huile (Bible §4.11). Pas de SQL
(la catégorie 'huile_moteur' existe déjà — commit 94f5d11).

1) Page /ventes — quand une ligne de catégorie 'filtre_huile' est ajoutée au panier
   (scan, recherche ou variante) ET qu'aucune ligne 'huile_moteur' n'est déjà
   dans le panier :
   - afficher SOUS la ligne une rangée discrète refermable « 🛢️ + l'huile ? » :
     les produits categorie 'huile_moteur' avec stock > 0, triés par quantités
     vendues sur 90 jours (paginer sale_items avec .range(), fallback tri par nom),
     6 suggestions max, format « {marque/nom} — {prix} MAD » ;
   - 1 tap sur une suggestion = ajoute la ligne au panier avec la logique
     existante (remise du client appliquée, cout_unitaire figé, pastille de
     marge §4.3 si déjà en place) et referme la rangée ;
   - croix ✕ pour fermer sans ajouter ; ne réapparaît pas dans la même vente ;
   - discret : une seule rangée horizontale scrollable, pas de modal,
     pas de popup — zéro friction si on l'ignore.

2) Fiche produit WhatsApp (§4.5, si déjà implémentée) : pour un filtre à huile,
   ajouter une ligne « 🛢️ Huiles disponibles : {marques en stock} » (sans prix).

3) Ne JAMAIS suggérer une huile hors stock. Aucun mapping viscosité↔véhicule
   inventé : la suggestion est triée par popularité réelle des ventes, le choix
   de la bonne huile reste à l'utilisateur.
Contraintes : §4.0. Commit + push.
```

## §4.12 Registre « j'ai pas » — ventes perdues (idée 19) — ✅ LIVRÉ le 18/07/2026 (SQL : `idees_bible_19_24.sql`)

**Instructions pour Opus — copiable tel quel :**

```
Implémente le registre des ventes perdues (Bible §4.12).

1) SQL à fournir dans supabase/demandes_manquees.sql :
```

```sql
create table if not exists demandes_manquees (
  id uuid primary key default gen_random_uuid(),
  created_at timestamptz not null default now(),
  reference text not null,           -- la référence telle que cherchée (normalisée majuscules)
  note text,                          -- optionnel : « pour Clio 4 », nom du client…
  traite boolean not null default false
);
alter table demandes_manquees enable row level security;
drop policy if exists demandes_all on demandes_manquees;
create policy demandes_all on demandes_manquees for all using (true) with check (true);
notify pgrst, 'reload schema';
```

```
2) Page /recherche — quand la recherche par référence ne donne AUCUN résultat
   (ou en complément des résultats) : bouton « ❌ J'ai pas » qui insère la
   référence tapée (normalisée : majuscules, espaces retirés) dans
   demandes_manquees, avec un mini-champ note optionnel. Toast de confirmation,
   1 tap au total. Marche aussi hors-ligne (file d'attente comme les ventes).

3) Page /reappro — onglet « Demandé » : agréger demandes_manquees non traitées
   par référence (count + date de dernière demande), trié par count décroissant.
   Badge rouge sur l'onglet si une référence atteint 3 demandes sur 30 jours.
   Bouton par ligne « ✔ Traité » (traite = true) et « ➕ Créer le produit »
   (préremplit /produits avec la référence — SANS inventer marque ni prix :
   champs vides à compléter à la main).

4) Accueil — dans les alertes existantes : « {réf} demandé {n}× ce mois »
   quand n ≥ 3.
Contraintes : §4.0. Commit + push.
```

## §4.13 Kit véhicule — vente croisée par compatibilité (idée 20) — ✅ déjà présent dans /ventes (suggestions « même véhicule »)

**Instructions pour Opus — copiable tel quel :**

```
Implémente la suggestion « kit véhicule » à la vente (Bible §4.13). Pas de SQL.

1) Page /ventes — quand une ligne est ajoutée au panier et que son produit a
   des lignes dans applications :
   - prendre les véhicules du produit (applications du product_id, paginer) ;
   - chercher les AUTRES produits (catégorie différente : filtre_air,
     filtre_habitacle, filtre_carburant) partageant au moins un véhicule
     identique (même marque + modele + code_moteur si présent, sinon
     marque + modele + moteur) — requête sur applications, paginer .range() ;
   - ne garder que les produits avec stock > 0 (produit ou une variante) ;
   - afficher une rangée discrète refermable « 🚗 Ce véhicule prend aussi : »
     avec max 3 suggestions « {catégorie} {référence} — {prix} MAD » ;
   - 1 tap = ajoute la ligne (remise client, cout_unitaire figé, logique
     existante) ; ✕ referme ; une seule apparition par vente ;
   - si plusieurs véhicules matchent des kits différents, prendre le premier
     véhicule commun — ne rien afficher en cas d'ambiguïté totale plutôt
     que de suggérer faux. JAMAIS de compatibilité hors table applications.

2) Si le pack vidange (§4.11) est en place : fusionner les deux rangées en une
   seule « Compléter : 🛢️ huile · 🚗 kit véhicule » pour ne pas empiler.
Contraintes : §4.0. Commit + push.
```

## §4.14 Clients endormis (idée 21) — ✅ LIVRÉ le 18/07/2026 (basé sur le rythme d'achat réel de chaque client, mieux que 45 j fixes)

**Instructions pour Opus — copiable tel quel :**

```
Implémente la relance des clients endormis (Bible §4.14).

1) SQL à fournir dans supabase/clients_reveil.sql :
```

```sql
alter table clients add column if not exists derniere_relance_com date;  -- relance commerciale (≠ derniere_relance impayés)
notify pgrst, 'reload schema';
```

```
2) Accueil — carte « 😴 À réveiller » (sous « À relancer ») :
   clients avec ≥ 3 ventes au total ET aucune vente depuis 45 jours
   (paginer sales .range() ; réutiliser le chargement existant de l'accueil)
   ET (derniere_relance_com null OU < aujourd'hui − 30 j).
   Chaque ligne : nom, « dernier achat il y a {n} j », total des 6 derniers mois
   (masquable par l'œil), bouton WhatsApp :
   FR : « Salam {nom} 🙏 Ça fait un moment ! Dis-moi ce qu'il te faut,
   je te le prépare. » — ajouter « 🔥 En ce moment : {produits en prix_promo,
   max 3} » s'il y a des promos actives.
   Après le tap : derniere_relance_com = aujourd'hui → sort de la liste 30 j.
   Trier par total 6 mois décroissant (réveiller les plus gros d'abord).
Contraintes : §4.0. Commit + push.
```

## §4.15 Devis WhatsApp + avoir de parrainage (idées 22 et 24) — ✅ LIVRÉ le 18/07/2026

**Instructions pour Opus — copiable tel quel :**

```
Implémente le devis WhatsApp et l'avoir de parrainage (Bible §4.15).

1) SQL à fournir dans supabase/devis_parrainage.sql :
```

```sql
alter table clients add column if not exists avoir numeric not null default 0;        -- crédit à déduire (MAD)
alter table clients add column if not exists parrain_id uuid references clients(id);  -- qui l'a amené
alter table clients add column if not exists parrain_paye boolean not null default false;
notify pgrst, 'reload schema';
```

```
2) Devis — page /ventes : à côté du bouton de validation, bouton « 📄 Devis » :
   compose un texte WhatsApp depuis le panier SANS créer de vente ni toucher
   au stock :
   « 📄 Devis FiltroPro — {date}
     {qté} × {référence} ({marque}) — {prix} MAD
     …
     Total : {total} MAD
     ✅ Valable 7 jours · 📞 {téléphone /parametres} »
   La remise du client est déjà appliquée aux lignes. Ouvre wa.me du client
   (ou sans destinataire si pas de téléphone). Aucune persistance : simple,
   zéro friction.

3) Parrainage — page /clients : à la création/édition d'un client, sélecteur
   optionnel « Parrainé par » (liste des clients type garage/gros).
   À l'enregistrement d'une VENTE payée/partielle d'un client dont
   parrain_id est renseigné ET parrain_paye = false ET c'est sa 1ère vente :
   avoir du parrain += 100 ; parrain_paye = true ; toast « 🎁 Avoir de
   100 MAD crédité à {parrain} ».

4) Page /ventes — si le client sélectionné a avoir > 0 : bandeau doré
   « 🎁 Avoir : {avoir} MAD — déduire ? » ; 1 tap déduit du total
   (min(avoir, total)), décrémente clients.avoir, trace dans sale.notes
   (« avoir déduit : X MAD »).
Contraintes : §4.0. Commit + push.
```

## §4.16 Diffusion arrivages & promos (idée 23) — ✅ LIVRÉ le 18/07/2026

**Instructions pour Opus — copiable tel quel :**

```
Implémente le message hebdo « Arrivages » (Bible §4.16). Pas de SQL.

Accueil (ou /produits) — bouton « 📣 Arrivages » :
compose un message WhatsApp à partager (statut / liste de diffusion) :
- « 🆕 Arrivé cette semaine : » produits créés depuis 7 jours
  (products.created_at, paginer) — « {référence} {marque} ({catégorie FR}) »,
  SANS prix (le prix se discute), max 10 lignes + « … et X autres » ;
- « 🔥 Promos en cours : » produits avec prix_promo non null —
  « {référence} : {prix_promo} MAD au lieu de {prix_vente} » (ici OUI avec
  prix : c'est le but d'une promo), max 5 lignes ;
- « 🛢️ Huiles dispo : {marques huile_moteur en stock} » ;
- « 📞 FiltroPro — {téléphone} · on livre les garages 🚚 ».
Si aucune section n'a de contenu : bouton grisé « rien de nouveau ».
Ouvre wa.me sans destinataire (l'utilisateur choisit statut ou diffusion).
Version AR du gabarit selon la langue active.
Contraintes : §4.0. Commit + push.
```

---

# 5. MODÈLE ÉCONOMIQUE

## 5.1 Comment tu gagnes aujourd'hui

Marge brute ~40 % sur les pièces (ordre de grandeur : un filtre acheté 18 MAD vendu 30). Ton levier n'est **PAS** le prix de vente — le marché le fixe. Tes trois vrais leviers :
1. **La rotation du capital** : 10 000 MAD qui tournent 12 fois/an à 40 % rapportent plus que 30 000 MAD qui tournent 3 fois.
2. **Le taux d'encaissement** : une vente non encaissée est un prêt gratuit que TU fais.
3. **Le mix** : vendre la variante Mann HU7032Z quand le client veut de la qualité, et surtout **l'huile avec le filtre** (idée 18) — marge absolue supérieure sur la même visite, même client, même geste. Un bidon à 300 MAD rapporte 4 à 6 fois la marge du filtre qu'il accompagne.

## 5.2 Comment tu gagnes demain

- **Phase 1-2 — le commerce optimisé.** La remise par segment est un **outil de volume**, pas un cadeau : −8 % au garage qui te fait 5 000 MAD/mois vaut mieux que plein tarif sur un garage qui va voir ailleurs. La promo dormant sacrifie 15 % d'une marge qui, immobile, en perdait 100 %.
- **Phase 3 — les services.** L'abonnement « réappro auto » est le premier revenu déconnecté du carton porté. Prix de lancement : 149 MAD/mois, pilote gratuit 1 mois sur tes 5 meilleurs garages. La règle absolue : **on ne fait payer que ce dont le client dépend déjà.** D'abord la dépendance (commandes faciles, rappels vidange qui nourrissent son agenda), ensuite l'abonnement. Jamais l'inverse — sinon fuite.
- **Phase 4 — la plateforme.** Listings payants de confrères sur ton catalogue, commissions sur mise en relation, licence de la donnée de compatibilité. Le commerce devient une vitrine de la plateforme, pas l'inverse.

## 5.3 Les seuils chiffrés (à respecter, pas à deviner)

| Seuil constaté | Action à déclencher |
|---|---|
| Impayés > 1 mois de bénéfice | Stop crédit aux nouveaux clients ; relances quotidiennes |
| Encaissé/vendu ≥ 85 % deux mois de suite | Passer à la phase 2 (croissance garages) |
| ≥ 30 garages actifs/mois + 6 mois d'historique | Lancer « réappro auto » 149 MAD/mois (pilote : 5 meilleurs garages, 1 mois gratuit) |
| Abonnements ≥ salaire d'un livreur (3 000-4 000 MAD/mois) | Embaucher, activer le mode livreur |
| Catalogue ≥ 500 visites/mois | Formulaire structuré de demande de prix (lead direct) ; préparer la marketplace |
| ≥ 3 confrères demandent l'app ou tes prix | Pilote marketplace dans UNE ville non couverte |

## 5.4 Pricing par segment (règle simple)

- **Comptoir** : plein tarif. C'est le client qui paye la commodité (tout de suite, devant lui).
- **Garage** : remise au palier de fidélité (0/5/8/10 % — §4.9), crédit sous plafond avec badge.
- **Gros** (confrère, revendeur) : prix négocié au cas par cas, jamais en dessous de coût + 12 %, paiement cash ou plafond strict.

---

# 6. RISQUES & GARDE-FOUS

| Risque | Ce qui se passe si tu l'ignores | Garde-fou concret |
|---|---|---|
| **Référence fausse vendue** | Un moteur endommagé = ta réputation morte dans 3 villes | Règle absolue déjà dans l'app et dans chaque spec : **jamais inventer** ; source = `applications` (données Filtron réelles) ; le parseur de commandes met en ROUGE au lieu de deviner |
| **Impayés qui explosent avec la croissance T2** | Tu grossis ton CA en finançant tes clients — faillite en pleine croissance | Limite de crédit PAR client + badge fiabilité + relances auto ; nouveau garage = plafond bas par défaut (500 MAD) qui monte avec l'historique |
| **Dépendance au fournisseur crédit** | Il change ses conditions, tu n'as pas de plan B | Suivre le ratio capital/crédit dans `/stats` ; objectif écrit : la part capital monte chaque trimestre ; le réappro prédictif dit quoi acheter en capital en priorité (les best-sellers d'abord) |
| **Toi, débordé ou malade** | Tout s'arrête — l'app ne sert à rien si tout est dans ta tête | Tout est dans Supabase, rien dans un cahier ; bilan hebdo écrit ; mode livreur préparé AVANT d'en avoir besoin ; la simplicité 1-geste rend le poste tenable par un remplaçant quelques jours |
| **Concurrent qui copie l'app** | Il a les écrans, pas la substance | L'app est copiable ; **tes données ne le sont pas** : compatibilités, historiques clients, badges de fiabilité, rappels vidange, positions Google. Chaque mois d'usage creuse le fossé. Nourris la donnée. |
| **PWA qui sert une vieille version** | Bugs fantômes, chiffres faux à l'écran | Numéro de version visible dans `/parametres` + bandeau « mise à jour disponible — recharger » ; le catalogue public `/c/` hors du service worker |
| **SEO qui ne décolle pas** | Tu as « perdu » l'effort du catalogue | Le catalogue coûte ~0 à maintenir ; même 50 visites/mois le rentabilisent ; ne JAMAIS dépendre d'un seul canal — tournées + WhatsApp + SEO en parallèle |
| **L'app devient une usine à gaz** | Toi-même tu ne l'utilises plus | La règle des 2 gestes est un critère de REFUS : toute idée qui la viole est redessinée ou jetée, y compris celles de cette Bible |

---

# 7. LE TABLEAU DE BORD — les 5 chiffres du vendredi (pendant 10 ans)

1. **Bénéfice net de la semaine** (jamais le CA — le bénéfice, base `cout_unitaire`). *C'est le moteur.* **Alerte : 2 semaines de baisse consécutives.**
2. **Encaissé ÷ vendu (%).** *C'est le carburant : en dessous, tu finances tes clients à leur place.* **Alerte : < 80 %.**
3. **Impayés : total + âge du plus vieux.** *La dette des autres envers toi.* **Alerte : total > 1 mois de bénéfice, ou une créance > 45 jours.**
4. **Valeur du stock dormant 60 j+ (MAD au prix d'achat).** *Le poids mort.* **Alerte : > 15 % de la valeur totale du stock.**
5. **Garages actifs 30 j (≥ 1 commande).** *L'avenir.* **Alerte : 2 mois sans croissance → ajouter une journée de prospection tournée.**

> Pourquoi ces cinq-là et pas d'autres : 1 = le moteur ; 2-3 = le carburant (trésorerie) ; 4 = le poids mort ; 5 = l'avenir. Le CA, le nombre de références, les visites du site : du détail. Si les 5 chiffres sont bons, tout le reste suit. Le bilan hebdo (§4.4) te les apporte chaque vendredi sans que tu les cherches.

---

# 8. JOURNAL DES LIVRAISONS — tout ce qui est en ligne, daté

> **Règle** : chaque fonction livrée, chaque décision et chaque donnée importée est notée ici (date + où c'est + le geste). La Bible reste la référence unique. Détails techniques : `docs/SESSION_RECAP.md` et `docs/GUIDE.md`.

## 8.1 Juillet → octobre 2026 (rappel)
- **18/07** — Idées 1 à 24 livrées (§4.1 à §4.16).
- **Août** — Vitesse mobile : chargement parallèle (`loadAll`), cache des images, accueil en 1 requête groupée.
- **Oct.** — Notifications push quotidiennes (relances catalogue, impayés, réappro, endormis, bilan du vendredi) · agents prospection / acquisition / pub · routines cloud (prospection lundi, pub jeudi) · pilotage navigateur + WhatsApp Web.
- **29/10** — Catalogue 100 % automatique : `/tarif` (avec prix) et `/catalogue` (sans prix) n'affichent que **stock > 0 et prix > 0**. Feuille d'audit des prix (`docs/prix-catalogue.md`).

## 8.2 Prospection (05-06/11/2026)
- **Stratégie B2B** concertée avec ChatGPT, top 6 : magasins de pièces > garages/vidange > flottes > location > auto-écoles > poids lourds (`docs/prospects/STRATEGIE_B2B.md`).
- **Page `/prospects`** : nombre collecté par jour, fiches dépliables, **note d'intérêt /10** (barème visible), suivi (à contacter → client).
- **Robot OpenStreetMap quotidien** (tâche Windows 9 h 30, ~3 000 entreprises) + **Google Maps** consulté à la main dans Chromium (~50 fiches par séance, jamais de robot furtif). API Google Places prête si l'utilisateur la veut un jour.
- **Prospect ≠ client** : un prospect ne devient client **que lorsqu'il commande** (« A passé commande → créer la vente ») ; onglets Clients « Terrain » / « Venus de la prospection ».
- **Campagne e-mail** rédigée, **en pause** jusqu'au catalogue rempli (`docs/prospects/CAMPAGNE_EMAIL.md`).

## 8.3 Clients (06/11/2026)
- **Localisation exacte du local** (GPS du téléphone, lien Google Maps / position WhatsApp, ou repère sur la carte) + bouton **Y aller** + **Ajouter à la tournée**.
- **Quartier** (suggestions par ville) + **adresse** ; filtres Ville / Quartier. 62 fiches corrigées (quartier séparé de la ville, orthographe des villes harmonisée).

## 8.4 Le nouveau déroulement quotidien (06-07/11/2026) — validé avec l'utilisateur et ChatGPT
- **Accueil = 4 gros boutons** : Réception · Vente · Encaisser · Mon activité.
- **Réception (Marchandise prise)** : choix du fournisseur (dinoun = crédit / filtropro = mon argent) ; **📷 scanner les boîtes** (caméra ouverte, +1 par boîte, compteur en direct) ou taper la réf (Filtron, Mann, Wix, Mahle, Purflux, Flag…) ; par ligne : quantité, **prix d'achat, prix de vente** (marge affichée), marque (« + Autre marque » la crée), code-barres mémorisé → **stock + prix + dette/capital + catalogue** en un enregistrement. Fonctionne **hors connexion**. **Annulation** d'une réception ou d'un paiement par ✕ dans l'historique.
- **Vente** : la **source de chaque ligne est automatique** (fournisseur de la dernière réception du filtre) ; un bon peut mélanger dinoun et filtropro ; 1 tap pour corriger.
- **Camion dinoun clarifié** : « Rembourser {coût} » → « Remboursé » (confirmation), + liste **« Bons à rembourser »** sur la carte dinoun. Le paiement du garage ne touche jamais dinoun.
- **Décisions** : la « source unique par bon » proposée a été **abandonnée** (bons mixtes) ; les « lots FIFO » proposés par ChatGPT ont été **écartés** (trop lourds) ; le camion a été **gardé** (vrai fonctionnement bon par bon).
- **Test complet bout en bout le 07/11** : réception → vente mixte → camion → annulations : OK.

## 8.5 Équivalents de marques (06-07/11/2026) — sources officielles uniquement
- Pour les **120 réfs Filtron** de la feuille de prix : **Mann** (avec code-barres EAN des boîtes) et **Wix** via leurs catalogues officiels ; **Mahle (255 réfs) et Purflux (166 réfs)** via le catalogue **filtron.eu** (recherche « référence correspondante »).
- Effet : taper ou scanner une réf de ces marques retrouve le filtre et règle la marque. Mahle/Wix/Purflux : le code-barres est retenu au premier scan.

## 8.6 Technique & fiabilité (06-07/11/2026)
- **Scanner** refait : détecteur natif du téléphone (net, léger), lampe, zoom.
- **Audit** : 85 erreurs de code → 0 ; bug du **circuit des tournées** (distances NaN) corrigé ; **faille Next.js** corrigée ; pages Commandes/Étiquettes 15 s → 2 s.
- **Mises à jour de l'app visibles immédiatement** (fini les 2-3 rechargements).

## 8.7 Données — remise à zéro avant le vrai démarrage (06-07/11/2026)
- Les anciennes données étaient des **essais** : 4 réceptions supprimées, **stock et prix remis à 0** partout (sauvegardes dans `backups/`, hors GitHub).
- On garde : **dinoun = dette de départ 50 000**, **filtropro = 0**, 73 clients. Tout est désormais ressaisi par « Marchandise prise ».

## 8.8 Prospection hebdomadaire — routine cloud (09/11/2026 → 30/11/2026)
- **Larache** (09/11) : 10 prospects B2B réels sourcés (`docs/prospects/larache.md`), surtout des revendeurs de pièces auto, 8 avec téléphone confirmé (2 mobiles 06 → WhatsApp probable). Aucun garage de réparation générale ni centre de vidange/lavage dédié trouvé avec coordonnées fiables cette fois — telecontact.ma/annuaire-gratuit.ma/dnb.com inaccessibles en WebFetch direct dans l'environnement cloud (contournés via extraits WebSearch, toujours sourcés).
- **Ouazzane** (30/11) : seulement 6 prospects (`docs/prospects/ouazzane.md`), 1 avec téléphone confirmé — **Ouezzane Auto Distribution** (06 61 20 49 25, garage multiservice, route de Chefchaouen, sourcé eurorepar.ma + Facebook). Les 5 autres restent « à vérifier » (nom et/ou téléphone manquants) : ville très peu référencée en ligne (aucune fiche nommée sur telecontact.ma/annuaire-gratuit.ma pour garages/mécanique/pneus/lavage à Ouazzane). WebFetch bloqué (DNS refusé) sur tous les domaines externes testés cette session (telecontact.ma, Facebook, ioverlander.com, et même notre propre site) — travaillé uniquement via les résumés WebSearch, jamais en ouvrant les pages directement.
- **Fnideq** (21/12) : seulement 2 prospects (`docs/prospects/fnideq.md`), 1 avec téléphone confirmé — **Garage Imad** (06 71 54 37 71, pneumatiques, sourcé annuaire-gratuit.ma). Le 2ᵉ (Complexe de Services Rifienne, station-service, telecontact.ma) n'a ni téléphone ni adresse confirmés. Petite ville frontalière très peu référencée en ligne ; WebFetch bloqué (DNS refusé) sur telecontact.ma/annuaire-gratuit.ma/bizniz.ma/maps.me/tangermed.ma — plusieurs adresses réelles repérées (av. Mohamed V, hay Bab Sebta, hay Moulay Rachid, Zone Franche Oued Negro/ZAEF) mais sans nom d'enseigne rattaché, donc listées en « pistes terrain à vérifier » plutôt qu'inventées. Piste à fort potentiel : zone franche ZAEF (secteur « pièces de rechange et lubrifiants », ~60 entreprises) — contacter Tanger Med/Medhub pour la liste.
- **Prochaine ville** (ordre Nord → loin) : Al Hoceïma.

## 8.9 Pub réseaux hebdomadaire — routine cloud (12/11/2026)
- Kit publicitaire créé pour **OE688/1** (filtre à huile Filtron, Ford Focus III / Fiesta VI-VII 1.5 TDCi) — 5ᵉ produit traité après oe667-3, oe688-3, ap071-7, golf-7-4-filtres. Référence, équivalences (Mann HU 7017 z, Wix WL7489, Mahle OX 1099/OX 422/OX 422 D, Purflux L508) et prix (achat 20 MAD / vente 34 MAD) sourcés dans `supabase/new_refs.sql`, `supabase/compat_new.sql`, `supabase/equivalents_mann_wix.sql`, `supabase/equivalents_mahle_purflux.sql` — aucune invention.
- Fichiers : `docs/pub/oe688-1.md` (angle, scénario vidéo 9:16 FR+darija, variantes TikTok/Story, post FR+darija, hashtags, plan de publication) + `docs/pub/oe688-1-affiche.html` (affiche 9:16 autonome, charte FiltroPro).
- Reste à faire côté utilisateur : filmer les plans, monter dans CapCut, exporter l'affiche en image, publier jeudi/vendredi/samedi.

## 8.10 Sécurité de la base (12/11/2026)
- **Constat** : la base était ouverte à tous (règles « tout autoriser » + clé publique visible dans l'appli). N'importe qui pouvait lire, modifier ou effacer clients (73), ventes, prospects, fournisseurs ; les **prix d'achat** étaient lisibles, y compris via la page publique `/c/…` ; les photos pouvaient être remplacées par n'importe qui.
- **Livré (en ligne)** :
  - **connexion obligatoire** pour les pages de gestion (`src/components/AuthGate.tsx`), qui s'active **toute seule** dès que `supabase/securite.sql` est lancé (avant : bandeau orange, rien ne bloque) ;
  - **hors-ligne** conservé : une session déjà ouverte sur le téléphone reste utilisable sans réseau ;
  - rubrique **Compte** dans Paramètres (qui est connecté, « Se déconnecter ») ;
  - page publique `/c/…` : plus aucun prix d'achat dans les données de la page ;
  - côté serveur (cron des relances, `/c/`, sitemap) : clé **service** `SUPABASE_SERVICE_ROLE_KEY` si définie dans Vercel ;
  - scripts : connexion commune `scripts/cle_supabase.mjs` (clé service lue dans `.env.local`).
- **✅ Activé le 12/11/2026** :
  - compte `ventehim@gmail.com` (déjà présent dans Supabase Auth), inscriptions fermées, `securite.sql` exécuté ;
  - **vérifié** avec la clé publique : clients, ventes, prospects, fournisseurs, garages, avances, réceptions, abonnements push, rappels, prix d'achat, écriture et fonction de stock sont tous **refusés** ;
  - le catalogue public, le tarif (8 articles) et la page `/c/…` marchent ;
  - l'appli en ligne affiche l'écran de connexion.
- **Reste à faire par l'utilisateur** : se connecter sur le PC et le téléphone ; ajouter la clé service dans Vercel (notifications de 8 h) et dans `.env.local` (robot de 9 h 30). Mode d'emploi : **GUIDE §9**. Urgence : `supabase/securite_annuler.sql`.
- **Règles posées par le SQL** :
  - seuls les emails de `utilisateurs_autorises` accèdent aux données (fonction `est_autorise()`) ;
  - le public ne lit que le catalogue : produits, variantes et applications, **sans prix d'achat** ;
  - photos : lecture publique, envoi réservé à l'équipe ;
  - vues et fonctions de stock protégées ; les futures tables ne sont plus ouvertes au public par défaut.

## 8.11 Recherche par VIN — analyse partslink24 (12/11/2026)
- **Analyse** : `docs/VIN_ANALYSE.md` (recherches + base réelle + avis ChatGPT « Architecture VIN FiltroPro »). partslink24 trouve le moteur exact grâce aux **données de fabrication des constructeurs** (sous licence) : un VIN européen seul **ne contient pas** le code moteur.
- **Notre atout** : 114 373 applications Filtron, **91 % avec code moteur** → une fois le code moteur connu, le filtre exact est déjà en base.
- **Plan retenu (à valider)** : mémoire des VIN confirmés → identification locale (marque + carte grise + base) → service payant seulement si besoin (Vincario à tester sur 30 vrais VIN marocains, 20 essais gratuits) → filtres ; pastilles de confiance 🟢🟠🔴 ; **recherche par code moteur** ; l'année du 10ᵉ caractère devient une indication, plus un filtre obligatoire. Étape 1 gratuite.
- **Défauts repérés dans la recherche VIN actuelle** : année imposée (fausse pour beaucoup de marques européennes), tableau des constructeurs avec erreurs probables (TMA, WFO, MAT) et codes récents manquants (VR3…), pas de contrôle de saisie.

## 8.12 Recherche par VIN — étape 1 livrée (12/11/2026)
- **Choix de la marque avant le VIN** (idée partslink24, demandée par l'utilisateur) : rangée de boutons Dacia, Renault, Peugeot, Citroën, Hyundai, Kia, VW, Toyota + « Autres marques ». Facultatif : la marque du VIN reste détectée toute seule (« Auto »), le choix manuel sert si le VIN est inconnu ou pour réduire un code moteur partagé (K9K).
- **Recherche → Recherche rapide → « VIN ou code moteur »** : le code moteur (lu sur le moteur) donne les voitures et leurs filtres exacts, regroupés par voiture. Si la variante n'est pas dans les données Filtron, le moteur de base est proposé avec un avertissement 🟠.
- **VIN** : constructeur reconnu (tableau **vérifié** : 9 erreurs corrigées, dont TMA = Hyundai et pas Skoda, MAT = Tata et pas Opel) ; pastilles 🟢 VIN déjà confirmé / 🟠 même famille / 🔴 inconnu ; bouton **« C'est cette voiture »** qui retient le VIN pour la prochaine fois (table `vin_connus`).
- **Onglet « Par véhicule »** : l'année lue dans le VIN n'est plus imposée (elle cachait parfois la bonne voiture).
- Testé : 22 tests des fonctions VIN OK ; « H4D » chez Dacia → 18 voitures avec leurs filtres ; « DV6FC » chez Peugeot → 17 voitures. Contrôle qualité à 0 erreur, compilation OK.
- **`supabase/vin_connus.sql` collé le 12/11** (vérifié : table protégée, mémoire et famille OK). **Reste** : l'étape 2 (30 vrais VIN marocains à tester).

## 8.13 Catalogue par marque (13/11/2026)
- **Recherche → onglet « Par marque »** (demandé par l'utilisateur, idée partslink24) : on choisit la **marque** (Dacia, Renault, Peugeot… + autres), puis le **modèle** (avec sa période, ex. « Logan II / MCV II · 13- », champ pour chercher un modèle), puis le **moteur** (motorisation, code moteur, puissance, années, nombre de filtres et combien en stock). Un clic sur le moteur affiche ses **filtres exacts** avec photo, prix et stock.
- **Nos données seulement** : les 114 000 applications Filtron (table `applications`). Aucun schéma, aucune image ni donnée de partslink24 ou partsouq.
- Les sous-marques (ex. « VW MARINE », « TOYOTA INDUSTRIAL EQUIPMENT ») sont rangées à part, sous la marque principale.
- Code : `src/components/CatalogueMarques.tsx` ; l'affichage « voiture + filtres » est maintenant partagé avec le bloc VIN (`src/lib/voitures.ts`, `src/components/VoitureCarte.tsx`). Lien direct : `/recherche?tab=marques`.
- Testé sur les vraies données : Mercedes (14 472 lignes, 141 modèles) se charge en environ 2 secondes ; Logan II → 13 moteurs avec leurs filtres. Contrôle qualité à 0 erreur, compilation OK. Correction au passage : une année de fin vide s'affiche « … » (encore fabriquée).

- **Moteurs rangés par type** (demande de l'utilisateur, 13/11) : cylindrée + famille du code moteur (ex. « Moteur 1.2 · D4F »), et dans un même type, de la plus ancienne version à la plus récente (`rangerParType` dans `src/lib/voitures.ts`).
- **Filtres à carburant manquants** : vérifié sur les données. (1) Chez les essence, c'est souvent normal (filtre dans le réservoir). (2) Le robot `scrape_filtron.mjs` gardait **250 voitures maximum par filtre** : 138 filtres, parmi les plus courants (OP626, PP861/3…), sont incomplets. (3) Certaines voitures ont un filtre absent de nos références (ex. Sandero II 1.5 dCi K9K 872). La carte affiche maintenant une indication quand il n'y a pas de filtre à carburant. **Reste** : compléter les 138 filtres ; l'ancienne adresse du catalogue Filtron (`catalogue-frame?action=showFilter`) répond 404 depuis la refonte de leur site, il faut d'abord trouver la nouvelle.

- **Applications complétées (13/11)** : nouveau robot `scripts/completer_filtron.mjs`, qui lit la page produit publique du nouveau site Filtron (`…/product.html/pp987/2_filtron.html`, liste complète). Chaque voiture du site est rattachée à celle qui existe déjà en base (mêmes marque, modèle, moteur sans parenthèses, code moteur, date), sinon une ligne nouvelle au format ancien. Essai à blanc d'abord, puis `--ecrire` : **+50 592 lignes pour les 138 filtres coupés** (114 373 → 164 965), 0 erreur, 1 page absente (OT740/5). Les voitures nouvelles sont surtout des engins de chantier, des chariots élévateurs, des hybrides récents et des modèles anciens (vérifié : pas de doublon de voiture de tourisme).
- **Vraie cause des filtres à carburant manquants sur les diesel** : la règle `unique (product_id, marque, modele, moteur)` de la table. Un filtre ne pouvait être lié qu'à UNE version de « Duster I 1.5 dCi (HS) » (K9K 856) ; les versions K9K 896, 796, 894 et 898 et la Sandero II K9K 872 restaient sans filtre à carburant. **À faire** : coller `supabase/applications_par_code_moteur.sql` (règle élargie au code moteur et à la date, rien n'est supprimé), puis lancer `node scripts/completer_filtron.mjs --tout --par-code --ecrire` (≈ 1 h 30). Simulation faite : ces versions Duster et la Sandero II récupèrent PP987/2, PE815/7, PP988/3 et OP643/5.

- **Fait le 13-14/11 : une ligne par version de moteur.** L'utilisateur a collé `supabase/applications_par_code_moteur.sql` (règle `applications_version_unique` vérifiée), puis `completer_filtron.mjs --tout --par-code --ecrire` sur les 3 183 références de filtres : **+54 000 lignes environ (164 965 → 218 956)**, 0 erreur, 38 références sans page chez Filtron. Filtron a bloqué l'adresse pendant environ 1 h après 180 pages à 1,5 s d'écart : le robot attend maintenant 4 s et se met en pause tout seul (3 échecs → 10 min ; 3 pauses → arrêt avec `--depuis`).
- **Résultat (versions diesel sans filtre à carburant)** : Dacia 5/32 → **0/37** ; Renault 29/265 → 16/317 ; Peugeot 8/259 → 7/277 ; Hyundai 9/79 → 7/85. Duster I 1.5 dCi : les 5 versions (K9K 856, 896, 796, 898/884, 894) ont maintenant huile, air, habitacle et carburant.

## 8.14 Sauvegarde de la base, pour toujours (14/11/2026)
- **Question de l'utilisateur** : garder les informations de Filtron et des autres marques même si Filtron change de site ou bloque. **Réponse** : elles sont déjà dans notre base Supabase (218 956 applications, 23 876 équivalences Mann/Wix/Mahle/Purflux…). Le catalogue lit notre base, pas le site Filtron : un changement chez Filtron n'efface rien.
- **Deuxième copie sur le PC** : `scripts/sauvegarde.mjs` copie **toutes** les tables (trouvées automatiquement, une nouvelle table est incluse sans rien changer) dans `backups/AAAA-MM-JJ/` (fichiers `.json.gz` + `manifeste.json`). Chaque fichier est relu et compté : si le nombre de lignes ne correspond pas, la sauvegarde le signale. Environ 19 Mo et 45 secondes. On garde les 14 dernières + la première de chaque mois, pour toujours. Dossier hors GitHub (prix d'achat, clients).
- **Automatique** : tâche Windows **« FiltroPro-Sauvegarde »** chaque jour à 13 h (ou dès que le PC s'allume si elle a été manquée), cachée, sans fenêtre (`scripts/sauvegarde_quotidienne.cmd`, journal `backups/journal.log`). Première sauvegarde le 14/11 : 18 tables, 0 erreur.
- **Remettre les données** : `scripts/restaurer.mjs` compare une sauvegarde avec la base (rien n'est écrit par défaut), puis `--ecrire` remet les lignes **manquantes** d'une table ou de toutes (`tout`). Ne supprime jamais rien. Testé le 14/11 : 0 ligne manquante.
- **Copie dans Google Drive (fait le 14/11)** : l'utilisateur a installé Google Drive pour ordinateur (aucun dossier du PC synchronisé, surtout pas Downloads qui contient la clé secrète). `.env.local` contient `SAUVEGARDE_COPIE=G:Mon DriveFiltroPro-sauvegardes` : chaque sauvegarde y est copiée, avec les nouvelles photos. Vérifié par l'utilisateur sur son téléphone.
- **Photos des filtres (fait le 14/11)** : elles venaient toutes du serveur d'images MANN+HUMMEL (Scene7). `scripts/copier_photos.mjs` (3 téléchargements à la fois, reprend où il s'est arrêté) garde chaque photo dans Supabase Storage `produits/copie/<NOM>.jpg` et sur le PC `backups/photos/` (+ `index.json`). L'app (`src/components/FilterImage.tsx`, catalogue PDF de `/catalogues`, nom calculé par `src/lib/photoCopie.ts`) affiche notre copie **en dernier essai**, seulement si Scene7 ne répond plus : le serveur MANN+HUMMEL reste utilisé en temps normal (aucun coût chez Supabase).
- **Copie des photos terminée (14/11, 20 h 46)** : 3 223 références → **2 616 photos copiées**, **607 sans photo** (Scene7 répond 403 : il n'en a pas), **0 erreur**. Relancer `node scripts/copier_photos.mjs` répond « 0 références à copier ». Les 2 616 photos sont aussi dans Google Drive (`G:\Mon Drive\FiltroPro-sauvegardes\photos`, avec `index.json`).

## 8.15 Nouvelle marque : Mecafilter (14/11/2026)
- **Demande de l'utilisateur** : « ajoute la marque Meca Filter ».
- **Marque ajoutée** dans les listes de l'app : Réception, Vente, Produits (`src/lib/brands.ts`), Recherche (`src/app/recherche/page.tsx`), Stock (`src/app/stock/page.tsx`). On peut donc enregistrer une boîte Mecafilter avec son prix et son stock propres, comme Mann ou Purflux.
- **Équivalents officiels importés** (source : catalogue filtron.eu, recherche « référence correspondante », même méthode que Mahle/Purflux) : **122 variantes Mecafilter** pour **95 des 120 réfs Filtron** de la feuille de prix (`supabase/equivalents_mecafilter.sql`, idempotent ; écrites par script, vérifiées : 122 en base, 0 doublon). Prix vides et stock 0 : le prix se met à la première réception. Exemple : OE648/8 = Mecafilter ELH 4399. Taper ou scanner une réf Mecafilter retrouve donc le filtre Filtron.
- **Familles Mecafilter** : ELH (huile), ELG (gazole/essence), ELP (air), ELR (habitacle), plus quelques ELE, ELD, ELAA, ELCA. Au total, le catalogue Filtron donne 2 009 correspondances Mecafilter ↔ 1 646 réfs Filtron ; seules celles des réfs vendues ont été importées (pour garder Vente/Réception légères : 834 variantes de marque chargées).
- **Sans équivalent Mecafilter chez Filtron** (25) : AP082, AP098, AP098/3, AP144/8, AP188/2, K1014A, K1243, K1285, K1295, K1325, OP526/2, OP526/3, OP538, OP540/2, OP540/4, OP540/5, OP580, OP580/1, OP580/3, OP580/4, OP617/1, OP617/3, PP839/2, PP839/3, PP976. Aucune réf inventée : si une boîte Mecafilter arrive pour l'un d'eux, « + Autre marque » à la réception.

## 8.16 Prévenir les clients la veille d'une tournée (14/11/2026)
- **Demande de l'utilisateur** : la veille des tournées, un message aux clients de la ville ou des villes choisies pour qu'ils envoient leur commande.
- **Où** : `/tournees` → bloc « Prévenir les clients » (`src/components/TourneesPrevues.tsx`) : jour + villes (tirées des fiches clients, avec le nombre) + message modifiable → « Programmer ». Liste des tournées à venir (« x/y prévenus », supprimer).
- **La veille** : la notification de 9 h (cron `/api/cron/relances`, heure du Maroc) dit « 🚚 Tournée demain : Tanger… préviens tes N clients » ; un bouton apparaît aussi sur l'accueil. Les deux ouvrent `/tournees/prevenir?id=…` : un bouton « Envoyer » par client → WhatsApp s'ouvre avec le message prêt, le client est coché « Prévenu ».
- **Message par défaut** (darija) : salutation avec le nom, « غدا الثلاثاء إن شاء الله غادي نكونو ف Tanger », demande d'envoyer la commande aujourd'hui, lien `/tarif` (prix du jour), numéro. {nom}, {ville}, {jour} remplis pour chaque client (`src/lib/tourneesPrevues.ts`).
- **Décision** : pas d'envoi automatique en masse (risque de bannissement WhatsApp, et l'API WhatsApp Business est payante). Un tap par client.
- **Base** : nouvelle table `tournees_prevues` (date, villes, message, clients prévenus), protégée par la règle `equipe` : `supabase/tournees_prevues.sql` (contenu repris dans `supabase/catalogues_huile_tournees.sql`, à coller une seule fois). Le message contient `{lien}` : le lien du catalogue de prix du type de chaque client (§8.18).

## 8.17 Kit de filtres par voiture (14/11/2026)
- **Idée** venue d'Oscaro (analyse avec ChatGPT le 14/11 : « kit de filtres par véhicule » classé n° 1 pour un grossiste). Les données d'Oscaro viennent de TecDoc et ne doivent pas être copiées : on a repris l'idée seulement, avec nos données Filtron.
- **Où** : chaque voiture de `/recherche` (bloc VIN et onglet « Par marque », `src/components/VoitureCarte.tsx`) a une barre « Kit N filtres · total » : un filtre par type (huile, air, habitacle, carburant), celui en stock d'abord (`kitDeVoiture`, `src/lib/voitures.ts`).
- **« 🧾 Vendre ce kit »** ouvre une vente pré-remplie (`/ventes?kit=id,id,id*2`, l'étoile = quantité pour les bidons d'huile) ; **« WhatsApp »** envoie la liste avec les prix (choix du contact dans WhatsApp).

## 8.18 Quatre catalogues de prix (14/11/2026)
- **Demande de l'utilisateur** : mêmes articles, prix différents pour 1) garages et stations, 2) particuliers, 3) location de voitures, 4) magasins de pièces. **Décision** : un seul prix tapé (le prix garage), les autres calculés : particulier **+30 %**, location **+15 %**, magasin **−5 %**, arrondis au dirham. Un article peut avoir son propre prix (fiche produit → « Prix par catalogue », vide = calculé).
- **Liens** (Paramètres → « Mes 4 catalogues de prix », copier / WhatsApp / voir) : `/tarif?k=garages2026` (inchangé), `?k=particuliers-r7k2`, `?k=location-m4x8`, `?k=magasins-p9d3`. Le titre et le message de commande disent quel catalogue c'est. Logique : `src/lib/prixCatalogues.ts`, liste : `loadCatalogueItems(type)` dans `src/lib/catalogue.ts`.
- **Vente** : le prix proposé suit le **type du client** (fiche client : Garage / station, Particulier, Location de voitures, Magasin de pièces ; anciens types : Comptoir = prix garage, Gros = prix magasin), puis sa remise %. Changer de client recalcule les prix du panier. Pastille « Prix Particuliers » à côté du client.
- **Messages automatiques** : relance catalogue et message de la veille de tournée envoient le lien du catalogue **du type du client**.
- **Base** (`supabase/catalogues_huile_tournees.sql`) : table `reglages` (pourcentages, lisibles par les pages de prix publiques), colonnes `prix_particulier`, `prix_location`, `prix_magasin` sur `products` et `equivalences` (lisibles par le public, comme `prix_vente`). Tant que le SQL n'est pas collé : pourcentages de départ, pas de prix corrigé (rien ne casse).
- **Attention** : les 62 clients « Comptoir » gardent le prix garage. Pour qu'un client ait les prix particuliers, changer son type dans sa fiche.

## 8.20 Lenteur « Par marque » corrigée (14/11/2026)
- **Symptôme** (capture de l'utilisateur) : connecté, « Par marque » → Dacia : très lent puis « Impossible de charger les modèles ». Sans connexion, la même requête prend moins de 1,5 s.
- **Cause** : la règle de sécurité `equipe` appelait `est_autorise()` pour **chaque ligne** lue ; avec 218 956 lignes dans `applications` (doublées le 14/11), la requête dépassait le temps permis par Supabase.
- **Correction** : `supabase/rls_rapide.sql` (collé par l'utilisateur, « succès ») : `(select public.est_autorise())` = une seule vérification par requête, sur toutes les tables ; + index `applications (marque, modele)` et `(product_id)`. Vérifié : le public reste refusé sur clients, prix d'achat et tournées (42501), la clé serveur lit les 73 clients.
- **À retenir** : toute nouvelle table doit utiliser `using ((select public.est_autorise()))`, pas `using (public.est_autorise())`.

## 8.19 Huile moteur par voiture (14/11/2026)
- **Demande de l'utilisateur** : « l'huile par voiture », en s'inspirant de Liqui Moly ou Castrol. **Source** : le guide des huiles Liqui Moly (données Olyslager), consulté le 14/11 pour **59 moteurs** courants au Maroc : Dacia/Renault (K9K sans FAP, avec FAP, Blue dCi ; K7J, K7M, K4M, D4F, H4B, B4D, H5H, D7F, K4J, F9Q, F8Q), Peugeot/Citroën (DV4, DV6TED4, DV6ATED4, DV6TED4B, DV5RD, DV6FD, EB2FA, ET3J4, TU5JP4, TU1K, EC5, EP6FDT, DW10TD, XUD9A), Fiat, Hyundai (D4FA, G4EH, G4LA), VW (ARL, BRU/BXF, CAYB, CBAA/CFFA, ANX), Mercedes (OM646, OM601), Toyota (Hilux 2L, 2KD, 1KD, 2GD, 1GD ; Yaris 1SZ-FE), Mitsubishi L200 (4D56 ancien / DI-D), Isuzu, Ford, Opel, Suzuki. Pour chacun : **viscosités acceptées** (ordre du guide) et **quantité** (remplissage d'entretien, avec filtre). Pas de norme constructeur (le guide ne la donne pas en clair) : jamais inventée.
- **Rattachement** aux voitures Filtron par le **code moteur** (`src/lib/huiles.ts`) : code identique d'abord, puis code Filtron plus précis (« K9K608 » → K9K ; pour 3 signes il faut un chiffre après, donc « D4FB » Hyundai ≠ « D4F » Renault). Testé sur 280 versions : 87 avec huile, aucune fausse correspondance vue. Quand l'huile change selon le FAP, le vendeur choisit (choix automatique si le nom dit « FAP », « DPF », « Blue » ou « DI-D »).
- **Affichage** (fiche voiture de `/recherche`) : « Huile moteur (guide Liqui Moly, moteur K9K) : viscosités possibles · litres » + les bidons **en stock** de ces viscosités (lus dans le nom : « MOTUL 5W30 5L »). Le **kit** ajoute l'huile choisie : 1 × 5 L, + des 1 L de la même huile au-delà de 5 L (`bidonsPourVidange`).
- **Base** : table `huiles_moteurs` (code, variante, viscosités, litres min/max, voiture consultée, source), remplie par le même SQL (section D, recollable). Ajouter un moteur = une ligne de plus dans ce SQL.
- **SQL collé le 14/11** (`catalogues_huile_tournees.sql`, « success ») et vérifié : 3 tables, 59 lignes d'huile, pourcentages lisibles par les pages publiques, tournées fermées au public. Page Particuliers en ligne : OE688/3 = 43 MAD (prix garage 33).
- **Golf VII et VIII ajoutées le 15/11** (demande de l'utilisateur : « pour la Golf 8 je trouve pas les huiles ») : 89 versions lues dans le guide, 102 codes moteur (1.0/1.2/1.4/1.5 TSI, 1.6/2.0 TDI, GTI, R…), écrits directement dans la base (161 lignes en tout). Quand un même code a des huiles différentes selon la voiture (ex. DPCA sur Golf VII et VIII), on garde seulement les viscosités valables pour les deux (ici 0W-20) et la plage de litres. CRVC laissé de côté (pas d'huile commune). Mêmes codes que Skoda Octavia, Seat Leon, Audi A3 : couverts aussi. Golf VII/VIII : 48 versions sur 64 ont leur huile (manquent surtout hybrides et TGI).
- **Moteur pas encore relevé** : la fiche voiture affiche « pas encore relevée » + un lien vers le guide Liqui Moly (jamais d'huile devinée).
- **Le Sprinter OM651 (11,5 L) n'a pas été mis** : même code que la Classe C OM651, la quantité aurait été fausse pour elle.

## 8.21 Huile moteur : tous les modèles courants au Maroc (15/11/2026)
- **Demande de l'utilisateur** : « oui fais-le sans rien oublier » (l'huile pour tous les modèles courants, pas seulement Dacia et Golf).
- **Relevé** : guide des huiles Liqui Moly, **29 marques** (Dacia, Renault, Peugeot, Citroën, Fiat, VW, Skoda, Seat, Audi, Hyundai, Kia, Toyota, Mercedes, BMW, Ford, Opel, Nissan, Mitsubishi, Suzuki, Honda, Mazda, Isuzu, Land Rover, Jeep, MG, Chery, Chevrolet, SsangYong, Volvo), leurs modèles vendus au Maroc, voitures **et** utilitaires, essence et diesel, depuis 1995 : **6 715 versions lues** (une par moteur distinct). Résultat : **2 665 lignes ajoutées**, la table `huiles_moteurs` passe de 161 à **2 826 lignes (2 726 codes moteur)**. Les 161 lignes vérifiées avant n'ont pas été remplacées.
- **Contrôles faits avant l'envoi** :
  - quantité : pour 25 versions, la « capacité du filtre » (0,25 L) avait été prise au lieu de celle du moteur → relues (ex. Peugeot 2.0 HDi DW10CTED4 : 5 à 5,5 L selon la jauge) ; la règle exclut maintenant la capacité du filtre ;
  - faux codes écartés : « 16V », « 24V », « SOHC », noms de famille (XUD, Duratec, CVVT, TGDI, MZR, BETA…) ; « 2E » écarté (moteur VW et moteur Toyota différents) ;
  - **même code, marques différentes** : « F4A » = Ford Fiesta 1.4 **et** moteur de camion Iveco, « D13A » = Suzuki Swift **et** camion Volvo. Nouvelle colonne **`marques`** (`supabase/huiles_marques.sql`, exécutée le 15/11 dans l'éditeur Supabase, « Success ») : l'huile ne s'affiche que pour une voiture de la **même famille de marques** (VW/Skoda/Seat/Audi ; Renault/Dacia/Nissan ; Peugeot/Citroën/DS ; Hyundai/Kia ; Ford/Mazda/Volvo ; Opel/Chevrolet ; sinon la marque seule). Les 161 anciennes lignes ont reçu leurs marques aussi ;
  - **huiles différentes selon la version** (95 codes) : au lieu de les laisser de côté, jusqu'à 3 « versions » au choix, nommées par modèle et années (ex. Fiat 0.9 TwinAir 312A2000 : « 500, Panda Euro 5 » → 5W-40 ; « Euro 6 » → 0W-30 ; Hyundai D4EA : « Santa Fe » / « Sportage, i30, Tucson… »). L'appli choisit toute seule si le modèle de la voiture est dans le nom de la version, sinon le vendeur touche la bonne ;
  - quantité qui change beaucoup selon la voiture (29 lignes) : remarque « vérifier sur la jauge », et le kit part de la quantité la plus petite.
- **Rattachement amélioré** (`src/lib/huiles.ts`) : avec la marque vérifiée, un code court du guide se relie aux codes Filtron plus longs (« B47 » BMW → « B47D20B », « M57 » → « M 57 D 30 ») ; un code Filtron plus court que ceux du guide (« D4204T » → T11, T14…) n'est relié que si toutes ces versions veulent la même huile ; Mercedes « OM640.940 » est aussi rangé sous « OM640 ». La liste des huiles est chargée par paquets de 1 000 (limite Supabase).
- **Couverture testée sur les 218 956 lignes Filtron** (mêmes règles que l'appli) : voitures et utilitaires **56 %** avec huile (Dacia 89 %, Skoda 88 %, Seat 83 %, Renault 80 %, BMW 79 %, Peugeot 78 %, Citroën 77 %, VW 73 %, Opel 73 %, Hyundai 69 %, Kia 67 %, Mitsubishi 67 %, Nissan 63 %, Toyota 59 %, Fiat 47 %). Faibles : Ford 21 % (Filtron écrit souvent « Duratorq », « Zetec » au lieu du code), Mercedes 37 % (la marque contient les camions Actros/Atego), Mazda 2 % (le guide ne donne que des noms de famille). Camions, bus et tracteurs : pas relevés (normal).
- **Pour refaire ou compléter le relevé** : `node scripts/huiles_releve.mjs collecte` (≈ 2 h, reprenable) → `fusion` (prépare, n'envoie rien) → `envoi` (ajoute seulement les nouveaux codes). Données du relevé gardées en local dans `backups/huiles/` (pas sur GitHub). Ajouter une marque ou un modèle = une ligne dans `CIBLES`.

## 8.22 Huile moteur Ford : par modèle, cylindrée et puissance (15/11/2026)
- **Demande de l'utilisateur** : améliorer Ford (« oui »), seulement 21 % des voitures Ford avaient leur huile.
- **Cause** : pour Ford, Filtron écrit souvent un **nom de famille** de moteur (« Duratec », « Zetec », « Duratorq », « Sigma ») au lieu du code exact ; impossible de relier par le code.
- **Solution** : quand le code ne donne rien, l'appli cherche par **modèle + cylindrée + carburant + puissance + années** (`huilesDeLaVoiture` dans `src/lib/huiles.ts`). Exemple : Filtron « Focus II · 1.6 16V Ti-VCT · Duratec · 115 ch · 2004 » → guide « Focus 1.6 Ti-VCT (85 kW) (2004-2011) » → 5W-30 · 5W-20, 4,1 L.
  - lignes spéciales dans `huiles_moteurs` : code « ~FORD|FOCUS|1.6|E|85 » (jamais comparé aux codes moteur), variante = **période** du guide (« 2004-2011 ») ;
  - la puissance Filtron est en ch arrondis : on essaie le kW exact, puis ± 1 et ± 2 kW ;
  - **l'année de la voiture doit être dans la période** (1 an de marge) : sans ça, une Fiesta de 1977 était reliée à une Fiesta de 2002 (même cylindrée et puissance, autre moteur) — corrigé avant l'envoi ;
  - « Transit Connect », « Transit Custom », « Transit Courier » sont séparés du « Transit » ;
  - la fiche affiche « guide Liqui Moly, d'après le modèle, la cylindrée et la puissance » et « Relevé sur : Ford Focus 1.6 Ti-VCT… · moteur … ».
- **Relevé complété** : S-Max, Galaxy, Escort et Grand C-Max ajoutés à la liste Ford (40 moteurs lus en plus, 22 nouveaux codes moteur). **488 lignes Ford** ajoutées (440 clés, 789 versions du guide).
- **Résultat testé sur les 4 783 lignes Ford de Filtron** : **52 %** avec huile (avant 21 %). Exemples non reliés exprès : Transit 2.4 de 2000 annoncé à 115 ch par Filtron (le guide n'a que 75, 90, 120 et 125 ch à cette époque) ; camions Cargo (pas relevés).
- **Refaire ou faire pareil pour une autre marque** : `node scripts/huiles_releve.mjs cles Ford` (liste les versions du guide avec cylindrée et puissance, lit les moteurs manquants, prépare et ajoute les lignes, sans rien remplacer).

## 8.23 Huile moteur : recherche par modèle pour toutes les marques (15/11/2026)
- **Demande de l'utilisateur** : « recherche huile de tous les véhicules » (suite du §8.22, reprise après la fermeture de la fenêtre Chromium du guide Liqui Moly — rouverte).
- **Fait** : la méthode Ford (modèle + cylindrée + carburant + puissance + années) marche maintenant pour **les 29 marques** du relevé, quand le code moteur ne donne rien. **5 463 lignes ajoutées** (rien remplacé) → `huiles_moteurs` = **8 799 lignes** dont 5 951 « ~… ».
  - **Mercedes et BMW** : Filtron n'écrit pas la cylindrée (« C 220 CDI (204.008) », « 320 d (E90) ») → clé par **désignation** : « ~MERCEDES|=C220|D|125 », « ~BMW|=320D|D|130 » ; Vito « 110 CDI » → « VITO110 ».
  - noms de marque harmonisés (`cleMarque`) : Citroën/CITROEN, VW (VOLKSWAGEN)/Volkswagen → VW, MERCEDES-BENZ → MERCEDES, LAND ROVER → LANDROVER, KIA MOTORS → KIA ;
  - diesel / essence reconnu sur plus de noms (`estDiesel` : dCi, HDi, BlueHDi, CDTI, JTD, Multijet, D-4D, DI-D, CRDi… ; essence prioritaire si TSI, TCe, PureTech, GDI, EcoBoost…) ;
  - « L 200 » → « L200 » pour que le modèle Filtron et le guide se ressemblent.
- **Vitesse de l'appli** : les 8 800 lignes sont chargées **en parallèle** (1re page = total, puis les autres en même temps) et rangées une fois dans un index (`indexer()` de `src/lib/huiles.ts`) : chaque fiche voiture ne reparcourt plus toute la liste.
- **Résultat testé sur 80 432 versions Filtron (28 marques, Ford à part)** : huile trouvée **58 % → 61 %**. Plus gros gains : Jeep 1 → 51 %, Mazda 2 → 24 %, Honda 29 → 49 %, Land Rover 22 → 41 %, SsangYong 44 → 66 %, Chevrolet 14 → 33 %, Suzuki 53 → 65 %, Fiat 47 → 56 %, Kia 67 → 75 %, Peugeot 78 → 83 %, Citroën 77 → 82 %. Mercedes voitures et utilitaires légers : 94 % (le reste de Mercedes = camions, pas relevés).
- **Outil** : `node scripts/huiles_releve.mjs cles <Marque|toutes> [--envoi] [--relire]` — sans `--envoi` rien n'est écrit en base (essai) ; versions du guide gardées dans `backups/huiles/types_<marque>.json` (`--relire` pour les relire sur le site).

## 8.24 Protection : rien perdu, l'appli ne s'arrête pas (15/11/2026)
- **Demande de l'utilisateur** : « que tout soit enregistré, que rien ne parte à cause des sites ou autre, et que l'appli soit utilisée pour toujours sans arrêt ». Plan relu par ChatGPT (à sa demande) : clé publique et SQL **à la main dans le tableau de bord** (pas par API), sauvegardes automatiques.
- **Nouvelle clé publique** (sinon arrêt de l'appli début 2027) : clé `sb_publishable_…` dans `src/lib/supabase.ts` (repli dans le code, variable facultative `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` ; l'ancienne variable Vercel `NEXT_PUBLIC_SUPABASE_ANON_KEY` n'est plus lue), `scripts/cle_supabase.mjs`, `.env.local`. Copiée par l'utilisateur depuis Supabase → fichier temporaire lu, testé (catalogue public OK, clients refusés 42501, connexion OK), supprimé. Plus aucune trace de l'ancienne clé JWT dans le dépôt ni dans l'appli en ligne (18 fichiers JS vérifiés). **Vérifié sur le téléphone par l'utilisateur le 15/11 : ventes et clients s'affichent, sans reconnexion.** La clé serveur était déjà une `sb_secret_` (12/11). **Plus tard** : désactiver les anciennes clés dans Supabase → API Keys. **Rappel programmé** à la demande de l'utilisateur : notification sur le téléphone le dim. 22/11/2026 puis tous les 3 jours (cron, étape 8), jusqu'à ce que Claude note `reglages` « anciennes_cles_desactivees ».
- **SQL `supabase/protection.sql`** (collé par l'utilisateur, « Success », vérifié) :
  - `schema_complet()` : écrit toute la structure en SQL (extensions, types, séquences, 22 tables, 48 contraintes, 19 index, fonctions, vues, déclencheurs, RLS + 30 règles, droits, 3 buckets photos) → **`structure.sql` dans chaque sauvegarde** (PC + Google Drive). De quoi tout reconstruire si le projet Supabase était perdu (structure.sql puis `scripts/restaurer.mjs --ecrire`) ;
  - `taille_base()` : **108 Mo sur 500** le 15/11 ; notée dans `manifeste.json`, et le cron envoie une notification au-dessus de 400 Mo ;
  - `decompter_stock_vente()` + table `stock_decomptes` : le stock d'une ligne de vente n'est décompté **qu'une fois**, même si la réponse se perd et que le téléphone réessaie ;
  - fonctions réservées à la clé serveur (le public reçoit 42501), sauf `decompter_stock_vente` (équipe connectée).
- **Ventes sans doublon ni perte** (`src/lib/offlineSales.ts`, `src/app/ventes/page.tsx`) : chaque vente est d'abord **gardée sur le téléphone**, puis envoyée étape par étape (vente avec l'identifiant du téléphone → articles une seule fois → stock ligne par ligne, chaque étape notée). Si le réseau coupe au milieu, elle reprend plus tard là où elle s'était arrêtée. Avant : vente en double + vente vide possibles. Testé sur une fausse base qui coupe le réseau à chaque étape (14 cas + 3 envois simultanés) : 1 vente, articles une fois, stock juste.
- **Base toujours éveillée** : le cron Vercel du matin interroge la base **en tout premier** (avant les contrôles qui pouvaient l'arrêter). Un second réveil par GitHub Actions (lecture quotidienne de `products` avec la clé publique + `/catalogue`) est à créer plus tard : le jeton GitHub du PC n'a pas le droit `workflow` (il faudrait `gh auth refresh -s workflow`, fait par l'utilisateur).
- **Alertes sur le téléphone** (cron du matin) : sauvegarde du PC de plus de 2 jours (la sauvegarde note sa date dans `reglages` « derniere_sauvegarde ») ; base au-dessus de 400 Mo.
- **Huile** : gardée dans le cache du navigateur (Cache API, pas localStorage qui garde les ventes hors-ligne), retéléchargée seulement si la base change ; colonnes utiles seulement (3,2 → 2,2 Mo) ; visible hors-ligne.
- **Robot de prospection** : tâche Windows lancée sans fenêtre (`conhost --headless`, comme la sauvegarde : fermée par erreur le 15/11 à 11 h 34) ; 3 serveurs Overpass à tour de rôle (le principal répondait 502) ; une partie en panne est sautée, le CSV complet est gardé.
- **Sites extérieurs** : les données Filtron, Liqui Moly et des marques sont dans la base (rien ne dépend de leurs sites) ; les photos ont leur copie ; la carte (Leaflet) est intégrée ; WhatsApp et Google Maps ne sont que des liens.
- **Décisions laissées à l'utilisateur** : **Vercel gratuit (Hobby) = usage non commercial** selon ses conditions → Vercel Pro (~20 $/mois) ou autre hébergeur ; **Supabase Pro** (~25 $/mois) = jamais de pause + sauvegarde quotidienne par Supabase ; test de restauration complet sur un 2e projet Supabase (gratuit) ; surveillance externe (UptimeRobot, compte à créer).

## 8.25 Vidani relié à FiltroPro : toutes les voitures, pas seulement la fiche (15/11/2026)
- **Demande de l'utilisateur** : en testant Vidani (assistant WhatsApp des garages, `Bureau\Assistant WhatsApp Garages\vidani-bot`), toute voiture hors fiche répondait « Je n'ai pas encore cette voiture » (la fiche d'exemple n'a que Logan 1.5 dCi et 208 1.2). « Il peut être lié à FiltroPro ? » → « essaie avec la VW, Golf 7 ou 6 ».
- **Choix** : version A = **une copie** des voitures de FiltroPro dans Vidani (pas de connexion directe) : aucune clé à partager, Vidani marche même si internet ou Supabase coupe.
- **FiltroPro** : `scripts/export_vidani.mjs` → `vidani-bot/donnees/filtropro-voitures.json` : **17 838 versions** (29 marques voitures et utilitaires) ; pour chacune : moteur, puissance, code moteur, années, carburant, filtres huile / air / habitacle / gasoil, et l'huile du guide Liqui Moly (viscosités + litres) avec **les mêmes règles que l'appli** (code moteur, sinon modèle + cylindrée + puissance + années) → 57 % avec l'huile. 5,2 Mo. Refaite **chaque jour à 13 h** après la sauvegarde (`sauvegarde_quotidienne.cmd`).
- **Vidani** (`src/filtropro.mjs` + branchements dans `src/moteur.mjs`, ancien programme gardé dans `src.sauvegarde-avant-filtropro-2026-11-15`) : la fiche du garage passe toujours en premier ; sinon Vidani reconnaît modèle + génération (« golf 7 », « golf vii », « غولف 6 »), carburant, cylindrée, puissance, année ; propose les moteurs (liste) ou demande une précision s'il y en a plus de 9 ; **le prix vient toujours de la fiche du garage** (litre, filtre, main-d'œuvre) × les litres de FiltroPro ; seules les huiles permises pour **toutes** les versions du moteur sont proposées ; statut « À valider » : le client lit « prix indicatif », le patron reçoit le moteur, les filtres et les litres pour confirmer. Une Golf 6 n'est jamais mélangée à une Golf 7 ni à une Sportsvan (corrigé pendant les essais).
- **Résultats** : Golf 7 1.6 TDI 105 ch → moteur CLHA, filtre OE688/3, 4,7 L, seulement Premium 5W30 (680 DH avec la fiche d'exemple) ; Golf 6 2.0 TDI 140 ch en darija → 4 L, Premium 600 DH ; Logan (fiche) inchangée. Tests de Vidani : **12/12** (nouveau test n° 12 Golf 7 ; les tests tournent sans la copie, puis avec).
- **Correction donnée à l'utilisateur** : les 218 956 lignes de `applications` sont des lignes (une par filtre et par version, camions compris), pas des versions : ≈ 17 800 versions de voitures courantes.
- **Durée de la vidange (même soir, essai de l'utilisateur)** : « ça prend combien de temps le vidange » était pris pour un prix (« combien »), puis la phrase entière pour un nom de voiture. Corrigé dans Vidani : intention « durée » (français, darija, arabizi) avant « prix », réponse avec la nouvelle ligne « Durée d'une vidange (minutes) » de l'onglet Garage (30 = exemple ; vide → demande au patron), ajoutée aux deux fiches Excel après vérification que les 1 914 autres cases restent identiques (anciennes fiches gardées) ; une phrase-question n'est plus jamais prise pour une voiture ; `PLANING` compris côté patron. Tests Vidani **13/13** (le n° 13 rejoue la conversation de l'utilisateur).
- **Prestations (même soir)** : « et pour remplacer les plaquettes » (après la durée de la vidange) répondait « la pièce est en stock ? ». Corrigé : colonne **« Durée (minutes) »** ajoutée à l'onglet Prestations des deux fiches (vide : le patron la remplit, rien d'inventé) ; Vidani reconnaît les prestations (plaquettes, batterie, pneus, diagnostic, clim, distribution…) et se souvient de la question d'avant (« et pour… » = durée ou prix selon la question précédente) ; prix donné seulement si le statut est « Confirmé », sinon le patron est prévenu ; une vraie question de pièce reste une question de pièce. Tests Vidani **14/14**. Questions de visite DINOUN et page des étapes : demander aussi la durée de chaque prestation et de la vidange.
- **Demande de travaux (même soir)** : « je veux changer la chaine distribution de ma voiture » → « Je n'ai pas bien compris ». Corrigé : une prestation de la fiche + « changer / remplacer / réparer / بغيت نبدل… » = demande de travaux ; prix « Confirmé » → prix + rendez-vous ; sinon devis (cas de la distribution, consigne de la fiche) → Vidani demande la voiture, le patron reçoit « Devis demandé » avec la voiture et le moteur trouvé dans FiltroPro, rendez-vous proposé. « Chaîne » reconnue (la fiche dit « courroie »). Tests Vidani **15/15**.
- **IA qui comprend les messages (même soir, décision de l'utilisateur : « on doit la régler, sinon le garage ne prendra pas Vidani »)** : `vidani-bot/src/ia.mjs` (SDK `@anthropic-ai/sdk` + `zod` installés). Claude lit le dernier message + les 8 derniers échanges + la question en cours, et renvoie un JSON strict (sortie structurée) : intention (17 possibles), voiture recopiée en lettres latines, prestation (nom exact de la fiche), choix (formule, oui/non, créneau), langue. Le moteur (`suivreIA` dans `moteur.mjs`) fait la suite **avec ses règles** : prix, rendez-vous et alertes viennent toujours de la fiche ; l'IA ne rédige une réponse que pour une question générale, avec les seules informations de la fiche, et toute réponse contenant un nombre absent de la fiche est jetée (le patron répond). Modèle `claude-opus-5-5` (effort « low », fiche en cache, repli serveur `fallbacks: "default"`), délai 15 s ; sans clé ou en cas d'erreur → mots-clés comme avant. Coût estimé 0,05 à 0,10 DH par message (Haiku 5.5 : 20 à 40 fois moins, `VIDANI_MODELE`). Journal du coût : `donnees/ia-usage.jsonl`. Tests Vidani **16/16** (n° 16 = fausse IA ; il a trouvé un défaut corrigé : « 200 » passait car présent dans « 2008 »). **Reste à faire par l'utilisateur** : créer la clé sur console.anthropic.com (avec un petit crédit) et la coller dans `vidani-bot/.env` (`ANTHROPIC_API_KEY=`, ligne prête) ; puis Claude fait un vrai essai (aucune clé trouvée sur le PC le 15/11, donc rien d'essayé en vrai).
- **Ensuite** : remplir la fiche de DINOUN (ses prix et ses durées) ; la page des étapes Vidani (https://claude.ai/artifact/AyS83NDQdrT9sTy6a4oJUR) indique que le branchement FiltroPro est fait en version de test.

## 8.26 VIN Peugeot / Citroën : le type de moteur lu dans le VIN (16/11/2026)
- **Demande de l'utilisateur** : « j'ai rentré le VIN de ma voiture (Citroën Evasion 2.0 HDi) et rien ne s'affiche ; vérifie et règle ».
- **Cause** : par conception, un VIN inconnu ne donnait que la marque (🔴, il fallait taper le modèle ou le code moteur dans le 2e champ). Les données Filtron ont bien l'Evasion 2.0 HDi (DW10 ATED, 109 ch, 1999-2002 ; filtres OP540/1, PE816/3, K1363-3X, AP090/AP021).
- **Solution** (`src/lib/vin.ts` `typeMoteurPsa`, `src/components/RechercheVin.tsx` `parTypePsa`) : pour un VIN Peugeot/Citroën (VF3, VR3, VF7, VR7, VS7), les positions 6 à 8 donnent le plus souvent le type de moteur (« RHZ ») — sources : youcanic.com (Peugeot VIN decoder), vin.mecalife.com (1007, Rifter), qui préviennent aussi qu'il ne faut pas déduire la motorisation du seul VIN → **proposition 🟠 à confirmer**, jamais une certitude. Recherche : les lignes Filtron avec ce type (« RHZ (DW10ATED) »…), d'où les codes longs liés (DW10ATED), puis les lignes qui n'ont que le code long (« DW10 ATED », cas de l'Evasion), même marque, tri par l'année probable. Essai sur la base : RHZ + Citroën → 6 voitures dont l'Evasion 2.0 HDi ; 9HZ + Peugeot → 9 voitures 1.6 HDi 110.
- **Aussi corrigé** : l'année probable lue en 10e position ne peut plus être dans le futur (« Y » = 2000, pas 2030) ; le message 🔴 donne l'exemple « Evasion, Logan » et affiche le type moteur lu s'il n'existe pas chez Filtron.
- **Carte grise de l'utilisateur** (photo) : VIN « VF7AFRHW… » → type « RHW », année « 1 » = 2001. Premier essai : rien, car « RHW » n'est écrit chez Filtron que chez **Peugeot** (« RHW/RHZ (DW10ATED) ») → corrigé : le lien type ↔ code long se cherche dans Peugeot + Citroën + DS, puis on n'affiche que la marque du VIN. Résultat : 6 Citroën DW10ATED dont l'**Evasion 2.0 HDi 109 ch** (période 1999-2002 ✓). VIN retenu dans `vin_connus` (l'utilisateur avait dit « c'est la Citroën Evasion 2.0 HDi ») → 🟢.
- **Étendu aux autres marques** (« je veux ça même avec les autres voitures ») — `indiceVin` / `motifModeleVin` dans `src/lib/vin.ts`, `parCodeModele` / `parBaumuster` / `parModeleAppris` dans `RechercheVin.tsx` :
  - VW, Audi, Seat (caractères 7-8) et Fiat (4-6) : code de modèle comparé aux codes Filtron entre parenthèses (essais : 5G → Golf VII, 6R → Polo V, 3C → Passat B6, 2K → Caddy, 8V → A3, 169 → Panda II, 199 → Grande Punto ; « AU » (Golf 7) et Seat Ibiza → rien ; « 1K » = Golf 5 **et** Golf 6 alors que Filtron classe la Golf 6 en 5K1 → avertissement « vérifie l'année ») ;
  - Mercedes : caractères 4 à 9 = modèle exact (« 203.008 ») cherché dans le moteur Filtron (« … (203.008) ») ;
  - Renault, Dacia (Filtron n'écrit pas leurs codes), Hyundai, Kia… : **apprentissage** : un VIN confirmé fait proposer son modèle aux VIN qui ont les mêmes caractères de modèle (constructeur + 2 caractères ; VW : 7-8 ; Mercedes : 4-6) ;
  - tout reste 🟠 à confirmer ; le 2e champ cherche d'abord parmi les voitures proposées ; rien n'est proposé qui n'existe pas dans les données.

## 8.27 Nouvelles marques de filtres (16/11/2026)
- **Demande de l'utilisateur** (après ses essais de FiltroPro) : ajouter SIMI, Meat & Doria, Gold Filter, Tech Filter, Fuji, « kraftstofffer ».
- **Fait** : les 5 premières ajoutées à `FILTER_BRANDS` (`src/lib/brands.ts`) → proposées dans Réception (« + Autre marque »), Produits (variantes) et Vente (marque par ligne). Seulement les noms : aucune référence ni équivalence créée (elles viendront des boîtes scannées).
- **Kraftstofffilter** : d'abord pas ajouté (c'est aussi le mot allemand pour « filtre à carburant ») ; l'utilisateur confirme que c'est la marque écrite sur ses boîtes → ajouté.
- **L'utilisateur ajoute lui-même ses marques** (son idée : « j'écris la marque et elle s'enregistre avec les autres ») : choix **« ➕ Nouvelle marque… »** dans la liste des marques en Réception (« + Autre marque ») et en Produits (ligne d'ajout d'une variante) → `ajouterMarque()` (`src/lib/brands.ts`) l'enregistre dans `reglages` (clé `marques_filtres`, liste JSON, sans doublon majuscules/minuscules) ; `chargerMarques()` = marques de départ + marques ajoutées, utilisé par Réception, Produits et Vente (variantes de marque chargées avec cette liste). Écriture/relecture testées sur la base (essai supprimé ensuite). **Testé dans l'appli par l'utilisateur le 16/11 : OK.**

## 8.28 Références d'essai et fiche produit qui recréait tout (16/11/2026)
- **Signalé par l'utilisateur** : OE667/6 montrait une référence Flag d'essai (« f6676 ») au lieu de la vraie (« Fc95 »). Il l'a supprimée lui-même par la fiche produit (crayon → ✕ → Enregistrer).
- **Défaut trouvé en vérifiant** : l'enregistrement d'une fiche produit **supprimait toutes ses références** (variantes de marque + codes OE) puis les recréait avec de nouveaux identifiants → lien des ventes vers la variante vendue remis à vide (`on delete set null`), réceptions pointant vers des variantes disparues (annulation du stock par marque impossible), prix par catalogue des variantes perdus. **Corrigé** (`src/app/produits/page.tsx`, `save`) : seules les références retirées sont supprimées, les autres sont mises à jour **seulement sur ce qui a changé**, les nouvelles ajoutées. Contrôle : 29 réceptions, 0 ligne vers une variante disparue.
- **Vente** (`src/app/ventes/page.tsx`, `loadVariants`) : une variante à 0 DH (référence d'essai) n'est plus proposée ; pour une même marque, celle qui a du stock passe en premier.
- **Pour corriger une référence d'essai** : Produits → le filtre → 🗑 à côté de la variante (suppression directe), ou ✏️ → changer la référence → Enregistrer (sûr maintenant). 10 variantes saisies à la main sans prix, achat ni stock (jamais vendues ni reçues) listées à l'utilisateur pour tri : OE666/4 Flag z6664, OE674/8 Flag 2u000, OP540/1 Flag do1801 (stock −1), OE667/6 Mann hu7032z, OE667/1 Wix wl7305, OE670 Wix Wl7408, OE688/6 Purflux L1177 et Mahle OX 1340 D, OP540/1 Wix WL5401, OE688/3 Wix wl7514.
- **FC95 vérifiée à sa demande** : une seule réception (dinoun auto, 16/11 16 h 03, 36 × Fc95 Flag = 792 DH) → pas de doublon dans la dette ; mais stock de la variante = 72 (il était déjà à 36 avant la réception : 36 tapées à la main dans la fiche + 36 par la réception) → l'utilisateur confirme 36 boîtes (la 1re saisie n'apparaissait pas dans l'historique des réceptions, il l'avait refaite) → **stock remis à 36** le 16/11. À retenir : un stock tapé dans la fiche produit ne crée ni réception ni dette ; la marchandise reçue passe toujours par Réception. Vérifié aussi dans les sauvegardes du 14, 15 et 16/11 : aucune réception plus ancienne de FC95 ou f6676.
- **Tri des 10 références sans prix** (décision de l'utilisateur) : seule **OE666/4 Flag z6664** était un essai → supprimée le 16/11 (0 vente, 0 réception, prix/stock à 0). Les 9 autres sont de vraies références gardées (prix à compléter).

## 8.29 Le portefeuille dinoun : la dette ne baisse qu'au versement (16/11/2026)
- **Façon de faire de l'utilisateur** : « je ramasse l'argent des bons payés dans un portefeuille ; après un mois ou plus je le compte, je le donne à dinoun, et c'est enregistré comme avance ». Il ne veut pas que le camion fasse baisser tout de suite la dette « marchandise prise ».
- **Avant** : le camion d'un bon créait aussitôt une avance du coût dinoun (`avances.sale_id`) → la dette baissait bon par bon.
- **Maintenant** (`src/lib/dinoun.ts`) : camion **« 👛 Mettre de côté »** → `sales.fournisseur_paye = true` + le bon entre dans le **portefeuille** (table `reglages`, clé `portefeuille_dinoun` : sale_id, fournisseur, montant, date du bon, client ; table privée, le public ne lit que `pourcentages_catalogues`) — **aucune avance, la dette ne bouge pas**. Fournisseurs → carte dinoun → bloc **« 👛 Portefeuille : X MAD (N bons) »** (liste, « Sortir ») + **« Donner à dinoun »** → somme comptée → **une avance** (note « Portefeuille : N bons du … au … · prévu … · compté … ») → le portefeuille de ce fournisseur se vide (trace dans `reglages.portefeuille_dinoun_donnes`). Ventes : camion « 👛 Mettre de côté » → « 👛 De côté » (clic = sortir) → « ✓ Donné » ; supprimer un bon le retire du portefeuille. Les anciens bons (avance par bon) restent « Donné » ; leur annulation supprime leur avance comme avant.
- **Existant au 16/11** : 7 bons déjà « remboursés » par l'ancien camion = 7 avances (4 790 MAD : 349 + 793 + 303 + 375 + 744 + 2 180 + 46) qui font déjà baisser la dette → réponse de l'utilisateur : **encore dans le portefeuille** → les 7 bons écrits dans le portefeuille (relus), puis les 7 avances supprimées (la dette dinoun remonte de 4 790 MAD, ce qui correspond à la réalité) ; portefeuille au 16/11 : 7 bons, 4 790 MAD, à donner avec « Donner à dinoun ».
- **Montant vendu affiché** (demande de l'utilisateur : « savoir tous les bons avec le montant vendu », « garde-le comme ça ») : chaque bon du portefeuille garde aussi `vendu` (total du bon = l'argent ramassé chez le client) ; le bloc affiche « Portefeuille (N bons) : vendu X · pour dinoun Y » et chaque bon « vendu … · pour dinoun … » (`totauxPortefeuille`, un bon compté une fois). Les 7 bons complétés : vendu 5 835 MAD, coût dinoun 4 790 MAD.
- **Règle à retenir** : l'argent du portefeuille se donne avec « Donner à dinoun » (l'avance est créée et le portefeuille se vide). Ne pas l'enregistrer AUSSI en « Avance / paiement » (sinon deux avances pour le même argent → dette trop basse). « Avance / paiement » reste pour l'argent donné hors des bons.
- **Historique séparé** (demande de l'utilisateur pendant l'essai) : carte fournisseur → « Historique » = deux onglets **📦 Marchandise prise (N) · total** et **💵 Avances (N) · total** (un seul onglet pour un fournisseur capital) ; dans une même journée, le plus récent en haut (avant, les avances du jour se retrouvaient sous toutes les réceptions du jour).
- **Mode de paiement des avances** (demande de l'utilisateur) : le formulaire « Avance / paiement » — et « Donner à dinoun », qui utilise maintenant le même formulaire (pré-rempli avec le coût dinoun du portefeuille) — demande **💵 Espèces ou 🧾 Chèque**, le **nom de la personne**, et pour un chèque son **numéro**, sa **date** et « **déjà encaissé** ». Historique des avances : ligne « 🧾 Chèque n° … du … · nom » + pastille **⏳ Pas encore encaissé / ✓ Encaissé** (clic = changer) + total des chèques pas encore encaissés. La dette baisse dès que le chèque est donné (l'état « encaissé » sert au suivi). Colonnes `mode`, `personne`, `numero_cheque`, `date_cheque`, `cheque_encaisse` : **`supabase/avances_paiement.sql` à coller** ; avant le collage, ces informations sont écrites dans la note de l'avance (`insererAvance` dans `src/lib/dinoun.ts`, testé sur la base). **SQL collé par l'utilisateur le 16/11 (« sql ok ») et vérifié** : lecture, écriture d'un chèque, passage à « encaissé », mode invalide refusé.
- **Essai pour comprendre** (à la demande de l'utilisateur, montant de retour noté : 63 038 DH = départ 50 000 + marchandise prise 13 038 − 0 avance) : A « Donner à dinoun » 4 790 → reste 58 248, portefeuille vidé ; B « Avance / paiement » 1 000 → reste 57 248. Puis **tout remis** (« ok remets ») : 2 avances d'essai supprimées, portefeuille remis (7 bons, vendu 5 835, dinoun 4 790), **reste à payer 63 038** vérifié.

## 8.30 Distribution : chaîne, courroie, pompe à eau, kit + leurs marques (16/11/2026)
- **Demande de l'utilisateur** : « rajout des nouvelles catégories : 1 chaîne distribution / 2 courroie distribution / 3 pompe à eau / 4 kit distribution, avec les grandes marques connues de la distribution : Gates, Dolz, Continental, Dayco, Eurorepar, Renault maison, PSA, etc. » Puis : « Filtron n'a pas de distribution, donc dans Marchandise prise on sélectionne filtres ou huiles ou distribution ou pompe à eau… tu me proposes quoi ? » → proposition « Je reçois » + « Nouvelle pièce » acceptée (« ok »).
- **Catégories** : `chaine_distribution`, `courroie_distribution`, `pompe_eau`, `kit_distribution` — une seule liste pour toute l'appli : `src/lib/categories.ts` (`CATEGORIES`, `CATEGORY_KEYS`, `estDistribution`, `estFiltre`), utilisée par Produits, Stock, Recherche, catalogues (`CAT_ORDER`), libellés FR/AR (`timingChain`, `timingBelt`, `waterPump`, `timingKit` dans `i18n.ts`), icônes (`CategoryIcon` : maillon, boucle, gouttes, boîte). La base n'acceptait que 7 catégories (contrainte `products_categorie_check`) → `supabase/categories_distribution.sql` (idempotent, aucune donnée modifiée) — **collé par l'utilisateur le 16/11 (« sql ok ») et vérifié** avec la clé serveur : les 4 catégories acceptées, une catégorie inconnue toujours refusée (`products_categorie_check`), 4 pièces d'essai « ZZESSAI-… » supprimées (0 restante). Avant le collage, l'appli affiche un message clair au lieu d'échouer en silence (avant : un enregistrement refusé dans Produits ne disait rien).
- **Marques de distribution** (`DISTRIBUTION_BRANDS`, `src/lib/brands.ts`) : Gates, Dayco, Continental, Dolz, SKF, INA, Febi, Valeo, Bosch, Aisin, NTN-SNR, Metelli, Graf, Hepu, Saleri SIL, Airtex, Optibelt, Iwis, Ruville, Eurorepar, Motrio, **Renault Origine**, **PSA Origine** (noms de marques seulement, aucune référence créée). `chargerMarques()` = filtres + distribution + marques ajoutées (toutes reconnues comme variantes) ; `marquesPour(toutes, distribution, actuelle)` = la liste à proposer selon le métier de la pièce (+ la marque déjà choisie).
- **Pourquoi « Renault Origine » et pas « Renault »** : vérifié dans la base, « RENAULT » (597), « PEUGEOT » (500), « CITROEN » (571) sont les noms des **codes constructeur (OE)** importés de Filtron. Une marque « Renault » ferait passer ces centaines de codes pour des variantes de marque (Produits, Vente). → `ajouterMarque()` refuse maintenant un nom déjà porté par plus de 30 codes OE (« écris par exemple Renault Origine »).
- **Marque principale** : une pièce Gates est enregistrée avec la marque Gates (Filtron ne fait pas de distribution). Les endroits qui affichaient « Filtron » en dur montrent la vraie marque : fiche produit (ligne principale des variantes, code-barres), Réception (« … · Gates (principal) »), Vente (menu des marques et libellé de la ligne). En changeant le type d'une fiche vers la distribution, « Filtron » est retiré et la marque est à choisir.
- **Photos** : pas de recherche de photo chez MANN+HUMMEL pour la distribution (`FilterImage` : seulement la photo prise dans la fiche, sinon le logo / l'appareil photo). Liens « Équivalent Mann/Wix » de la Réception : filtres seulement. Filtre voiture/camion de Produits : la règle des préfixes Filtron ne s'applique pas aux références de distribution.
- **Marchandise prise — « Je reçois »** (`src/app/fournisseurs/page.tsx`) : 4 gros boutons **Filtres · Huile · Distribution · Pompe à eau** en haut du bon (choix gardé sur l'appareil) → la recherche de chaque ligne ne montre que cette famille ; le scan des boîtes, lui, reconnaît toutes les boîtes. Pour Distribution / Pompe à eau : réf. introuvable → **« ➕ Nouvelle pièce « réf » »** dans la liste (ou bouton sous la ligne) → Type (Kit / Courroie / Chaîne / Pompe à eau), Marque (liste distribution + « ➕ Nouvelle marque… »), réf. de la boîte, code-barres. Si la réf. existe déjà dans l'appli, la ligne prend la fiche existante (pas de doublon).
- **Création à l'envoi** (`src/lib/offlineReceptions.ts`, `creerPieces`) : la fiche (`nom_fr` = « Kit de distribution Gates »…) est créée **avant** la ligne `receptions` → si la base refuse (SQL pas collé), rien n'est écrit, ni dette ni stock, et la réception attend dans la file avec le message « colle supabase/categories_distribution.sql ». Réutilisée si la même référence existe déjà (autre appareil, essai coupé) ; l'identifiant est gardé tout de suite → une reprise après coupure ne crée pas deux fiches. Marche hors-ligne.
- **Pas fait (exprès)** : pas de « Nouvelle pièce » pour les filtres (un filtre se rattache toujours à sa réf. Filtron) ni pour l'huile ; pas de voitures compatibles pour la distribution (les données véhicules viennent de Filtron, qui n'en fait pas) — à voir si l'utilisateur le demande (ex. table `compatibilites` remplie à la main, ou catalogue Gates/Dayco officiel).

## 8.31 Les pièces rangées en 9 familles, comme les grands sites (16/11/2026)
- **Demande de l'utilisateur** (avec 3 captures d'un site de pièces) : « on s'inspire de cette photo, on remplace distribution par distribution moteur et on rajoute les autres catégories », « plusieurs choix pour distribution : courroie / chaîne / kit… essaye de voir plusieurs sites et propose-moi » → proposition faite (sites regardés : Oscaro, Piecesauto24, Piecesauto-pro, Mister-Auto, Carter-Cash ; Autodoc, Mister-Auto et Carter-Cash refusent la lecture automatique de leurs menus, d'où la recherche par pages) → « ok », puis « on rajoute aussi » Freinage, Embrayage et boîte de vitesse, Démarrage électrique, puis Essuie-glaces et Pièces habitacle.
- **Les 9 familles et 44 catégories** (`src/lib/categories.ts`, `FAMILLES`) :
  - **Filtres et huile** : 5 filtres Filtron, autres filtrations, huile moteur, accessoires de vidange, outils de vidange ;
  - **Distribution moteur** : kit de distribution, kit + pompe à eau, courroie de distribution, galet tendeur/enrouleur, kit chaîne de distribution (clé `chaine_distribution`, gardée), pompe à eau, kit de courroie d'accessoire, courroie d'accessoire, poulie ;
  - **Freinage** : plaquettes, disques, hydraulique, freins à tambours, capteurs et câbles ;
  - **Embrayage et boîte de vitesse** : embrayage et volant moteur, accessoires de boîte, autres pièces d'embrayage ;
  - **Direction / Suspension / Train** : amortisseurs, suspension d'essieux, transmission, rotules/direction, moyeux et roulements ;
  - **Démarrage électrique** : batteries, alternateurs, démarreurs, outils batteries, alterno-démarreurs ;
  - **Essuie-glaces et pièces** : essuie-glaces, essuyage des phares ;
  - **Pièces habitacle** : lève-vitres, serrure/fermeture, vérins, commandes et pédalier, électricité habitacle ;
  - **Autres pièces**.
- **Dans l'appli** : menus de catégories rangés par famille (`src/components/CategoryOptions.tsx`) dans Produits, Stock, Recherche ; filtre « — Famille (tout) — » dans Produits et Stock (`correspondCategorie`). Libellés FR/AR (`i18n.ts`), rubriques des catalogues au pluriel (`CAT_FR`), une icône par catégorie. Marchandise prise : **« Je reçois » = 9 boutons** (3 × 3) ; « ➕ Nouvelle pièce » possible dans toutes les familles **sauf pour les filtres Filtron** (`creables`), avec un type proposé par famille (`nouveau` : huile, kit de distribution, plaquettes, embrayage, amortisseurs, batterie, essuie-glace, lève-vitre). Photos MANN+HUMMEL seulement pour les filtres, « autres filtrations » et « autre » (`photoMann`).
- **Marques par famille** (`src/lib/brands.ts`, `marquesBase` / `marquesPour(toutes, catégorie, actuelle)`) : huile (Castrol, Total, Motul, Mannol, Liqui Moly, Shell, Mobil, Elf, Petronas, Fanfaro, Pemko, Kansler), freinage (Bosch, TRW, Brembo, Ferodo, ATE, Textar, Jurid, Valeo, Delphi, Mintex, Bendix, ICER), embrayage (Valeo, LuK, Sachs, Exedy, Aisin, SKF, INA, Febi), train (Monroe, Sachs, KYB, Bilstein, TRW, Lemförder, Moog, Delphi, SKF, FAG, NTN-SNR, Febi, Meyle, GSP, Optimal, Ruville), électrique (Varta, Bosch, Exide, Fulmen, Tudor, Electra, Valeo, Denso, Magneti Marelli, Hella), essuyage (Bosch, Valeo, Champion, Denso, Hella), habitacle (Valeo, Bosch, Febi, Magneti Marelli, Hella, Stabilus, Topran) ; + Eurorepar, Motrio, Renault Origine, PSA Origine partout hors filtres. Toutes reconnues comme variantes de marque (`DEPART`). Vérifié dans la base : aucun de ces noms n'est porté par des codes constructeur (OE) ; « Boge » laissé de côté (27 codes OE portent ce nom).
- **Base : plus de SQL à coller pour une catégorie** : `supabase/categories_produits.sql` crée la table `categories_produits` (clé, famille, libellé ; règle `equipe`) et remplace la liste figée (contrainte « check ») par une **clé étrangère** `products.categorie → categories_produits.cle`. Une nouvelle catégorie = code (`categories.ts` + type + libellés + icône) + une ligne ajoutée par Claude avec la clé serveur. Remplace `categories_distribution.sql`. **Collé par l'utilisateur le 16/11 (« sql ok ») et vérifié** avec la clé serveur : 44 lignes (9 + 9 + 5 + 3 + 5 + 5 + 2 + 5 + 1), pièces d'essai plaquette_frein / batterie / kit_distribution_pompe / leve_vitre acceptées puis supprimées (0 restante), catégorie inconnue refusée (`products_categorie_fkey`).
- **Rangement fait le 16/11 (accord de l'utilisateur)** : « Autre » contenait en fait **11** pièces (et non 12 comme annoncé : 9 portaient la marque Filtron, dont une huile Castrol) → 8 réfs Filtron (CW750, CW751, CW751/1, CW752, CW753, UE730, UE730/3, UE730/4) dans « Autres filtrations », 3 huiles (« PEMKO 10W40 5L », « CASTROL 5W30 5L AVEC FACTURE », « CASTROL 5W30 5L SANS FACTURE ») dans « Huile moteur » (32 huiles au total). Plus rien en « Autre ». « CASTROL 5W30 5L AVEC FACTURE » avait la marque « Filtron » sur sa fiche → **corrigée en Castrol** le 16/11 (accord de l'utilisateur, relu).
- **Marques ajoutées rattachées à leur famille** (signalé par l'utilisateur : « j'ai rajouté Valvoline comme marque d'huile et je la vois dans Freinage » → « la marque ajoutée doit être rattachée à sa catégorie ») : les marques ajoutées par « ➕ Nouvelle marque… » étaient une seule liste proposée partout. Maintenant `reglages.marques_filtres` = `[{ nom, metiers }]` ; `ajouterMarque(nom, catégorie)` rattache la marque au **métier** de la pièce où elle est ajoutée (`metierDe` : la famille, ou « huile » pour l'huile moteur) ; une marque déjà existante dans un autre métier y est seulement rattachée en plus ; « valvoline » s'écrit « Valvoline ». `marquesPour` ne propose que les marques de départ du métier + celles ajoutées pour ce métier (ancien format texte = proposé partout). Existant migré (relu) : « febi » → Febi pour les filtres (ajoutée avant les familles), « valvoline » → Valvoline pour l'huile, « Lpr » → freinage (marque de la plaquette 05P2187). Toutes restent reconnues comme variantes de marque.

## 8.32 Catalogues rangés par famille, rubriques sans stock annoncées (16/11/2026)
- **Demande de l'utilisateur** : « dans le catalogue, présenté avec plusieurs catégories ; s'il n'a pas de stock on met "en train de rafraîchir" ou autre message, et s'il a la marchandise on l'affiche avec son prix et ses détails ».
- **Fait** (`src/components/CatalogueFamilles.tsx`, utilisé par `/tarif` et `/catalogue`) :
  - **onglets** « Tout » + les familles (nombre d'articles dispo ; famille vide en plus pâle ; « Autres pièces » seulement si elle a du stock) ;
  - chaque famille : titre avec icône, puis ses **rubriques** ; rubrique avec marchandise = articles comme avant (photo, réf., marque, **prix** sur /tarif, panier) ;
  - rubrique **sans stock** : « 🔄 **Réapprovisionnement en cours** » + bouton vert **Demander** (WhatsApp : « Vous avez des « Plaquettes de frein » ? ») ; une ligne par rubrique quand une famille est choisie, une seule ligne par famille (liste des rubriques) dans « Tout » ;
  - en recherche : seulement les articles trouvés (pas de rubriques vides) ;
  - **détails** d'un tap sur l'article (« ▼ détails ») : ✓ En stock, type, marque, prix (/tarif, avec l'ancien prix si promo ; /catalogue : « sur WhatsApp »), références équivalentes (« Aussi connu sous… »), lien **Fiche complète** vers `/c/…` (« véhicules compatibles » pour les filtres). Nouveau champ `ficheRef` dans les articles (`src/lib/catalogue.ts`).
- **Vérifié** sur un serveur local à la taille d'un téléphone (390 px) : /catalogue (Tout, Freinage avec la plaquette Lpr 05P2187 + 4 rubriques en réapprovisionnement, détails ouverts) et /tarif?k=garages2026 (Distribution moteur : courroie Gates 6PK1198 à 75 MAD + 8 rubriques en réapprovisionnement).
- Pas changé : les règles de présence (un article n'apparaît qu'avec stock > 0 et, sur /tarif, prix > 0), le panier et la commande WhatsApp « QTÉ RÉF ».

## 8.33 Kit et courroie de distribution : le nombre de dents (16/11/2026)
- **Demande de l'utilisateur** : « pour le kit distribution et courroie distribution, rajoute une case nombre de dents, exemple 141/25 ou 123/27 ».
- **Où** : kit de distribution, kit de distribution + pompe à eau, courroie de distribution (`AVEC_DENTS` dans `src/lib/categories.ts`). Case **🦷 Nombre de dents / largeur** (ex. 141/25 = 141 dents, 25 mm) dans : fiche Produits, Réception → « ➕ Nouvelle pièce » (à côté de la réf. de la boîte), Recherche → « Ajouter une référence ». Facultative ; écrite « 141 / 25 », « 141x25 » ou « 141-25 » elle devient « 141/25 » (`normDents`) ; un autre format est refusé avec un exemple (`dentsValides` : 2-3 chiffres / 1-2 chiffres, une décimale permise).
- **Stockage** : colonne existante `products.dimensions` (vide pour la distribution ; pour les filtres elle contient les cotes Filtron) → pas de SQL, déjà lisible par le public. Pièce déjà existante reçue avec un nombre de dents : complété seulement s'il était vide (`creerPieces`).
- **Affiché** : liste Produits (sous la réf.), sélecteur de pièce de Réception et Vente, résultats de Recherche, catalogues /tarif et /catalogue (sous la marque + dans « détails »), fiche publique /c (« Nombre de dents / largeur »), fiche WhatsApp du produit.
- **Recherche par « 141/25 »** : Produits, sélecteur de pièce (Réception, Vente), Recherche par référence (kits et courroies avec ce nombre exact), catalogues.
- **Vérifié** : fiche d'essai « kit_distribution » 141/25 + variante Dayco : lues avec la clé publique (comme les catalogues), trouvée par 141/25, puis supprimées (0 restante). Compilation OK.

## 8.34 Distribution : les voitures et les références Gates, depuis le catalogue officiel (16/11/2026, nuit)
- **Demande de l'utilisateur** : « et les références des voitures et modèles et équivalents marque de la distribution et sa famille ». Filtron ne fait pas de distribution → aucune voiture pour les kits.
- **Sources cherchées** (aucune référence inventée) : Gates (refuse les programmes, 403), Dayco (Cloudflare), SKF (vitrine sans données), Continental / INA / Dolz (pas de réponse) ; le catalogue Bilstein (Febi) passe par une adresse cachée → refusé par la sécurité de Claude Code, pas contourné. ChatGPT dans Chromium abandonné (onglet qui plante, demande de l'utilisateur). **Solution retenue** : l'utilisateur **télécharge lui-même** le catalogue PDF officiel Gates (navigates.gates.com, « Applications véhicules particuliers », **une marque par PDF**, posé sur le Bureau) ; Claude le lit. (Le 1er PDF, « Electric and Hybrid Vehicle Applications », ne couvrait que les hybrides/électriques : écarté.)
- **Lecture** : `scripts/import_gates_pdf.mjs "<PDF>"` (essai à blanc) puis `--ecrire`. Mise en page fixe : chaque mot lu avec sa position (pdfjs-dist), colonnes modèle / codes moteur / cylindrée / kW / de / à / type de pièce / remarques / référence. Contrôle : chaque type de pièce a toujours sa forme de référence (Renault : 100 % cohérent) ; une ligne incomplète est **écartée, jamais devinée**. Les « solénoïdes de soupape » (pas de la distribution) sont ignorés.
- **Types → catégories** : Kit PowerGrip → `kit_distribution` ; Kit + pompe à eau (KP…, aussi + thermostat, + kit courroie d'accessoire KP…PK) → `kit_distribution_pompe` ; Courroie PowerGrip / RoadMax → `courroie_distribution` ; poulie du tendeur, galet enrouleur, amortisseur, bras de tendeur → `galet_distribution` ; kit chaîne (CHK…) → `chaine_distribution`. Fiche créée : marque **Gates**, stock 0, prix 0 (`nom_fr` « Kit de distribution Gates »…, note « Catalogue officiel Gates (PDF …, édition …) ») → invisible des catalogues tant qu'il n'y a pas de stock, comme les réfs Filtron.
- **Voitures reliées aux voitures Filtron** (même fiche voiture que les filtres) : même modèle (1er mot, « GRAND … » à part), un code moteur identique (codes Filtron écrits de toutes les façons : « K9K 790/792 », « DV4TD/TED/TED4 », « HFZ / HFX (TU1JP) »), même puissance (Gates en kW → ch × 1,36, ±2), années qui se recouvrent. Si Filtron n'a que la famille (« K9K »), relié avec « moteur K9K 796 » écrit dans la remarque. Sinon : écrite avec le nom Gates (« Clio (B/C57_,5/357) », moteur « 1.9 D »), jamais forcée (ex. Clio 1.9 D F8Q 632 de 1996-98 : Filtron n'a pas ce code pour ces années).
- **Remarques de montage** (nouvelle colonne `applications.remarque`, `supabase/applications_remarque.sql`, **collé par l'utilisateur le 16/11 « sql ok » et vérifié**) : « à partir de 09/2010 », « jusqu'à 11/2009 », « pour véhicules avec système de climatisation », « avec / sans roue dentée », « moteur K9K 608, K9K 628 », « quantité : 2 », « hauteur 33 mm »… (« — ou — » entre deux cas). Les numéros d'outils spéciaux GAT… sont retirés. Les rares numéros d'origine cités (« pour numéro OE ») → équivalences (code constructeur) de la fiche.
- **Appli** : fiche voiture (`VoitureCarte`, Recherche VIN / Par marque) → rubrique **⚙ Distribution moteur** sous les filtres, chaque pièce avec ⚠ sa remarque ; fiche publique `/c/…` : remarque sous le moteur. `COLS` lit `remarque`, `grouper` garde une remarque par pièce, libellés de toutes les catégories (`libelle`).
- **Renault** (PDF du 17/11/2026, 501 pages) : 4 234 lignes lues, **183 fiches Gates créées** (55 kits, 33 kits + pompe, 56 courroies, 27 galets, 12 kits chaîne), **2 798 liens** voiture ↔ pièce, 7 codes d'origine ; 75 % des lignes reliées aux voitures Filtron. Vérifié en relisant la Logan 1.5 dCi K9K 796 : 8 filtres Filtron + KP25578XSPK (⚠ avec climatisation), KP25578XS, K025578XS, 5578XS, T43014.
- **Autres marques importées le 16/11** (PDF du 17/11/2026, 0 ligne écartée) : Peugeot (222 fiches créées + 18 déjà là, 3 107 liens, 91 % reliées à Filtron), VW (342 fiches, 7 251 liens, 79 %), Toyota (104 + 25, 1 048 liens, 82 %), Suzuki (45 + 39, 319 liens), Skoda (3 + 212, 1 934 liens), Seat (9 + 235, 2 622 liens) — les fiches communes (moteurs VW/Skoda/Seat, PSA, Toyota/PSA) sont réutilisées, pas doublées. **Total après ces 7 marques : 909 fiches Gates** (241 kits, 199 kits + pompe, 250 courroies, 148 galets, 70 kits chaîne, + la courroie d'accessoire 6PK1198 d'avant) et **19 079 liens** voiture ↔ pièce (238 035 applications au total).
- **Puis (nuit du 16 au 17/11)** : l'utilisateur a téléchargé toute la liste Gates dans l'ordre (« pour rien rater ») ; une **surveillance du Bureau** importait chaque nouveau PDF dès la fin du téléchargement. **37 PDF** : Alfa Romeo, Audi, Bentley, BMW, Changan, Chery, Chevrolet, Chrysler, Citroën, Cupra, Dacia, DFSK, DS, Fiat, Ford, Haval, Honda, Hyundai, Isuzu, Iveco, Jaguar, Jeep, Kia, Land Rover, Mercedes, Mini, Mitsubishi, Nissan, Opel, Peugeot, Porsche, Renault, Seat, Skoda, Suzuki, Toyota, VW.
- **Rapprochement amélioré puis TOUT réimporté** (`--ecrire --remplacer`, demande de l'utilisateur : « on garde le code exact, c'est mieux ? » → oui : code exact d'abord ; famille seulement si Filtron n'a que la famille, avec le code exact Gates dans le ⚠ ; codes différents = jamais relié) : codes VW « CJAA, CFCA » (le 2e code était mal lu), code entre parenthèses toujours complet (« OM 607.951 (K9K) »), familles Mercedes « M 266 » / « OM 640 », « Classe A » = « A-Class » = « A-Klasse », « DS 3 » = « DS3 », Chevrolet = « CHEVROLET EUROPE / DAEWOO (GM) » + « CHEVROLET », DS = « DS AUTOMOBILES » + les DS3/DS4 rangées chez Citroën ; comparaison avec les seules voitures des filtres (pas avec les lignes Gates déjà écrites). Effet : VW 79 → 95 %, Mercedes 24 → 75 %, DS 11 → 94 %, Chevrolet 7 → 34 %.
- **Résultat final (17/11)** : 70 187 lignes lues, **0 écartée**, **84 % reliées aux voitures Filtron** (Audi, Seat, Skoda 98 % ; VW 95 % ; Peugeot, Opel, Jeep, Mini 92 % ; Dacia, Citroën 85 % ; Renault 74 % ; Ford 59 % ; Iveco 51 %). **1 881 fiches Gates** (506 kits, 362 kits + pompe, 633 courroies, 235 galets, 144 kits chaîne) et **44 104 liens** voiture ↔ pièce ; applications : 263 060 lignes ; base : 142 Mo / 500. Vente et Réception chargent ≈ 1 880 fiches de plus (stock 0).
- **Trace** de chaque import (fiches créées → pour défaire) : `backups/gates/AAAA-MM-JJ-<pdf>.json` (hors GitHub). Reprenable : une fiche existante est réutilisée, un lien existant n'est pas recopié (règle `applications_version_unique`).
- **Recherche Continental / INA / SKF (17/11, demande de l'utilisateur)** : aucune liste officielle « Gates = SKF = INA = Continental » n'existe ; l'équivalence se fait par la voiture. **Continental** : seule marque avec des catalogues PDF (continental-aftermarket.com → Catalogs → printed catalog), mais site **en panne** la nuit du 16-17/11 (504 Gateway Time-out, vérifié dans Chrome) → **rappel téléphone** (cron 9 h, à partir du 17/11 tous les 2 jours, jusqu'à `reglages` cle `catalogue_continental_importe` ou le 15/12/2026). **SKF (« SKF Vertevo »)** : pas de catalogue téléchargeable ; fiche par kit sur skfvertevo.com/eur/en/product-catalogue/VKMA06020 (dents/largeur, composition, voitures modèle par modèle, numéros d'origine par constructeur) → pas d'aspiration du site ; proposé : pour chaque kit SKF/INA que l'utilisateur achète, lire sa fiche officielle, comparer les voitures avec le kit Gates et l'ajouter comme **variante de marque** du kit Gates. **INA** : pas de PDF récent (dernier signalé 2018/2019) ; catalogue complet sur REPXPERT (compte pro gratuit, à créer par l'utilisateur). Les sites Schaeffler et Continental refusent les programmes (403 / pas de réponse).
- **Équivalences entre marques** (Dayco, SKF, INA, Continental…) : **pas dans le catalogue Gates** (Gates ne cite pas ses concurrents). Même méthode possible avec le PDF officiel d'une autre marque : les deux marques apparaîtront alors sur la même fiche voiture.

## 8.35 Freinage : disques et plaquettes Metelli, avec TRW / Bosch (17/11/2026, nuit)
- **Demande de l'utilisateur** : « prendre les équivalents et références des plaquettes et disques de frein dans les marques TRW, LPR, Bosch et Metelli ». Recherche : **seul Metelli publie un catalogue PDF** (metelligroup.it → Support → Catalogues, « Dischi, Pastiglie freno — Metelli, juillet 2023 », 246 Mo, téléchargé avec l'accord de l'utilisateur) ; TRW (ZF) et Bosch : catalogues en ligne seulement ; LPR : recherche en ligne seulement (lpr.it, pas de PDF).
- **Contenu du PDF** (5 613 pages) : voitures (marque, modèle, moteur, kW, codes moteur, années) → disques Metelli 23-… (Ø) et plaquettes 22-… (système de freinage, épaisseur), **colonne de gauche = avant, de droite = arrière** ; 550 pages « Adaptable to » rangées par marque (titre en gras taille 11) : 161 titres dont TRW (3 066), Bosch (3 125), WVA (3 208), FMSI, Ferodo, Textar, ATE, Brembo… et les numéros d'origine des constructeurs. **LPR n'y est pas.**
- **Outil** : `node scripts/import_metelli_freins.mjs "<pdf>"` (lecture ≈ 2 min gardée dans `backups/metelli/lecture-….json`, essai à blanc, `--explique=MODELE`, `--ecrire`, `--remplacer`). Rapprochement des voitures : module commun `scripts/lib_voitures.mjs` (même règle que Gates). Ajouts : un code moteur **précis** (« D7F730 », « K9K796 », VW 4 lettres) tolère jusqu'à 8 % d'écart de puissance (Metelli 58 ch / Filtron 54 ch pour la même Clio 1.2 D7F 730), une famille reste à ±2 ch ; en-têtes Metelli → marques Filtron (VOLVO → VOLVO CARS, camions → VOLVO TRUCKS, RENAULT TRUCKS (RVI), DAF TRUCKS…, utilitaires LCV/HCV = marque normale).
- **Importé le 17/11** : **2 951 fiches Metelli** (1 695 plaquettes « système Girling · épaisseur 18 mm », 1 256 disques « Ø 259 mm · ventilé · peint »), stock 0 ; **103 519 liens** voiture ↔ pièce, **69 % reliés aux voitures Filtron** (le reste : surtout camions et versions sans code moteur, gardés avec le nom Metelli) ; remarque = « avant » / « arrière » + « jusqu'à 12/2012 », « avec / sans ABS », « jantes 16 pouces », « avec frein de parking électrique »… ; **9 379 équivalences** : TRW 3 071 et Bosch 3 129 (variantes de marque, chacune son prix et son stock) + WVA 3 179 (numéro européen des plaquettes, pour la recherche et pour relier LPR plus tard). Chaque code TRW / Bosch / WVA renvoie à une seule fiche Metelli. Équivalences = celles **déclarées par Metelli** (« adaptable à »).
- **Pas pris (exprès)** : les ≈ 25 000 numéros d'origine constructeur des freins et les autres marques (Ferodo, Textar…) — la page Commandes charge toutes les équivalences ; à ajouter si l'utilisateur le demande. Les témoins d'usure (SU.…) non plus.
- **Vérifié** : Logan 1.5 dCi K9K 796 = filtres Filtron + distribution Gates + disques 23-0549C / 23-0641C (avant) + plaquettes 22-0120-0 (avant) ; 22-0975-1 = Bosch 0 986 494 697 = TRW GDB2018 = WVA 25738. Base : 182 Mo / 500.
- **Appli** : fiche voiture rangée par famille (Filtres, puis « ⚙ Distribution moteur », « 🛑 Freinage »…), marque affichée pour les pièces hors filtres ; « Metelli » ajouté aux marques de freinage (`FREINAGE_BRANDS`).
- **À faire ensuite (promis)** : numéros d'origine des **kits Graf et Metelli** (catalogues « TIMING BELT KIT GRAF / METELLI April 2024 », 141 pages « Adaptable to OE » chacun) ; LPR (ex. 05P2187) : relier par le WVA quand on connaît le sien.

## 8.36 Kits de distribution Graf et Metelli : numéros d'origine et dents / largeur (17/11/2026, nuit)
- **Demande de l'utilisateur** : « n'oublie pas après de prendre les numéros d'origine des kits, ça va nous servir ». Source : catalogues PDF officiels « TIMING BELT KIT GRAF April 2024.pdf » et « TIMING BELT KIT METELLI April 2024.pdf » (metelligroup.it, 1 822 pages chacun, téléchargés avec l'accord de l'utilisateur). Ils ne citent **aucune** référence Gates / INA / SKF / Dayco : seulement les numéros d'origine (sans nom de constructeur) et les voitures.
- **Outil** : `node scripts/import_kits_graf_metelli.mjs "<GRAF.pdf>" "<METELLI.pdf>"` (essai à blanc, `--ecrire`, `--remplacer` ; lecture gardée dans `backups/metelli/`). Les deux catalogues sont le même contenu (Metelli Group possède Graf) : le kit **Metelli 29-0xxx devient une variante de marque du kit Graf TPxxx seulement si ses voitures sont exactement les mêmes** dans les deux PDF et que le numéro est le même (deux kits Graf peuvent avoir les mêmes voitures : TP104 et TP444) → 396 sur 405 ; les 9 autres restent des fiches Metelli à part.
- **Importé le 17/11** : **414 fiches** `kit_distribution` (405 Graf + 9 Metelli), toutes avec **dents / largeur** dans la case 🦷 (« 119 x 27 » → 119/27) ; **11 685 liens** voiture (77 % reliés aux voitures Filtron ; remarques : « courroie baignant dans l'huile » (BIO), « 2 courroies : … », « avec / sans climatisation ») ; **20 244 numéros d'origine** (marque « OE », 355 kits) + 396 variantes Metelli.
- **Vérifié** : numéro d'origine 9467611180 → kit Graf TP119 (116/25) ; Logan 1.5 dCi K9K 796 → Gates KP25578XSPK, KP25578XS, K025578XS + Graf TP074 (123/27, variante Metelli 29-0074). Base : 192 Mo / 500.
- **À surveiller** : la page Commandes charge toutes les équivalences (≈ 53 000 maintenant) pour reconnaître une réf. d'origine dans une commande WhatsApp → plus lente au chargement ; si l'utilisateur la trouve lente : ne charger que les variantes de marque et chercher les codes d'origine dans la base au moment de lire la commande.

## 8.37 Mode 🚗 voitures / 🚛 camions pour toute l'appli (17/11/2026)
- **Demande de l'utilisateur** : « séparer les produits camions de leurs références des produits voitures pour que ce soit plus léger et facile », puis « deux colonnes pour sélectionner l'un des deux » (capture d'un site de pièces) et « même les ventes, stock, produits, recherche, VIN… affichent le mode sélectionné ». Précision : **les camions sont un projet à court terme, pas vendu aujourd'hui, mais un très bon marché** → rien n'est supprimé, juste caché par défaut.
- **Base** : colonne `products.vehicule` ('voiture' par défaut / 'camion') — `supabase/products_vehicule.sql` **collé par l'utilisateur le 17/11 (capture « vehicule »)**. Classement : `node scripts/classer_vehicules.mjs [--ecrire]` (règle de `classifyKind` : préfixes Filtron camion + majorité de marques poids lourd/bus ; ajouts : FUSO, modèles Mercedes camion/bus Actros, Atego, Axor, Citaro… ; utilitaires Master/Jumper/Sprinter = voiture ; lecture des 380 000 voitures « à la suite » par identifiant, un saut loin dépassait le temps permis). Résultat : **965 camions** (688 Filtron, 260 Metelli, 12 Graf, 5 Gates) / 7 505 voitures. **À relancer après chaque import de catalogue.**
- **Appli** : un seul choix pour toute l'appli (`src/lib/typeVehicule.ts` : gardé sur l'appareil, toutes les pages suivent) ; petit sélecteur 🚗 | 🚛 dans le bandeau du haut (`Header`) + deux gros boutons (`ChoixVehicule`) en Vente et en Réception. Ne chargent que le mode choisi : Vente, Réception (fiches + variantes de marque, filtre `products!inner(vehicule)`), Produits (« Tous » reste possible), Stock, Réappro, Commandes, Étiquettes ; Recherche par référence / recherche rapide ; fiche voiture (VIN, Par marque) : seulement les pièces du mode, avec « N pièces camion cachées : change le mode en haut ». Vérifié : voitures = 7 505 fiches + 6 374 variantes de marque ; camions = 965 + 488.
- **Fenêtres coupées en haut** (signalé par l'utilisateur sur la Réception) : 13 fenêtres de formulaire centrées verticalement passaient au-dessus de l'écran quand elles étaient plus hautes que lui → maintenant elles commencent en haut et défilent (`items-start` + `my-auto`).

## 8.38 Vérification complète après les gros imports + « Parcourir les références » (17-18/11/2026)
- **Demande de l'utilisateur** : « vérifie que tout marche bien et corrige tous les problèmes », puis (capture Gates « Parcourir les références ») « je veux que les références me donnent leur équivalent si je tape une référence qu'on a — j'ai essayé mais ça ne marche pas ».
- **Problèmes trouvés et corrigés** :
  1. **Lectures par pages sans ordre unique** (le plus grave) : Produits et Stock triaient sur `nom_fr` (1 695 fiches « Plaquettes de frein Metelli ») → mesuré : 7 507 lignes mais **7 262 fiches différentes (245 en double, 245 manquantes)**. `loadAll` (`src/lib/pagedFetch.ts`) finit maintenant toujours par un tri sur une colonne unique (`cleUnique`, défaut `id` ; vue `product_vehicles` : `product_id`) ; les 31 autres lectures `.range()` (accueil, bilan, relances, sitemap, stats, clients, rappels, réappro, prospects, tournées, Par marque, VIN) ont `.order("id")`. Vérifié : 7 507 fiches, toutes différentes.
  2. **Recherche VIN / code moteur coupée** : limite fixe de 600-1000 lignes ; depuis les catalogues une voiture a 20-30 lignes (avant 8-10) → « K9K » seul (3 418 lignes), « D4F », « DV6 » donnaient des voitures avec une partie de leurs pièces. Maintenant tout est lu par paquets triés (`lignes()` dans `RechercheVin.tsx`).
  3. **Recherche par référence** : n'affichait que les équivalences avec un prix → TRW, Bosch, numéros d'origine, WVA invisibles. Maintenant : « GDB2018 (TRW) = Metelli 22-0975-1 », toutes les autres marques (surlignage « ← ta recherche »), numéros d'origine / WVA dépliables, bouton **« Mêmes voitures, autre marque »** (pièces de la même catégorie qui vont sur les mêmes voitures, « x / y voitures communes », marqué « à vérifier » : calculé, pas déclaré par un fabricant ; ex. kit Gates → kit Graf). Vérifié : GDB2018 et 0 986 494 697 → 22-0975-1 ; 9467611180 → Graf TP119 (+ Metelli 29-0119).
  4. **Marques mal lues dans les PDF Metelli** (signalé par la fiche publique « TP074 compatible CUPRA Dokker ») : une marque qui commence au milieu d'une page (113 fois dans les kits) ou en haut à droite (pages paires des freins) était prise pour un modèle ou ignorée → Dacia sous CUPRA, Acura et Aixam sous Abarth, MG sous Mercedes. Et un titre de modèle en deux morceaux (« Transit » + « VI Bus (E_ _) 6/94-6/00 ») n'était plus reconnu (21 références perdues dans une 1re correction). Règle finale : morceaux d'une même ligne recollés ; **marque = police du titre de haut de page**, modèle = avec ses dates. **Réimportés le 18/11** : freins 2 951 fiches, **104 314 liens, 77 % reliés à Filtron** (avant 69 %) ; kits **11 927 liens, 98 % reliés** (avant 77 %).
  5. **Suggestions de la Vente** (« même véhicule ») : seulement des pièces **en stock** du mode choisi (sinon envahies par les kits / freins à stock 0).
  6. **Page Produits** : affichage par tranches de 100 (« Afficher 100 de plus ») au lieu de 7 500 lignes avec photo.
  7. **Imports** : équivalences en upsert sans doublon (la liste « déjà là » lue par paquets de 1000 était incomplète → erreur de doublon) ; reprise automatique après coupure réseau (`fetchAvecReprise` dans `scripts/lib_voitures.mjs`, seulement lectures / effacements / upserts « ignorer les doublons »).
- **Reclassement voiture / camion** relancé après les réimports : 7 521 voitures, 951 camions. Totaux au 18/11 : 379 301 voitures ↔ pièces, 54 060 équivalences, base 206 Mo / 500.
- **Pas pu tester en vrai** les pages connectées dans Chrome : le Chrome piloté par Claude n'est pas connecté à FiltroPro (Claude ne tape jamais le mot de passe) → vérifications faites sur la vraie base par scripts + compilation + construction de l'appli ; pages publiques testées en ligne (/catalogue, /tarif, /c/22-0975-1, /c/TP074, sitemap).

## 8.39 Numéros d'origine en Réception / Vente, VIN dans « Par véhicule » (18/11/2026)
- **Signalé par l'utilisateur** (captures WhatsApp) : (1) onglet Recherche → Par véhicule : VIN WDC1641221A451433 → seulement « Mercedes · année probable 2001 » et « 9 véhicules — Mercedes (2008) » ; « j'ai fait des tests, ça ne marche pas » ; (2) Réception d'une boîte **Flag 5801317097** devenue « Nouvelle pièce » (Autres filtrations) → « afficher dans l'historique ou la vente la référence Filtron à côté de la référence ajoutée, pour connaître le filtre » ; (3) « vérifier Databays et s'en inspirer, très bon pour l'huile et l'huile de transmission ».
- **Cause (1)** : « Par véhicule » était l'ANCIENNE recherche (table `vehicules`, quelques voitures saisies à la main ; VIN = marque seulement) ; les vraies données (applications : Filtron + catalogues) n'étaient lues que par « VIN ou code moteur » (Recherche rapide) et « Par marque ». Et chez Mercedes (Europe) le 10e caractère du VIN n'est pas l'année. **Corrigé** : `<RechercheVin />` en haut de « Par véhicule » (Mercedes : type exact 164.122 → ML 320 CDI W164, OM 642.940, filtres OE677/1, PP841/7, K1200A-2X + disques Metelli), ancienne liste repliée (« Ancienne liste ») ; `anneeProbable` (`src/lib/vin.ts`) ne donne plus d'année pour les VIN Mercedes (`SANS_ANNEE` : WDB, WDC, WDD, W1K…).
- **Cause (2)** : le sélecteur d'articles ne cherchait que dans les fiches et les variantes de MARQUE du mode courant ; « 5801317097 » est en base comme numéro d'origine **« IVECO 5801 317097 »** (avec espace) de **Filtron AP085/1** (filtre à air, **camion**, donc caché en mode 🚗). **Corrigé** : `src/lib/origine.ts` (`chercherParOrigine` : motif souple sans espaces + contrôle exact, toutes fiches voitures et camions, cache) ; `ProductPicker` propose « Numéro d'origine : 5801 317097 IVECO = Filtron AP085/1 · 🚛 » (+ « Ce n'est pas ça : nouvelle pièce ») ; en Réception le choix prend la fiche Filtron et crée la **variante de la marque de la boîte** (Flag par défaut) avec la réf. tapée (`choisirParOrigine`) ; en Vente la fiche (même camion) est ajoutée à la liste. Composant `FiltronDe` : « 5801317097 = Filtron AP085/1 » sous la ligne dans l'historique de la Réception et sur les lignes de vente (filtres non Filtron dont la réf. est un numéro d'origine connu).
- **Existant à régler (demande d'accord à l'utilisateur)** : la fiche « Flag 5801317097 » (filtration_autre, stock 3, réception du 17/11 « 5801317097 (Flag)×3 ») devrait devenir la variante Flag de Filtron AP085/1 (stock et réception déplacés).
- **(3) Databays** : introuvable en recherche web (ni monde ni Maroc) → demander le lien ou une capture à l'utilisateur. Piste : l'huile de boîte (manuelle / automatique) par voiture existe dans le guide Liqui Moly déjà utilisé pour l'huile moteur (§8.19).
- **Réglé le 18/11** : avec l'accord de l'utilisateur, la fiche « Flag 5801317097 » est devenue la **variante Flag de Filtron AP085/1** (stock et réception déplacés, ancienne fiche retirée). Databays = **webdatabays.com (HaynesPro)** : photo envoyée par l'utilisateur ; base payante sous licence → on s'inspire seulement de la présentation (§8.40), aucune donnée copiée.

## 8.40 Huile de boîte et liquides par voiture (18/11/2026)
- **Demande** : « Databays est très bon au niveau huile et huile de transmission, s'en inspirer ». Données prises dans le **guide public Liqui Moly** (le même que l'huile moteur, §8.19) — rien de HaynesPro.
- **Où** : fiche voiture (`VoitureCarte`, Recherche → VIN / Par marque / Par véhicule) → rubrique **« Boîte et liquides »** : code de boîte, type (manuelle / automatique / **« Boîte robotisée (DSG) »** pour les semi-automatiques), huile conseillée + norme + litres, et les liquides (**frein, refroidissement, direction assistée**) ; ce qu'on a en stock est signalé.
- **Technique** : table `huiles_boites` (`supabase/huiles_boites.sql`, colonnes `boites` + `fluides` jsonb, SQL collé « sql ok ») ; clés au même format que l'huile moteur (`~MARQUE|MODELE|cyl|E/D|kW` + désignation) ; `boitesDeLaVoiture()`, `nomBoite`, `nomFluide` dans `src/lib/huiles.ts` ; script `scripts/huiles_boites.mjs` (`collecte` reprenable → `lignes` → `envoi`, jamais de ligne remplacée par une vide ; viscosités « 75W », « 70W-75W » bien lues). Relevé élargi aux liquides **en cours** (≈ 10 000 lectures, cache `backups/huiles/boites_brut.json`) ; à la fin : `node scripts/huiles_boites.mjs envoi`.

## 8.41 Les 8 nouveautés inspirées du logiciel « GMP » de dinoun (18/11/2026)
- **Demande** : l'utilisateur a envoyé 6 captures des menus du logiciel de gestion de dinoun → « ce qu'on peut rajouter dans la nôtre » ; « on fait les 8, explique-moi toutes les étapes », « commence par le plus utilisé ».
- **Ordre retenu** (du plus utile au moins utile au quotidien) : 1 Caisse + dépenses · 2 Retours (client / fournisseur) · 3 Échéancier (chèques, crédits en retard) · 4 Rentabilité par article / client / marque · 5 Factures numérotées + avoirs · 6 Inventaire + régularisation · 7 Stock voiture (dépôts + transferts) · 8 Rôles (vendeur sans prix d'achat) + commerciaux + banque.
- **SQL commun** : `supabase/gestion_magasin.sql` (collé « sql ok », 12 tables vérifiées) : depenses, paiements_clients, caisse_journees, retours_clients, compteurs, factures, stock_depots, transferts, inventaires, regularisations, commerciaux, banque_mouvements + colonnes receptions.type (« reception » / « retour »), clients.ice, sales.commercial_id, utilisateurs_autorises.role / nom / commercial_id + fonctions `prochain_numero(type)` (F2026-0001, A2026-0001) et `mon_role()`. RLS `equipe` sur tout (le public ne voit rien).
- **✅ N° 1 — Caisse du jour + dépenses (18/11)** :
  - **Page `/caisse`** (menu « Caisse ») : choix du jour (◀ ▶), **« Tu dois avoir en caisse »** = fond de départ + espèces reçues des clients − dépenses payées en espèces − argent donné aux fournisseurs en espèces (`calculerCaisse`, `src/lib/caisse.ts`). Chèques et virements affichés à part (pas dans le tiroir).
  - **« + Dépense »** : montant, catégorie (essence, repas, téléphone, transport, réparation voiture, loyer, salaire, fournitures, impôts, autre), payée en espèces / banque / chèque, note ; suppression possible. Résumé des dépenses du mois par catégorie.
  - **Clôture du soir** : « J'ai compté … » → écart affiché (+ ou −), gardé dans `caisse_journees` ; le lendemain, le fond de départ proposé = l'argent compté la veille.
  - **Argent reçu noté avec son mode** dans `paiements_clients` : à la vente (« Reçu en » espèces / chèque / virement, voyage avec la vente hors-ligne, clé « vente » = jamais en double), à l'encaissement d'un bon (+ n° du chèque, banque, date d'encaissement → servira à l'échéancier n° 3) et à la modification d'une vente (l'écart). Ne bloque jamais une vente.
  - **Statistiques → Coûts & Bénéfices** : colonnes **Dépenses** et **Net** (= bénéfice − dépenses) par jour / semaine / mois.
  - **Limite** : l'argent reçu avant le 18/11/2026 n'a pas de mode (non compté dans la caisse) ; la caisse est juste à partir du premier jour où le fond est saisi.
- **✅ N° 2 — Retours (18/11)** (`src/lib/retours.ts`) :
  - **Client** : Ventes → bouton **↩** sur un bon (fenêtre `RetourClientModal`) : 1) combien de pièces il rend (au plus ce qui reste du bon, lignes identiques regroupées, « déjà rendu » compté) ; 2) l'argent : **🎁 Avoir** (`clients.avoir` + montant → « Déduire » à sa prochaine vente), **💵 Je lui rends l'argent** (paiement négatif en espèces, clé « retour-<id> » → sort de la caisse du jour), **➖ Déduire de ce qu'il doit** (`sales.montant_paye` augmente, statut payé/partiel ; impossible si le bon est payé ou si le retour dépasse le reste) ; 3) Valider → ligne `retours_clients` d'abord (trace), puis le stock revient (fiche ou variante de marque), puis l'argent. Le bon d'origine n'est jamais modifié ; badge « ↩ −X rendu » sous le total.
  - **Fournisseur** : Fournisseurs → **« Rendre des pièces »** (`RetourFournisseurModal`) : liste de ce qui a été pris chez lui (réceptions − retours, plafonné au stock), recherche, prix d'achat modifiable → ligne `receptions` **type « retour »**, montant et quantités **négatifs** : le stock baisse, la dette (crédit) ou le capital se corrige tout seul ; l'historique affiche « ↩ −X » ; la croix ✕ annule (pièces remises en stock, dette remontée). Le détail ne garde que les lignes vraiment appliquées (coupure réseau). Un retour ne change pas la « source automatique » d'une pièce en Vente.
  - **Statistiques** : les retours clients sont enlevés des ventes, du coût et du bénéfice **le jour du retour**.
- **✅ N° 3 — Échéancier (18/11)** (page `/echeancier`, menu « Échéancier », `src/lib/echeancier.ts`) : 3 tuiles cliquables avec total et urgents :
  - **Chèques à encaisser** : chèques reçus des clients (`paiements_clients` mode chèque, `encaisse = false`), triés par date d'encaissement : « en retard de 3 j » / « aujourd'hui » (rouge), « dans 5 j » (orange). **✓ Encaissé** ; **❌ Rejeté** = le chèque est fermé avec la note ❌, une ligne négative annule le paiement (clé « rejet-<id> ») et le bon redevient « à payer » (rien n'est effacé).
  - **Chèques donnés à couvrir** : avances fournisseur en chèque pas encore débitées (`cheque_encaisse` vide ou faux), par date du chèque ; **✓ Débité** (même bascule que l'historique Fournisseurs).
  - **Crédits clients** : bons pas payés regroupés par client, le plus ancien en haut (rouge > 30 j, orange > 15 j), **Relancer** (WhatsApp, même message que l'accueil, note `derniere_relance`) et **💰 Encaisser** (Ventes → impayés).
  - **Notification du matin** (cron `/api/cron/relances`, point 10) : « 🗓️ Échéancier » quand un chèque client est à déposer (échéance passée ou aujourd'hui) ou qu'un chèque fournisseur passe dans les 3 jours → ouvre `/echeancier`.
- **✅ N° 4 — Rentabilité (18/11)** (Statistiques, bloc « 💹 Rentabilité — ce qui rapporte », `src/components/Rentabilite.tsx`) : par **article** (fiche ou variante « Wa9520 (Wix) »), **client**, **marque** ou **famille** (les 9 familles) ; période ce mois / 3 mois / cette année / tout ; quantités, ventes, bénéfice, **marge %** (rouge < 10 %, orange < 20 %), barre = part du bénéfice total ; tri par bénéfice / ventes / marge ; 15 premières lignes puis « Voir les N ». Coût = `cout_unitaire` figé à la vente, sinon prix d'achat de la variante ou de la fiche ; pièces rendues (retours clients) enlevées de leur ligne ; alerte « N lignes vendues sans prix d'achat : bénéfice surestimé ». Lecture par paquets de 1000 triés par id (`sales!inner` filtré par date).
- **✅ N° 5 — Factures numérotées + avoirs (18/11)** (`src/lib/factures.ts`, `src/lib/imprimerFacture.ts`, page `/factures`, menu « Factures ») :
  - **Créer** : Ventes → bouton **🧾 Facture** sur un bon → numéro suivant **sans trou ni doublon** (`prochain_numero('facture')` → F2026-0001, compteur par année dans `compteurs`, refusé à qui n'est pas autorisé) ; lignes du bon regroupées **moins les pièces rendues** ; désignation « Filtre air — Wix » (type de pièce + marque vendue, pas le nom de fiche qui contient Filtron) ; **prix de vente = TTC** → HT et TVA calculés (taux des réglages, 20 % par défaut) ; client, ICE et adresse figés sur la facture. Un bon = une seule facture (le bouton réimprime la même). Numéro affiché « 🧾 F2026-0001 » sous le total du bon.
  - **Imprimer** : page A4 dans une nouvelle fenêtre (ouverte au clic, avant le réseau, sinon le téléphone la bloque) : en-tête société, « Facturé à » (nom, adresse, ICE), Référence / Désignation / Qté / P.U. HT / Montant HT, Total HT, TVA, **Total TTC**, « Arrêtée la présente facture à la somme de … dirhams » (`montantEnLettres`, testé 0 → 1 000 000), cachet et signature, ICE · RC · IF · patente · CNSS · RIB en bas → « Imprimer / Enregistrer en PDF ». Rendu vérifié sur un exemple fictif.
  - **Avoir** : page Factures → **Avoir** sur une facture → `prochain_numero('avoir')` → A2026-0001 « sur facture F2026-0003 », mêmes lignes ; la facture s'affiche « annulée par A2026-0001 ». **Une facture ne se supprime jamais.** Total facturé de l'année (avoirs déduits).
  - **Mes informations** (page Factures, `reglages` clé « societe ») : raison sociale, activité, adresse, ville, téléphone, e-mail, ICE, RC, IF, patente, CNSS, RIB, mention en bas, taux de TVA ; alerte « à compléter » tant que raison sociale / adresse / ICE / RC / IF manquent. **Fiche client** : case **ICE** (`clients.ice`).
- **✅ N° 6 — Inventaire + régularisation + historique (18/11)** (page `/inventaire`, menu « Inventaire », `src/lib/inventaire.ts`) :
  - **Compter** : « Commencer un inventaire » → feuille = tout ce qui a du stock ≠ 0 dans le mode 🚗/🚛 (fiches + variantes de marque, `articlesEnStock`) ; on tape le nombre compté (écart ✓ / +2 / −1 en couleur), filtre par réf., « seulement les écarts », « ➕ Boîte pas dans la liste » (sélecteur de références, pour une boîte à stock 0 dans l'appli) ; brouillon enregistré 0,7 s après chaque frappe (`inventaires.lignes`, on peut s'arrêter et reprendre) ; résumé compté / écarts / valeur au prix d'achat. **Valider** : pour chaque article compté, écart = compté − stock **au moment de valider** (une vente faite pendant le comptage n'est pas effacée) → régularisation « inventaire » ; ce qui n'est pas compté ne bouge pas. « Abandonner » efface seulement le brouillon. Liste des inventaires faits.
  - **Corriger le stock** (onglet Historique) : quelle boîte (fiche ou variante), − Retirer / + Ajouter, combien, **motif** (casse, perdu, vol, erreur de saisie, échantillon / cadeau, retrouvé, correction), note → stock changé par les fonctions de la base (`decrement_stock` / `decrement_equiv_stock`) puis ligne `regularisations` avec stock avant / après (`corrigerStock`).
  - **Historique d'un article** : réceptions et retours fournisseur (`receptions.lignes`, filtre jsonb « contient » passé en texte JSON), ventes (`sale_items`), retours clients, corrections (motif, avant → après), transferts ; du plus récent au plus ancien, fiche et variantes séparées, colonne « après » recalculée depuis le stock d'aujourd'hui. Accès direct : bouton 🕘 sur chaque fiche de **Produits** (`/inventaire?article=<id>`). Vérifié sur OE667/1 (reçu 24 de dinoun auto le 14/11).
- **✅ N° 7 — Stock voiture (18/11)** (page `/voiture`, menu « Stock voiture », `src/lib/voiture.ts`) :
  - **Principe** : `products.stock` / `equivalences.stock` restent le stock **total** ; `stock_depots` (dépôt « voiture ») dit combien de ce total est chargé → charger / décharger ne change pas le total ; **magasin = total − voiture**. Rien ne change pour les pages existantes (Produits, catalogues, ventes).
  - **Charger la voiture** : sélecteur de références (fiches + variantes de marque du mode 🚗/🚛), quantité plafonnée à ce qui reste au magasin → ligne `transferts` (magasin → voiture, trace) puis `stock_depots` + quantité (`ajusterVoiture`, jamais sous 0, une ligne par pièce et dépôt, doublon refusé par la base).
  - **Décharger** : tout le contenu proposé (baisser ce qu'on garde) → `transferts` voiture → magasin.
  - **Vente en tournée** : case **🚗 Sorti de la voiture** dans le formulaire de vente (visible quand la voiture contient des pièces, choix gardé sur le téléphone) → la vente emporte `depuis_voiture` ; `envoyerVente` (étape 3 bis, drapeau `voitureFaite` = une seule fois, même après coupure) enlève les pièces de la voiture ; ne bloque jamais la vente.
  - Page : nombre de pièces et valeur (prix de vente) dans la voiture, liste avec « magasin N », 15 derniers chargements / déchargements ; les transferts apparaissent aussi dans l'historique d'un article (⇄). Testé sur la base (ajout 5, retrait 2 → 3, doublon refusé, essai effacé).
- **✅ N° 8 — Rôles + commerciaux + banque (18/11)** :
  - **Rôles** (`src/lib/role.ts`) : « admin » = le patron (tout), « vendeur » = vend, encaisse, cherche, fait factures et tournées, mais **ne voit pas** : prix d'achat (Produits : colonne et bouton cachés, pas de modification ni d'ajout de fiche), bénéfices (colonne Bénéfice des Ventes cachée), et les pages `PAGES_PATRON` (Statistiques, Fournisseurs, Caisse, Échéancier, Inventaire, Paramètres, Équipe, Banque) : absentes du menu et « 🔒 Page réservée au patron » si on tape l'adresse (`AppShell`). Rôle lu par `mon_role()` (personne inconnue = admin), gardé sur le téléphone (hors-ligne). **Limite dite à l'utilisateur** : c'est un masquage dans l'appli ; la base protège l'équipe, pas encore chaque colonne de prix (un vendeur bricoleur pourrait lire un prix d'achat par l'API) — à durcir avec une vue sans prix d'achat si un vendeur est embauché.
  - **Équipe** (page `/equipe`, **SQL `supabase/equipe.sql` à coller**) : fonctions réservées au patron `liste_equipe`, `enregistrer_membre` (email, nom, rôle, commercial lié ; impossible d'enlever son propre rôle de patron), `retirer_membre` (jamais soi-même), `est_patron`, `mon_commercial` ; la table `utilisateurs_autorises` reste fermée à l'appli. Aide : créer le compte dans Supabase → Authentication → Add user (même e-mail + mot de passe, Auto confirm). Avant le SQL : la page dit de le coller (PGRST202).
  - **Commerciaux** : nom, téléphone, commission % des ventes, actif ; ventes et commission **du mois** par commercial ; en Vente, choix « Commercial du bon » (celui du compte connecté par défaut, `mon_commercial`) → `sales.commercial_id` (emporté par la vente hors-ligne).
  - **Banque** (page `/banque`, `src/lib/banque.ts`, `banque_mouvements`) : solde (somme des mouvements), entrées / sorties du mois, mouvements à la main (dépôt d'espèces, retrait, virement envoyé, frais, autre / solde de départ). **Notés tout seuls** (`noterBanque`, `lien` = jamais deux fois) : chèque client ✓ encaissé (Échéancier, `paiement:<id>`), chèque fournisseur débité (Échéancier ou bascule dans Fournisseurs, `avance:<id>`, enlevé si remis « pas encore »), virement d'un client (`noterPaiement` mode virement), dépense payée par banque / chèque (`depense:<id>`, enlevée si la dépense est supprimée). Un mouvement automatique ne se supprime pas ici (corriger à sa source). **Caisse** : un dépôt d'espèces du jour sort du tiroir, un retrait y entre (`versBanque` dans `calculerCaisse`).
  - Menu : 22 entrées → la liste défile (`overflow-y-auto`).
- **Les 8 nouveautés sont livrées (18/11/2026).** `supabase/equipe.sql` collé (« sql ok ») et vérifié le 18/11 : 5 fonctions présentes, toutes refusent qui n'est pas le patron (« réservé au patron ») ; équipe actuelle = ventehim@gmail.com (patron). Reste à faire par l'utilisateur : remplir « Mes informations » (Factures : ICE, RC, IF), saisir le solde de départ (Banque) et le fond de caisse (Caisse).

## 8.42 Recherche par référence : toutes les marques, comme sur filtron.eu (18/11/2026)
- **Signalé par l'utilisateur** : « je tape une référence Bosch, Mann… et rien ne s'affiche — pas juste Bosch et Mann, toutes les références » ; « je ne veux pas que les 120 : quand le client me donne une référence, je veux trouver l'équivalent Filtron et les autres, comme sur Filtron » ; exemple **HU7018Z** → « Aucune référence trouvée » alors que la fiche **OE689/2** existe (avec seulement ses numéros d'origine).
- **Diagnostic** (mesuré) : la recherche trouvait bien ce qui est en base, mais la base n'avait les marques concurrentes que pour les 120 réfs vendues (Mann 135, Wix 130, Mahle 258, Purflux 171) ; Bosch seulement pour les plaquettes (Metelli). Sur 26 réfs courantes (Mann, Bosch, Mahle, Purflux, Wix, Fram…), 10 trouvées.
- **Corrigé tout de suite — catalogue Filtron en direct** : relais `/api/equivalence?q=` (`src/app/api/equivalence/route.ts`, recherche officielle « référence correspondante » de filtron.eu, une requête par recherche, réponse gardée 1 jour par Vercel) + `src/lib/equivalenceFiltron.ts` (`equivalentsFiltron` : retrouve la fiche Filtron de l'appli ; `marqueApp` : MANN-FILTER → Mann, KNECHT / « MAHLE (KNECHT/MAHLE) » → Mahle…). Vérifié en ligne : HU7018Z → OE689/2, Bosch 0451103300 → OP537/1, Mann C25114 → AP028, Purflux L330 → OE670, « w 712 » → 108 correspondances.
  - **Recherche → Par référence** : liste « Catalogue Filtron : N correspondance(s) » pendant la frappe (réf. · marque = Filtron X · stock), clic = cette réf. ; les fiches trouvées par le catalogue s'ajoutent aux résultats avec « HU 7018 z (MANN-FILTER) = Filtron OE689/2 · catalogue officiel Filtron » (voitures et camions) ; réf. exacte en premier ; recherche lancée 250 ms après la dernière touche (avant : une par touche, une réponse lente pouvait écraser la bonne).
  - **Vente / Réception** (`ProductPicker`, `chercherParOrigine`) : « Équivalences (autre marque ou numéro d'origine) » dès 4 caractères, base + catalogue Filtron ; en Réception une boîte Mann W 712/75 devient la **variante Mann** (réf. officielle) de la fiche Filtron, pas une variante Flag.
- **En cours — « et les autres marques » sur chaque fiche** : relevé complet du catalogue (`scripts/croisees_filtron.mjs collecte`, par nom de marque + débuts de numéros Bosch, 1 page de 1000 toutes les 8 s, reprenable, `backups/croisees/`) → table **`references_croisees`** (`supabase/references_croisees.sql`, recherche seulement : Vente / Réception restent légères) → `envoi --ecrire`. Ensuite : la fiche (ex. OE689/2) affichera Mann, Mahle, Purflux, UFI, Fram… et la recherche les trouvera même sans réseau vers Filtron.
- **18/11, soir** : SQL `references_croisees.sql` collé (« sql ok »), vérifié (`ref_norm` : « Hu 70-18 z » → HU7018Z). Affichage livré : la recherche (Recherche, Vente, Réception) interroge la copie locale (`croiseesLocales` : `ref_norm` commence par la saisie) ET le catalogue en direct (`equivalencesToutes`, sans doublon) ; chaque fiche de Recherche montre **« Autres marques (N) · catalogue Filtron »** (`autresMarques`, 8 puis « Voir les N », la réf. tapée surlignée). Premier import : 9 887 correspondances (98 % reliées à une fiche) ; OE689/2 → Mann HU 7018 z, Mahle OX 1034D, OX 1145D… Le relevé continue (Purflux, Mecafilter, UFI, Fram, Hengst, Champion, Misfat, Bosch…) puis `envoi --ecrire` à nouveau (sans doublon).
- **19/11 : relevé TERMINÉ et envoyé** — **81 269 correspondances** en base (99 % reliées à une fiche) : Bosch 7 357, Mahle 5 029, Champion 4 009, Japanparts 3 899, Wix 3 416, Fram 3 393, Purflux 2 994, CoopersFiaam 2 982, Mecafilter 2 877, Hengst 2 858, Mann 2 801, UFI 2 801, AMC, Sofima, Tecnocar, Misfat, Alco, Febi, Blue Print, Valeo, Hifi, Ashika, Meyle, Coopers, Delphi, Jakoparts, Donaldson, Fleetguard, Nipparts, Baldwin. Contrôle sur 20 réfs courantes : **19/20 trouvées directement dans la base** (avant : 10/26) ; la dernière (SH 4048) passe par le catalogue en direct. La recherche « BOSCH » touche le plafond de 10 000 du catalogue, mais les débuts de numéros Bosch (0 986, F 026, 0 450, 0 451, 1 457, 1 987, F 000) ont été relevés à part. Pour une mise à jour : effacer `backups/croisees/etat.json`, relancer `collecte` puis `envoi --ecrire` (sans doublon).

## 8.43 Équivalences d'une plaquette données par l'utilisateur : TRW GDB1956 (18/11/2026)
- **Demande** : capture d'un catalogue (liste « APEC : PAD1902… BREMBO : P85126… LPR : 05P2067… ») → « ajoute ces références à la plaquette GDB1956 ».
- **Fait** : GDB1956 (TRW) est sur la fiche **Metelli 22-0950-0K** ; **72 équivalences ajoutées** recopiées telles quelles (Apec, ATE, Bendix, Blue Print, Bosch, Brembo, Delphi, Febi, Ferodo, Girling, Hella, ICER, Jurid, Lpr, Mintex, Pagid, Raicam, Remsa, Roadhouse, Textar, Trusting, TRW GDB2143 / GDB1956BTE, Valeo, SBS) → la fiche a 75 équivalences ; vérifié : P85147, FDB4433, 05P2067, T2239, 2568303, 8DB355020191 → 22-0950-0K. GDB2143 était déjà sur la fiche voisine 22-0950-0 (même plaquette sans « K ») : elle est maintenant sur les deux, comme le dit la liste.
- **Marques de freinage ajoutées** (réglage « marques_filtres », métier freinage) : Apec, Blue Print, Girling, Pagid, Raicam, Remsa, Roadhouse, Trusting, SBS → de vraies variantes (prix / stock à la réception).
- **Outil réutilisable** : `node scripts/ajouter_equivalences.mjs <réf. de la fiche ou d'une équivalence> <liste.json> [--ecrire]` (liste = { "MARQUE": ["réf", …] }, essai à blanc d'abord, jamais de doublon) ; la liste de GDB1956 est gardée dans `backups/equivalences_ajoutees/GDB1956.json`.

## 8.44 Fiche voiture : huile de boîte en ligne, référence TRW pour les freins (18/11/2026)
- **Retour de l'utilisateur** (test VIN) : « ça marche très bien, sauf qu'il manque l'huile de boîte, et c'est mieux de montrer les références TRW des plaquettes et disques à la place de la référence Metelli ».
- **Huile de boîte** : la table `huiles_boites` était VIDE (l'envoi attendait la fin du relevé). Lignes refaites depuis le relevé en cours (`huiles_boites.mjs lignes` puis `envoi`) : **5 314 lignes** (5 191 avec une huile). Vérifié : Logan 1.5 dCi 75 ch → JH3 / JR5 75W-80 2,8 L ; Sandero, Peugeot 301, C-Elysée, 208 (24/25), i10 (16/18), Classe C (16/25) OK. Renault, VW, Toyota… arrivent à la fin du relevé (ordre alphabétique des marques) → refaire `lignes` + `envoi` (upsert, sans doublon).
- **Freins en référence TRW** (`VoitureCarte`) : pour chaque plaquette / disque, les réf. TRW de la fiche (`equivalences` marque TRW, les plus courtes d'abord, 2 au plus) en gros, et « = Metelli 22-0950-0K » en petit dessous ; en-tête « · réf. TRW ». Sans réf. TRW : la réf. Metelli reste. Couverture : **2 469 / 2 952 plaquettes et disques (84 %)**.

## 8.45 Pompes à eau et kits + pompe Airtex, catalogue officiel (19/11/2026)
- **Demande** (après un test VIN) : « il manque la courroie d'accessoires ; rajoute la référence pompe à eau, la référence Airtex s'il existe » + lien airtexautomotive.it.
- **Source** : airtexautomotive.it (site de **Metelli S.p.A.**, qui a repris Airtex en 2025) → Support → Catalogues → « Water Pumps & Timing Belt Kit », **WATER-PUMPS-AIRTEX-GENNAIO-2026.pdf** (18,9 Mo, 4 789 pages ; téléchargé à la demande de l'utilisateur, gardé dans le dossier temporaire de la session). Même mise en page que les catalogues Metelli/Graf. Pas de table d'équivalences (page « Adaptable to » vide) : seulement voiture → pièce.
- **Import** : `node scripts/import_airtex_pompes.mjs "<PDF>" [--ecrire] [--remplacer]` (lecture en cache `backups/airtex/`) → **868 fiches Airtex** stock 0 : **629 pompes à eau WPA-…** (`pompe_eau`) et **239 kits distribution + pompe WPK-…** (`kit_distribution_pompe`, 238 avec dents/largeur) ; **37 899 liens voiture**, 70 % reliés aux voitures Filtron (code exact 38 091 lignes, famille 1 674) ; remarques en français (à partir de / jusqu'à, roulement renforcé, courroie 123 dents × 27 mm, réf. 24-xxxx du catalogue, carter arrière, thermostat). `classer_vehicules.mjs --ecrire` : 847 voitures, 21 camions. Vérifié : Logan 1.5 dCi K9K 892 → pompe WPA-1915 (roulement renforcé) + kit WPK-191501 ; K9K 790 → WPA-1746. Affiché dans la rubrique « Distribution » de la fiche voiture.
- **Courroie d'accessoires** : absente car les PDF Gates téléchargés = distribution seulement. Sur navigates.gates.com, cocher **« Système d'entraînement auxiliaire »** (Micro-V : courroies, kits, galets d'accessoires) et **« Système de refroidissement »** (pompes à eau). **Continental** : pas de PDF courroies (catalogue en ligne TecAlliance seulement, données sous licence, non recopiées) → rappel du cron arrêté (`reglages.catalogue_continental_importe`).
- **Huile de boîte terminée** : relevé complet (8 679 versions) → **7 741 lignes** (7 530 avec une huile) ; contrôle sur 10 modèles courants : **80 %** des versions (Clio 17/20, Golf 17/20, Yaris 16/20, 208 19/20, Fiesta 19/20, Picanto 17/20, Accent 16/20, Classe C 14/20, Logan 13/20, Punto 12/20).

## 8.46 Fiche voiture : distribution et freinage rangés par type (19/11/2026)
- **Demande** : « rajoute la poulie tendeur comme les filtres, kits, huile et frein dans la recherche VIN — elle est dans les catalogues Gates des kits, et aussi la courroie seule ».
- **Constat** : les données étaient là (Logan 1.5 dCi K9K 796 : kit Gates K025578XS, **courroie seule 5578XS**, **galet tendeur T43014**, kits + pompe Gates/Airtex, pompe Airtex WPA-1746, kit Graf TP074) et la recherche VIN les chargeait, mais la rubrique « Distribution » les montrait en une seule liste sans titre (8 à 10 pièces depuis l'import Airtex).
- **Fait** (`VoitureCarte`, `SOUS_TYPES`) : un titre par type avec le nombre — **Kit de distribution · Kit de distribution + pompe à eau · Courroie de distribution seule · Poulie tendeur / galet enrouleur · Pompe à eau · Chaîne · Kit courroie d'accessoires · Courroie d'accessoires · Poulie** ; freinage : **Plaquettes · Disques**. Un galet affiche son vrai nom (« Galet tendeur de distribution », « Galet enrouleur… », « Amortisseur de vibrations… ») : `nom_fr` ajouté à `COLS` / `ProdLite` (`src/lib/voitures.ts`).
- La poulie tendeur de la **courroie d'accessoires** viendra avec les PDF Gates « Système d'entraînement auxiliaire ».
- **Retour de l'utilisateur** (capture : pompes Airtex WPA-1917 / WPA-1824 + chaîne Gates CHK1065, « les tendeurs et la courroie seule ne s'affichent pas ») : voiture = **Mercedes Classe E W211 280/320 CDI V6, OM 642** = moteur **à chaîne** → Gates ne donne que le kit chaîne (chaîne + tendeur + patins), pas de courroie ni de galet de distribution : normal. Ajouté sous « Chaîne de distribution » (quand la voiture n'a ni courroie, ni kit, ni galet) : « Moteur à chaîne : pas de courroie ni de galet de distribution. Le kit chaîne contient la chaîne, le tendeur et les patins. » (507 versions concernées). Ce qui manque à ces voitures = la courroie d'accessoires et son tendeur (PDF Gates « Système d'entraînement auxiliaire »).

## 8.47 Pub réseaux hebdomadaire — routine cloud (19/11/2026)
- Kit publicitaire créé pour **OP540/1** (filtre à huile Filtron, Renault Clio 1.5 dCi) — 6ᵉ produit traité après oe667-3, oe688-3, ap071-7, golf-7-4-filtres, oe688-1. Référence et prix (30 MAD) sourcés dans `supabase/data_only.sql` / `supabase/filtron_inserts.sql`, équivalences dans `supabase/equivalences.sql` — aucune invention.
- **Point de vigilance corrigé en relecture** : le brouillon du sous-agent affirmait à tort qu'OP540/1 est « 1 seul filtre pour 6 voitures » (Clio/Megane/Logan/Sandero/Duster/Kangoo). En réalité OP540/1 à OP540/5 sont **5 références Filtron distinctes**, une par groupe de modèles (confirmé par des équivalences Mann/Mahle/Purflux différentes entre OP540/1 et OP540/3 dans `supabase/equivalents_mann_wix.sql` / `equivalents_mahle_purflux.sql`). Kit et affiche réécrits pour rester exacts : OP540/1 = Clio, mention de la gamme complète (OP540/2 à /5) sans jamais dire qu'une seule réf irait sur les 6 voitures.
- Fichiers : `docs/pub/op540-1.md` + `docs/pub/op540-1-affiche.html` (affiche 9:16 autonome, charte FiltroPro).
- Reste à faire côté utilisateur : filmer les plans, monter dans CapCut, exporter l'affiche en image, publier jeudi/vendredi/samedi.

## 8.48 Photos des pièces : catalogues officiels + dessins par type (19/11/2026)
- **Demande** : « pour les photos des chaînes, pompes et freinage on doit retravailler » (appareil photo partout sur la fiche voiture), puis « 2 » = un dessin par type pour ce qui n'a pas de photo.
- **Photos découpées dans les catalogues PDF officiels** (`scripts/photos_catalogues.mjs "<PDF>" <Airtex|Graf|Metelli> [--pages=a-b] [--ecrire]`) : page rendue (pdfjs + @napi-rs/canvas, échelle 3), chaque image repérée par sa position (matrice suivie à la main) et rattachée à la réf. écrite juste dessous, découpée et réduite (sharp, JPEG 600 px) dans `backups/photos_catalogue/<marque>/`, puis envoyée dans le stockage Supabase `produits/catalogue/<marque>/<réf>.jpg` et mise dans `products.image_url` **seulement si la fiche n'a pas déjà une photo** (3 essais par envoi). **Bilan (19/11)** : **Airtex 838 fiches** sur 868 (pompe seule / kit complet : pompe, galet, courroie, joint ; 2 passages, coupure réseau au 1er) · **plaquettes Metelli 1 132 fiches** (dessin technique avec cotes, pages 5266-5600 du catalogue freins) · **kits Graf 405 / 405** · kits Metelli 9 fiches (les autres kits Metelli sont des variantes des fiches Graf). Environ **2 380 fiches** ont désormais une vraie image. **Gates** : aucun visuel de pièce dans leurs PDF.
- **Dessins par type** (`illustrationPiece` dans `src/lib/filterPhotos.ts`, utilisé par `FilterImage` avant l'appareil photo / le logo) : kit de distribution, kit + pompe, courroie dentée, galet tendeur, chaîne, pompe à eau, courroie d'accessoires (Poly-V), kit d'accessoires, poulie, plaquette, disque — même fond crème et couleurs que l'appli. Une vraie photo (catalogue ou prise par l'utilisateur) passe toujours avant.

## 8.49 Citroën Evasion (VIN VF7AFRHWB12846571) : freins « absents », huile de boîte (19/11/2026)
- **Signalé** : « la Citroën ne m'a pas affiché huile de boîte / frein » (capture du bas de la fiche : huile moteur DW10ATED + kit). Voiture retrouvée par la mémoire des VIN : **Evasion (Synergie) 94-02, 2.0 HDi 109 ch, « DW10 ATED »**.
- **Freins** : présents (calcul de l'appli rejoué : plaquettes Metelli 22-0178-1K, 22-0072-3, disques 23-0338, 23-0337), mais placés après **21 pièces de distribution** → passaient inaperçus. **Corrigé** (`VoitureCarte`) : 2 pièces par type (en stock, puis avec prix, d'abord) + bouton « + N autres ».
- **Huile de boîte** : l'Evasion n'était pas dans les modèles relevés du guide Liqui Moly (liste `CIBLES` de `scripts/huiles_releve.mjs`) ; l'huile moteur s'affichait car trouvée par le code moteur. **Liste élargie** aux anciens modèles courants : Citroën Evasion, Xantia, ZX, C6, C8 · Peugeot 309, 605, 607, 806, 807, 1007, 4007, 4008 · Renault 19, 21, Safrane, Espace, Modus · Fiat Ulysse, Marea, Stilo, Brava, Seicento, Idea, Multipla · VW Lupo, Fox, Scirocco, Eos, LT · Opel Kadett, Omega, Tigra, Agila, Frontera · Nissan Patrol, Primera, Maxima → relevé relancé (`huiles_releve.mjs cles <Marque> --relire --envoi`, puis `huiles_boites.mjs collecte · lignes · envoi`). **Noms différents** : « Dispatch » = « Jumpy », « Relay » = « Jumper », « Synergie » = « Evasion » (+ Expert Tepee, Grande Punto, Grand Scénic) — `ALIAS_MODELE` dans `clesVoiture` (`src/lib/huiles.ts`).
- **22/11 : vérifié et livré** — le relevé des boîtes était **bloqué depuis le 19/11 9 h 48** (une demande au guide sans réponse, pas de délai maximum) : processus arrêté, **délai de 30 s par demande** ajouté dans `huiles_boites.mjs` et `huiles_releve.mjs`, option `collecte --filtre=<modèle>` (lecture rapide d'un modèle). Guide élargi : Citroën 640 versions (+51 lignes huile moteur), Peugeot 749 (+52), Renault 776 (+63), Fiat 506 (+64), VW 1 779 (+58), Opel 739 (+35), Nissan 354 (+28). Boîtes : **7 821 lignes**. **Evasion 2.0 HDi** (clé ~CITROEN|EVASION|2.0|D|80) : boîte manuelle **ML5T 75W-80 1,8 L** ou automatique Auto-Active 4 rapports, + liquides (frein, direction assistée, refroidissement) → rubrique « Boîte et liquides » affichée. Fin du relevé faite le 22/11 : **8 151 lignes** d'huile de boîte en base (7 927 avec une huile), anciens modèles compris. **À noter** : le robot de prospection lancé le 19/11 à 9 h 30 (`scrape_prospects_osm.mjs`, tâche Windows) tournait encore le 22/11 (bloqué) — non arrêté par Claude (programme de l'utilisateur), à arrêter dans le Gestionnaire des tâches si besoin.

## 8.50 « Mon stock » : combien il reste, au chiffre près (22/11/2026)
- **Demande** : « je veux qu'il m'affiche combien il reste en stock, je ne sais pas le chiffre exact des filtres ».
- **Page `/mon-stock`** (menu « Mon stock », lecture seule) : tout ce qui a du stock — fiches ET variantes de marque (Wix, Mann, Flag… qui ont leur propre stock, oubliées par « Saisie stock »), voitures et camions (🚛). En haut : **total de pièces**, nombre de références, valeur au prix de vente (et au prix d'achat pour le patron), pièces dans la voiture ; boutons par famille ; cases par type (Filtres à huile 447, Filtres à air 114…) ; liste (réf., marque, « = Filtron … » pour une variante, quantité en vert / orange ≤ 2 / rouge négatif, valeur, lien historique), recherche, tri (quantité, référence, valeur), Imprimer. Stock négatif signalé (→ Inventaire). Corriger un chiffre = Inventaire ou « Corriger le stock » (motif), jamais ici.
- **Accueil** : la case « Produits » (nombre de fiches du catalogue, ≈ 9 000, inutile) devient **« En stock · N réf. — X pièces »** → `/mon-stock`.
- **Chiffres du 22/11** : **622 pièces sur 43 références** (filtres à huile 447, à air 114, à carburant 47, habitacle 1, huile 8, kits 2, plaquettes 2, courroie d'accessoire 1) ; **2 références en stock négatif** à recompter.

## 8.51 Marchandise d'avant (notée dans le cahier) : dans le stock sans double solde (22/11/2026)
- **Demande** : « j'ai déjà de la marchandise dans la voiture, notée avant dans le cahier, je ne sais pas combien ; comment la faire entrer dans le stock et la vendre sans bouger le capital / la dette dinoun » puis « compte-la pour dinoun : je l'ai déjà notée dans le cahier, si je la renote ce sera un double solde ».
- **Entrée** (Stock voiture → **📒 Marchandise d'avant (cahier)**, `ajouterStockAvant` dans `src/lib/voiture.ts`) : on compte les boîtes, on tape les quantités (on peut compléter plus tard), on choisit **à qui elle est** (dinoun par défaut ; ou un autre fournisseur ; ou « à moi ») et si elle est dans la voiture. Le stock monte par une correction motif **« 📒 Stock d'avant (cahier) »** (`corrigerStock`, motif ajouté à `MOTIFS`) — **aucune réception** → ni la dette dinoun ni le capital ne bougent (pas de double solde). Dépôt `avant:<fournisseur>` (`stock_depots`) = combien il en reste et à qui ; + dépôt « voiture » ; trace `transferts` cahier → voiture.
- **Vente** (`/ventes`) : tant qu'il reste de la marchandise d'avant pour une pièce, la ligne prend **le fournisseur à qui elle est** (bouton « 📒 cahier · dinoun », auto) → le camion « mettre de côté » compte ce qu'on doit à dinoun ; la vente emporte `stock_avant` = le dépôt, et `envoyerVente` (étape 3 ter, drapeau `avantFait`) le fait baisser une seule fois. Quand il n'en reste plus, la source redevient normale (dernière réception). Un tap sur dinoun / filtropro force une autre source.
- La page Stock voiture rappelle « il reste N pièce(s) de la marchandise d'avant ».
- **22/11, précision de l'utilisateur** : « même des références ajoutées avant en Réception sont aussi dans la voiture ». → La fenêtre affiche pour chaque réf. **« déjà N dans l'appli (réceptions) : n'ajoute que les boîtes du cahier en plus »** et rappelle : boîtes **déjà saisies en Réception** → **Charger la voiture** (stock et dette inchangés) ; boîtes **seulement dans le cahier** → Marchandise d'avant.

## 8.52 OE640/2 introuvable dans « Mon stock » + menu simplifié (22/11/2026)
- **Signalé** : réception du 07/11 « OE640/2×38, Wl7009 (Wix)×22 » mais « Mon stock » ne montrait que le Wix (19).
- **Cause** : la réception a été saisie le **07/11 à 20 h 49**, juste avant la remise à zéro du démarrage (§8.7), qui a remis à 0 les **fiches** (products.stock) mais pas les **variantes** (equivalences.stock) → le Filtron est passé de 38 à 0 sans trace (déjà 0 dans la plus ancienne sauvegarde, 14/11) ; le Wix est juste (22 − 3 vendus).
- **Contrôle complet** (stock attendu = réceptions − ventes ± corrections ± retours, comparé au stock réel, 51 articles) : **2 écarts seulement** — OE640/2 (attendu 38, réel 0) et Flag DO1801 (attendu 0, réel −1, aucun mouvement ne l'explique). **Corrigés par correction tracée** (motif « correction », note avec la raison, visibles dans l'historique) : **OE640/2 → 38**, **DO1801 → 0**. FANFARO 10W40 5L à −3 (entrées 17/11 ×1 + 18/11 ×12 = 13, sortie 19/11 bon de mouiz ×16) : **l'utilisateur avait oublié la quantité le 17/11 (8, pas 1)** → réception du 17/11 corrigée à **×8, 1 544 MAD** (193 → 1 544 : la dette dinoun monte de 1 351 MAD, marchandise réellement prise), stock **−3 → 4** (20 reçus − 16 vendus).
- **Menu simplifié** (`src/components/Sidebar.tsx`) : **« Saisie stock » retirée** (page gardée à l'adresse /stock ; le stock bouge par Réception / Vente / Retour et se corrige dans Inventaire avec un motif). En haut, le quotidien : Accueil, Recherche, Ventes, Fournisseurs, Mon stock, Clients, Caisse, Stock voiture, Tournées ; le reste sous **« Plus… »** (replié, ouvert tout seul sur une de ces pages, choix gardé sur l'appareil) : Produits, Réappro, Étiquettes, Catalogues, Commandes, Rappels, Échéancier, Factures, Inventaire, Banque, Équipe, Statistiques, Prospects. Rien n'est supprimé.

## 8.53 Inventaire au scanner (22/11/2026)
- **Demande** : « je dois compter les filtres pour bien connaître le stock exact ».
- **Fait** (`/inventaire`, onglet Compter, inventaire en cours) : bloc **« Compter au scanner »** — **caméra du téléphone** (`BarcodeScanner`, retour en direct « ✓ OE640/2 : 12 comptés (appli 38) ») ou **douchette** (champ + Entrée) ; **chaque boîte scannée = +1** sur sa ligne (fiche par code-barres ou référence, sinon variante de marque par le code-barres de sa boîte) ; un article absent de la feuille y entre tout seul. **Boîte inconnue** → fenêtre « c'est quelle référence ? » : on choisit la réf. (Filtron, Flag, Wix…), la boîte est comptée **et le code est retenu** sur la fiche ou la variante (seulement si elle n'en avait pas) → la suivante est reconnue toute seule. Brouillon sauvé à partir de l'état le plus récent (plusieurs scans rapides de suite sans perte, `planifierSauvegarde`).
- **État des codes-barres (22/11)** : 41 réf. en stock, **12 avec code-barres (398 pièces, surtout Filtron)**, 29 sans (198 pièces, surtout Flag) → elles seront apprises au premier scan pendant l'inventaire.

## 8.54 Un seul stock : la voiture (22/11/2026)
- **Demande** : « pas bien compris (magasin / voiture) ; pour simplifier, un seul stock voiture : mets-y toutes les références reçues (marchandise prise) pas encore vendues, et moi j'ajouterai les références exactes du cahier après les avoir comptées ».
- **Fait** : réglage `reglages.stock_unique` = **vrai** (`lireStockUnique` / `choisirStockUnique` dans `src/lib/voiture.ts`). En mode « un seul stock », **Stock voiture = tout le stock** (fiches + variantes de marque, quantité > 0 : tout ce qui a été reçu et pas vendu), sans « Charger » ni « Décharger », sans colonne magasin ; bouton principal **📒 Marchandise d'avant (cahier)** (boîtes du cahier, à dinoun, sans double solde, sans dépôt voiture) ; réception ajoute, vente enlève, tout seul. Lien « J'ai aussi un magasin » pour revenir au mode magasin + voiture (dépôts), et « Un seul stock » pour revenir.
- **Prochaine étape de l'utilisateur** : compter la voiture → boîtes du cahier en Marchandise d'avant ; pour vérifier les autres : Inventaire au scanner.
- **Fa182 (Flag) = Filtron AP133/5 à −5** (entrées 14/11 ×20 + 18/11 ×12 = 32 ; ventes Habibati 15/11 ×20 + 22/11 ×17 = 37) : « remets-le à 0, peut-être que je l'avais déjà » → correction **+5, motif « 📒 Stock d'avant (cahier) »** (dette inchangée), stock **0**.

## 8.55 Stock voiture : même présentation que « Mon stock » (22/11/2026)
- **Demande** (capture de Mon stock : familles, cases Filtre huile 460 / Filtre air 87…) : « fais-moi ça pareil dans Stock voiture, ça me facilite les recherches ».
- **Fait** : le contenu de « Mon stock » devient le composant partagé **`src/components/StockDetaille.tsx`** (titre au choix) ; `/mon-stock` = en-tête + composant ; **Stock voiture** (mode un seul stock) = boutons (📒 Marchandise d'avant) + le même composant titré « Dans la voiture » (rechargé après un ajout) → familles, cases par type, recherche, tri, Imprimer, historique par ligne, stock négatif signalé. Mode magasin + voiture : l'ancienne liste reste.

## 8.56 « À reprendre » : racheter ce qui a été vendu (22/11/2026)
- **Demande** : « les références que j'ai vendues, je dois les reprendre à nouveau : comment gérer plus facilement ». La page Réappro partait du catalogue entier (milliers de fiches à 0).
- **Page `/a-reprendre`** (menu du quotidien « À reprendre », `src/lib/aReprendre.ts`) : chaque article **vendu** sur la période (7 j, 14 j, 30 j, depuis le début) — fiche Filtron… ou variante Flag, Wix… — avec vendu, ce qui reste, dernière vente, et une **quantité proposée = vendu − reste** (modifiable, case à cocher) ; rangé **par fournisseur** (celui de la dernière réception de l'article, sinon le fournisseur à crédit) avec le total en pièces et en MAD (prix d'achat) ; « Voir aussi celles qui ont encore du stock ». Boutons par fournisseur : **Commande WhatsApp** (liste « • Fa182 (Flag) × 37 », au numéro du fournisseur) et **J'ai reçu → Réception** : les lignes cochées sont gardées sur le téléphone (`fp_reception_prefill`) et la Réception s'ouvre **déjà remplie** (fournisseur, références, marques, quantités, prix) → vérifier, Enregistrer.
- **Commande WhatsApp toujours à Reda (dinoun)** (demande du 22/11) : numéro de la fiche du fournisseur à crédit (dinoun auto, 0666 90 94 99), message « Salam Reda 👋 … », bouton par fournisseur « Commande à Reda » et bouton **« Tout commander à Reda (dinoun) »** (toutes les lignes cochées en un seul message).
- **Réf. Filtron toujours montrée** (demande du 22/11 : « le fournisseur se base sur Filtron ») : dans À reprendre et Mon stock / Stock voiture, une autre marque s'affiche « Fa182 Flag = Filtron AP133/5 » sur la même ligne ; le message WhatsApp à Reda met la **réf. Filtron d'abord** : « • AP133/5 (Filtron) = Flag Fa182 × 37 ».
- **Chiffres du 22/11 (14 j)** : 27 réf. vendues, **14 à reprendre** (Fa182 Flag 37, OP643/3 24, FANFARO 10W40 20, PEMKO 10W40 16, fa028 Flag 16, OE674/5 12, Castrol 5W30 8, Fanfaro 15W40 8…).

## 8.57 Vente : la référence en stock d'abord (22/11/2026)
- **Constat** (stock exact demandé par l'utilisateur) : **AP149/10 à −10** — vente du 22/11 18 h 36 à Habibati « 10 × AP149/10 à 32 MAD », jamais reçue, alors que **fa943 (Flag) = Filtron AP149/1** avait 10 boîtes jamais vendues. L'utilisateur confirme : « je voulais Flag ». **Ligne de vente corrigée** (produit AP149/1, variante fa943, coût 22 MAD), stock AP149/10 −10 → **0**, fa943 10 → **0**.
- **Règle demandée** : « s'il n'existe qu'une référence dans le stock, il sélectionne la référence existante ; s'il y a d'autres marques, je sélectionne ». **Fait** (`ProductPicker` option `preferStock`, utilisée en Vente ; variantes chargées avec leur `stock`) : dans la liste, **ce qui est en stock passe en premier** avec un badge « stock N » (vert) / « stock 0 » ; si on touche une réf. **à 0** alors qu'**une seule** réf. de la liste est en stock → « « AP149/10 » n'est pas en stock. Tu voulais fa943 (Flag) = Filtron AP149/1 (10 en stock) ? » (OK = la prendre) ; plusieurs marques en stock → l'utilisateur choisit. La Réception n'est pas touchée (recevoir une réf. à 0 est normal).

---

## 8.58 Pub réseaux hebdomadaire — routine cloud (26/11/2026)
- Kit publicitaire créé pour **OE648/7** (filtre à huile Filtron, BMW Série 3 diesel 316d/318d/320d, moteur N47) — 7ᵉ produit traité après oe667-3, oe688-3, ap071-7, golf-7-4-filtres, oe688-1, op540-1. Référence et prix (achat 23 MAD / vente 39 MAD) sourcés dans `supabase/new_refs.sql` (ligne 165), compatibilité dans `supabase/compat_new.sql` (lignes 32-33), équivalences dans `supabase/equivalents_mahle_purflux.sql`, `equivalents_mann_wix.sql`, `equivalents_mecafilter.sql` — aucune invention.
- Angle : qualité-garantie + prix juste (« ta BMW mérite la pièce juste, pas le prix concession »).
- Fichiers : `docs/pub/oe648-7.md` (angle, scénario vidéo 9:16 FR+darija, variantes TikTok/Story, post FR+darija, hashtags, plan de publication) + `docs/pub/oe648-7-affiche.html` (affiche 9:16 autonome, charte FiltroPro).

---

## 8.59 Pub réseaux hebdomadaire — OE640/1 (03/12/2026)
- Kit publicitaire créé pour **OE640/1** (filtre à huile Filtron, Volkswagen Golf VI/VII et Polo V/VI 1.6 TDI diesel) — 8ᵉ produit traité après oe667-3, oe688-3, ap071-7, golf-7-4-filtres, oe688-1, op540-1, oe648-7. Référence et prix (achat 20 MAD / vente 34 MAD) sourcés dans `supabase/new_refs.sql` (ligne 164), compatibilité dans `supabase/compat_new.sql` (ligne 30, croisée avec `new_refs.sql` lignes 64/69/73/75 pour Golf VI/VII et Polo V/VI), équivalences dans `supabase/equivalents_mahle_purflux.sql`, `equivalents_mann_wix.sql`, `equivalents_mecafilter.sql` — aucune invention. Seat/Skoda cités dans le nom produit mais non confirmés en base : présentés uniquement comme info générale dans le kit, pas comme compatibilité.
- Angle : prix choc + confiance (« la Golf ou la Polo diesel la plus vendue au Maroc, le filtre qu'elle mérite au prix qu'elle mérite »).
- Fichiers : `docs/pub/oe640-1.md` (angle, scénario vidéo 9:16 FR+darija, variantes TikTok/Story, post FR+darija, hashtags, plan de publication) + `docs/pub/oe640-1-affiche.html` (affiche 9:16 autonome, charte FiltroPro).

---

## 8.60 Pub réseaux hebdomadaire — PS979 (17/12/2026)
- Kit publicitaire créé pour **PS979** (filtre à carburant Filtron, diesel 1.6 HDi/BlueHDi, Peugeot 208 I / 2008 I / 308 II / 3008 II et Citroën C4 II / C-Elysee) — 9ᵉ produit traité après oe667-3, oe688-3, ap071-7, golf-7-4-filtres, oe688-1, op540-1, oe648-7, oe640-1. Référence et prix (achat 21 MAD / vente 36 MAD) sourcés dans `supabase/new_refs.sql` (ligne 183), compatibilité dans `supabase/compat_new.sql` (lignes 72-76) — aucune invention.
- Angle : qualité-garantie + prévention (« le petit filtre qui évite la grosse panne d'injection »).
- Fichiers : `docs/pub/ps979.md` (angle, scénario vidéo 9:16 FR+darija, variantes TikTok/Story, post FR+darija, hashtags, plan de publication) + `docs/pub/ps979-affiche.html` (affiche 9:16 autonome, charte FiltroPro).

---

## 8.61 Pub réseaux hebdomadaire — AP029/1 (31/12/2026)
- Kit publicitaire créé pour **AP029/1** (filtre à air Filtron, Peugeot 206 1.1/1.4/1.6/1.9D) — 10ᵉ produit traité après oe667-3, oe688-3, ap071-7, golf-7-4-filtres, oe688-1, op540-1, oe648-7, oe640-1, ps979. Référence et prix (achat 12 MAD / vente 20 MAD) sourcés dans `supabase/filtron_inserts.sql` — aucune invention.
- Angle : prix choc + voiture populaire (« la 206, la voiture la plus répandue au Maroc — et son filtre à air à prix choc »).
- Fichiers : `docs/pub/ap029-1.md` (angle, scénario vidéo 9:16 FR+darija, variantes TikTok/Story, post FR+darija, hashtags, plan de publication) + `docs/pub/ap029-1-affiche.html` (affiche 9:16 autonome, charte FiltroPro).

---

# PAR OÙ JE COMMENCE LUNDI MATIN *(mis à jour le 18/11/2026)*

*(Faits : protection de la base le 12/11, les 9 familles de pièces le 16/11 — plus jamais de SQL pour ajouter une catégorie.)*

**1. Ressaisis ta marchandise** : accueil → **Réception** → choisis **Chez** puis **Je reçois** (une des 9 familles : Filtres et huile, Distribution, Freinage…) → scanne une boîte par référence, tape la quantité, le prix d'achat et le prix de vente → Enregistrer. Le stock, les prix, la dette et le catalogue se mettent à jour tout seuls. Un kit / une courroie **Gates** est déjà dans l'appli (catalogue officiel importé, avec ses voitures) : tape sa réf. (ex. K025578XS). Une pièce pas encore dans l'appli (plaquettes, batterie…) : tape sa réf. → **« ➕ Nouvelle pièce »** → type + marque.

**1 ter. Mode 🚗 / 🚛** : en haut de chaque page, choisis Voitures (normal) ou Camions (le jour où tu lances les pièces camion) : toute l'appli suit.

**1 bis. Catalogues Gates** : télécharge le PDF Gates d'une marque (navigates.gates.com, « Applications véhicules particuliers ») sur le Bureau → dis-le à Claude → les kits de cette marque apparaissent sur les fiches voiture (§8.34). Priorité : **Dacia**, Citroën, Fiat, Hyundai, Kia, Ford, Opel, Mercedes, Nissan.

**2. Vends normalement** : accueil → **Vente**. La source (dinoun / filtropro) se met toute seule par ligne. Bon payé → camion **👛 Mettre de côté** (l'argent va dans le portefeuille dinoun, la dette ne bouge pas) ; quand tu donnes l'argent à dinoun → Fournisseurs → **Donner à dinoun** (c'est là que la dette baisse).

**2 bis. La caisse (§8.41)** : le matin, menu **Caisse** → tape le fond (l'argent dans le tiroir). Chaque sortie d'argent (essence, repas…) → **+ Dépense**. Le soir → compte l'argent → **J'ai compté** : l'appli te dit s'il manque ou s'il y a trop.

**2 ter. Une seule fois (§8.41)** : **Factures → Mes informations** (ICE, RC, IF, adresse) ; **Banque → Autre / solde de départ** ; coller `supabase/equipe.sql` si tu donnes l'appli à un vendeur. Ensuite : Échéancier le matin (chèques), Inventaire une fois par mois.

**3. Une fois le catalogue rempli** : envoie le lien `/tarif` aux garages (message darija prêt dans `docs/SESSION_RECAP.md`), puis on lance la campagne e-mail des prospects.

*Relis le §7 chaque vendredi : cinq chiffres, dix ans.*
