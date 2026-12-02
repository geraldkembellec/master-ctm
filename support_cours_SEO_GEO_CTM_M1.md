# Du SEO au GEO : médiation documentaire et découvrabilité des contenus par les IA

**Master 1 -- Culture et métiers du numérique (CTM)**\
**Séance : 2 décembre 2026**\
**Thème :** structuration documentaire du Web, moteurs de recherche,
modèles de langage et fichiers `llms.txt`.

------------------------------------------------------------------------

## Objectifs pédagogiques

À l'issue de cette séance, vous devez être en mesure de :

-   distinguer un moteur de recherche classique, un modèle de langage
    (LLM) et un système de génération augmentée par récupération (RAG) ;
-   comprendre les grandes étapes de découverte et d'exploitation d'une
    ressource Web : exploration, indexation, récupération et génération
    ;
-   expliquer le rôle du HTML sémantique, des métadonnées et des
    référentiels d'autorité dans la désambiguïsation ;
-   distinguer les fonctions de `robots.txt`, `sitemap.xml` et
    `llms.txt` ;
-   concevoir une cartographie éditoriale d'un site à destination
    d'agents et d'outils fondés sur des modèles de langage ;
-   identifier les limites techniques et documentaires de ces
    dispositifs.

## 1. Du moteur de recherche à l'interface conversationnelle

Les pratiques de recherche évoluent. Une requête adressée à un moteur
peut désormais produire une réponse synthétique générée par un système
d'IA, accompagnée de liens vers des sources. L'usager ne consulte donc
pas nécessairement une liste de résultats avant de construire sa réponse
: une partie du travail de sélection, de mise en relation et de synthèse
est réalisée en amont par le système.

Cette évolution modifie les conditions de découvrabilité des contenus,
notamment pour les institutions patrimoniales et culturelles ---
**GLAM** : *Galleries, Libraries, Archives, Museums* (galeries,
bibliothèques, archives et musées).

La question documentaire devient alors double :

1.  Comment rendre les ressources repérables, compréhensibles et
    interprétables par des systèmes automatisés ?
2.  Comment expliciter la manière dont une institution souhaite
    présenter et organiser ses propres contenus ?

Le travail porte à la fois sur la qualité des ressources Web et sur la
médiation de leur organisation.

## 2. Comprendre les LLM, les hallucinations et le RAG

### 2.1. Qu'est-ce qu'un LLM ?

Un **large language model** (LLM), ou grand modèle de langage, est un
modèle d'apprentissage automatique entraîné sur de grands corpus. Les
LLM contemporains reposent généralement sur des réseaux de neurones de
type Transformer. Ils traitent le texte sous forme de **tokens** et
produisent une séquence en estimant, à chaque étape, les probabilités
des tokens susceptibles de suivre le contexte fourni.

Dire qu'un LLM « fait des statistiques sur du texte » donne une première
intuition, mais reste une simplification. Le modèle apprend des
régularités linguistiques et des relations présentes dans ses données
d'entraînement ; il ne consulte pas nécessairement une base documentaire
et ne vérifie pas spontanément la vérité factuelle de chaque énoncé.

La fluidité d'une réponse ne constitue donc pas une preuve de son
exactitude.

### 2.2. Les hallucinations

Une **hallucination** désigne une production qui paraît cohérente, mais
qui contient une information fausse, non étayée ou inventée : référence
bibliographique inexistante, citation apocryphe, nom erroné, date
incorrecte, relation abusive entre deux personnes ou deux concepts.

Un modèle peut produire une réponse plausible lorsqu'il ne dispose pas
d'une information suffisante. Le risque dépend notamment du modèle, de
son paramétrage, des instructions, du contexte fourni et des mécanismes
de vérification disponibles.

La bonne pratique consiste à :

-   demander des références vérifiables ;
-   contrôler les citations et les URL ;
-   distinguer les faits établis des hypothèses ;
-   signaler explicitement l'incertitude ;
-   recourir à des sources documentaires identifiables.

### 2.3. Le RAG : génération augmentée par récupération

Le **Retrieval-Augmented Generation** (RAG), ou génération augmentée par
récupération, associe un modèle génératif à un mécanisme de recherche
documentaire.

Schématiquement :

1.  une question est formulée ;
2.  le système recherche des documents ou des passages pertinents dans
    une collection ;
3.  les éléments récupérés sont ajoutés au contexte transmis au modèle ;
4.  le modèle formule une réponse à partir de la question et des
    éléments disponibles.

``` text
Question de l'utilisateur
          |
          v
   Recherche documentaire
          |
          v
Sélection de passages pertinents
          |
          v
Constitution du contexte
          |
          v
  Modèle de langage (LLM)
          |
          v
Réponse générée
```

Le RAG peut améliorer l'ancrage documentaire d'une réponse, notamment en
donnant accès à des contenus récents ou spécialisés. Il ne garantit
cependant ni la pertinence des documents récupérés, ni leur fiabilité,
ni la qualité de leur interprétation. Une source erronée, un passage mal
sélectionné ou une mauvaise compréhension peuvent toujours conduire à
une réponse incorrecte.

**À retenir :** le RAG améliore potentiellement l'accès aux sources ; il
ne transforme pas automatiquement le modèle en dispositif de
vérification des faits.

## 3. De la découverte d'une page à la génération d'une réponse

Plusieurs opérations doivent être distinguées.

  -----------------------------------------------------------------------
  Opération               Fonction                Question principale
  ----------------------- ----------------------- -----------------------
  Exploration             Un robot parcourt des   Quelles pages le robot
  (*crawling*)            URL et récupère des     peut-il découvrir et
                          ressources accessibles. consulter ?

  Indexation              Le système analyse,     Que retient le système
                          organise et conserve    de la ressource ?
                          des représentations des 
                          contenus.               

  Récupération            Le système sélectionne  Quels documents ou
  (*retrieval*)           des contenus en         passages sont
                          fonction d'une requête  pertinents ici ?
                          ou d'un besoin.         

  Génération              Le modèle produit une   Comment formuler une
                          réponse à partir du     réponse cohérente et
                          contexte disponible.    utile ?
  -----------------------------------------------------------------------

Ces étapes ne sont pas systématiquement réalisées par un seul composant
ni dans un ordre identique. Un moteur de recherche, un assistant
conversationnel et un agent autonome peuvent mobiliser des architectures
différentes. Il faut donc éviter de présenter le fonctionnement de tous
les systèmes d'IA comme un pipeline unique.

## 4. Structurer les contenus : HTML sémantique et métadonnées

### 4.1. Le HTML sémantique

Le HTML fournit une structure interprétable par les navigateurs, les
moteurs et les outils d'analyse. Les éléments sémantiques permettent
d'expliciter le rôle des différentes parties d'une page.

  -----------------------------------------------------------------------
  Élément HTML                        Fonction sémantique habituelle
  ----------------------------------- -----------------------------------
  `<header>`                          En-tête d'une page ou d'une partie
                                      de page.

  `<nav>`                             Ensemble de liens de navigation.

  `<main>`                            Contenu principal du document.

  `<article>`                         Contenu autonome pouvant être
                                      compris ou réutilisé
                                      indépendamment.

  `<section>`                         Partie thématique d'un document,
                                      généralement dotée d'un titre.

  `<aside>`                           Contenu complémentaire ou
                                      indirectement lié au contenu
                                      principal.

  `<footer>`                          Pied de page ou de section.
  -----------------------------------------------------------------------

Exemple de structure HTML :

``` html
<!doctype html>
<html lang="fr">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Une œuvre du musée — Notice documentaire</title>
  <meta name="description"
        content="Notice documentaire consacrée à une œuvre conservée au musée.">
</head>
<body>
  <header>
    <h1>Collection du musée</h1>
    <nav aria-label="Navigation principale">
      <a href="/collections/">Collections</a>
      <a href="/expositions/">Expositions</a>
    </nav>
  </header>

  <main>
    <article>
      <h2>Notice de l'œuvre</h2>
      <p>Présentation et description de l'œuvre.</p>

      <section>
        <h3>Description matérielle</h3>
        <p>Informations relatives au support, aux dimensions et à la technique.</p>
      </section>
    </article>
  </main>

  <footer>
    <p>© Musée — Informations institutionnelles.</p>
  </footer>
</body>
</html>
```

Les balises sémantiques rendent la structure plus explicite. Elles ne
suffisent toutefois pas à décrire complètement une œuvre, une personne,
un événement ou une institution. Pour cela, il faut mobiliser des
métadonnées et, lorsque c'est pertinent, des vocabulaires contrôlés.

### 4.2. Les métadonnées structurées

Les métadonnées décrivent les ressources à l'aide de propriétés et de
valeurs : titre, auteur, date, type de document, sujet, lieu de
conservation, identifiant, etc.

Des vocabulaires tels que **Schema.org** permettent d'exprimer ces
informations dans une forme structurée. Les données peuvent être
intégrées au HTML avec Microdata ou RDFa, ou exprimées au format
JSON-LD.

Exemple JSON-LD pour une œuvre :

``` html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "VisualArtwork",
  "name": "Titre de l'œuvre",
  "creator": {
    "@type": "Person",
    "name": "Nom de l'artiste"
  },
  "dateCreated": "1895",
  "artform": "Peinture",
  "artMedium": "Huile sur toile",
  "description": "Description synthétique de l'œuvre.",
  "inLanguage": "fr"
}
</script>
```

Cet exemple est illustratif : les valeurs doivent être vérifiées et
adaptées à la ressource réelle. Il faut également choisir les propriétés
et les types les plus appropriés au cas traité.

### 4.3. Les référentiels d'autorité et la désambiguïsation

Un nom de personne ou de lieu ne suffit pas toujours à identifier
univoquement une entité. Plusieurs personnes peuvent porter le même nom
; une personne peut être désignée par plusieurs formes de nom ; un lieu
peut avoir plusieurs appellations.

Les identifiants pérennes et les référentiels d'autorité contribuent à
lever ces ambiguïtés.

  -----------------------------------------------------------------------
  Référentiel                         Usage documentaire
  ----------------------------------- -----------------------------------
  Wikidata                            Base de connaissances structurée,
                                      avec identifiants et relations
                                      entre entités.

  VIAF                                Regroupement de notices d'autorité
                                      de bibliothèques nationales et
                                      d'autres institutions.

  IdRef                               Référentiel d'autorités de
                                      l'enseignement supérieur et de la
                                      recherche en France.

  DBpedia                             Extraction structurée
                                      d'informations issues notamment de
                                      Wikipédia.

  BnF                                 Notices d'autorité et identifiants
                                      associés aux personnes,
                                      collectivités, lieux et œuvres.
  -----------------------------------------------------------------------

L'identifiant permet de relier une mention locale à une entité décrite
dans un référentiel. Il améliore la désambiguïsation et la réutilisation
des données, à condition que l'identification soit correcte et que les
liens soient maintenus.

Exemple de propriété `sameAs` en JSON-LD :

``` json
{
  "@context": "https://schema.org",
  "@type": "Person",
  "name": "Nom de la personne",
  "sameAs": [
    "https://www.wikidata.org/wiki/Q123456",
    "https://viaf.org/viaf/12345678"
  ]
}
```

Les URI de cet exemple sont fictives et doivent être remplacées par les
identifiants réellement vérifiés.

## 5. SEO et GEO : deux logiques complémentaires

### 5.1. SEO

Le **Search Engine Optimization** (SEO), ou optimisation pour les
moteurs de recherche, regroupe les pratiques visant à améliorer
l'exploration, l'indexation, la compréhension et la visibilité des pages
dans les moteurs de recherche.

Le SEO mobilise notamment :

-   la qualité éditoriale des contenus ;
-   l'architecture de l'information et le maillage interne ;
-   la qualité technique et l'accessibilité des pages ;
-   les URL et les redirections ;
-   les métadonnées et les données structurées ;
-   la popularité et les liens entrants ;
-   les performances et l'expérience utilisateur.

Le SEO ne se réduit donc pas à l'ajout de mots-clés ou à la production
de métadonnées.

### 5.2. GEO

Le **Generative Engine Optimization** (GEO) désigne les pratiques visant
à améliorer la présence, la compréhension et la reprise de contenus par
des systèmes de recherche ou de réponse générative.

Le terme recouvre des pratiques encore hétérogènes. Il n'existe pas une
méthode unique, ni une garantie qu'une optimisation donnée conduira à
une citation par un assistant.

Les leviers documentaires et éditoriaux peuvent inclure :

-   une information clairement structurée ;
-   des contenus précis, attribués et actualisés ;
-   des titres explicites ;
-   des données structurées cohérentes ;
-   des identifiants d'autorité lorsque cela est pertinent ;
-   des pages accessibles et techniquement exploitables ;
-   une cartographie éditoriale du site, par exemple au moyen d'un
    fichier `llms.txt`.

### 5.3. Comparaison synthétique

  -----------------------------------------------------------------------
  Dimension               SEO                     GEO
  ----------------------- ----------------------- -----------------------
  Finalité principale     Améliorer la visibilité Favoriser la
                          dans les moteurs de     compréhension et la
                          recherche.              mobilisation des
                                                  contenus par des
                                                  systèmes génératifs.

  Résultat recherché      Présence dans les       Présence, mention,
                          résultats et trafic     citation ou utilisation
                          vers les pages.         des contenus dans une
                                                  réponse générée.

  Leviers                 Architecture, contenus, Clarté documentaire,
                          liens, performances,    structuration,
                          indexabilité,           autorité, contenus
                          métadonnées.            accessibles, contexte
                                                  exploitable.

  Mesure                  Positionnement,         Mentions, citations,
                          impressions, clics,     visibilité dans les
                          trafic, indexation.     réponses, qualité des
                                                  références et tests
                                                  comparatifs.

  Niveau de stabilisation Domaine établi, avec    Domaine émergent,
                          des évolutions          pratiques et
                          permanentes.            indicateurs encore
                                                  hétérogènes.
  -----------------------------------------------------------------------

SEO et GEO sont complémentaires. Une page bien structurée, accessible,
documentée et utile peut bénéficier aux deux approches, sans qu'aucun
résultat de visibilité soit garanti.

## 6. Trois fichiers à distinguer : `robots.txt`, `sitemap.xml` et `llms.txt`

### 6.1. `robots.txt` : des consignes destinées aux robots

Le fichier `robots.txt` est généralement placé à la racine d'un site. Il
exprime des règles destinées aux robots qui respectent le protocole
Robots Exclusion Protocol.

Exemple :

``` txt
User-agent: *
Disallow: /admin/
Disallow: /espace-prive/

User-agent: Googlebot
Allow: /

Sitemap: https://www.exemple.fr/sitemap.xml
```

Points importants :

-   `robots.txt` fournit des consignes aux robots ; il ne constitue pas
    un mécanisme de sécurité ;
-   un robot malveillant ou non conforme peut ignorer ces consignes ;
-   interdire l'exploration d'une URL ne garantit pas que son existence
    ne sera jamais connue ;
-   une page sensible doit être protégée par un véritable contrôle
    d'accès, une authentification ou une configuration serveur adaptée ;
-   `robots.txt` ne constitue pas, à lui seul, un dispositif général de
    refus d'entraînement ou d'utilisation des contenus par tous les
    systèmes d'IA.

### 6.2. `sitemap.xml` : un inventaire d'URL

Un sitemap XML fournit aux moteurs des informations sur les URL d'un
site. Il facilite la découverte des pages, notamment dans les sites
volumineux ou dont le maillage interne est incomplet.

Exemple :

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://www.exemple.fr/collections/</loc>
    <lastmod>2026-11-15</lastmod>
  </url>
  <url>
    <loc>https://www.exemple.fr/collections/oeuvre-123/</loc>
    <lastmod>2026-11-20</lastmod>
  </url>
</urlset>
```

Le sitemap :

-   recense des URL ;
-   peut fournir des informations comme la date de dernière modification
    ;
-   aide les moteurs à découvrir des pages ;
-   ne décrit pas à lui seul la sémantique complète des ressources ;
-   ne garantit ni l'exploration ni l'indexation des URL déclarées.

### 6.3. `llms.txt` : une proposition de cartographie éditoriale

Le fichier `llms.txt` est une proposition visant à fournir aux modèles
de langage et aux agents une présentation concise et structurée d'un
site. Il est rédigé en Markdown et placé à la racine du site, à
l'adresse habituelle `/llms.txt`.

La proposition a été initiée par **Jeremy Howard** et publiée le **3
septembre 2024**. Une version 2 a été publiée le **10 août 2026**. Il
s'agit d'une proposition communautaire, et non d'une norme ratifiée par
le W3C ou l'IETF.

L'objectif est de fournir une carte éditoriale lisible : présenter le
site, préciser son périmètre, organiser les ressources importantes et
proposer des liens accompagnés de descriptions.

La structure générale de la proposition comprend :

-   un titre de niveau 1 (`#`) ;
-   un éventuel résumé introductif sous forme de citation Markdown ;
-   un texte de présentation ;
-   des sections de niveau 2 (`##`) regroupant des liens vers des
    ressources.

Exemple pédagogique :

``` markdown
# Institut de recherche en humanités numériques

> Institut fictif consacré aux méthodes numériques appliquées aux sciences humaines et sociales.

Le site présente les activités scientifiques, les publications, les projets et les ressources documentaires de l'institut.

## Publications scientifiques

- [Articles des membres](https://www.exemple.fr/publications/articles/)
  : articles scientifiques publiés par les membres de l'institut.

- [Actes de colloques](https://www.exemple.fr/publications/colloques/)
  : actes et communications issus des manifestations scientifiques.

## Projets de recherche

- [Projets en cours](https://www.exemple.fr/recherche/projets/)
  : présentation des projets collectifs et individuels.

## Équipe

- [Membres de l'institut](https://www.exemple.fr/equipe/)
  : présentation des chercheurs, ingénieurs et personnels associés.
```

Les noms de rubriques et les URL doivent correspondre à l'architecture
réelle du site. Les URL absolues sont préférables dans un document
destiné à être interprété hors de son contexte immédiat.

### 6.4. `llms-full.txt` et les versions Markdown des pages

On rencontre également des fichiers nommés `llms-full.txt`, qui
proposent généralement une version plus développée de la documentation
ou du contenu d'un site. Cette appellation relève de conventions
d'implémentation : elle ne doit pas être présentée comme une obligation
universelle de la proposition `llms.txt`.

Certains sites mettent aussi à disposition des versions Markdown de
leurs pages HTML. Cette pratique peut faciliter l'extraction de contenu
par certains agents, mais son intérêt dépend des outils et des modalités
d'accès utilisés.

Markdown est un langage de balisage léger. Il facilite la lecture
humaine et la structuration de texte. Il n'existe cependant pas de règle
générale selon laquelle un fichier Markdown consommerait
systématiquement dix fois moins de tokens qu'un document HTML ou PDF :
le résultat dépend du contenu, de sa mise en forme, de l'extraction et
de la tokenisation.

### 6.5. Tableau comparatif

  -----------------------------------------------------------------------
  Fichier           Format            Fonction          Ce qu'il ne
                                      principale        garantit pas
  ----------------- ----------------- ----------------- -----------------
  `robots.txt`      Texte brut        Donner des        La sécurité, le
                                      consignes aux     respect par tous
                                      robots conformes. les robots ou
                                                        l'absence
                                                        d'indexation.

  `sitemap.xml`     XML               Signaler un       L'exploration ou
                                      ensemble d'URL et l'indexation
                                      certaines         effective de
                                      informations      toutes les URL.
                                      associées.        

  `llms.txt`        Markdown / texte  Proposer une      La lecture du
                                      cartographie      fichier, son
                                      éditoriale du     utilisation, la
                                      site à des agents citation du site
                                      et modèles de     ou une
                                      langage.          amélioration
                                                        mesurable de
                                                        visibilité.

  `llms-full.txt`   Généralement      Fournir une       Une conformité à
                    texte ou Markdown documentation     une obligation
                                      plus étendue      universelle ou
                                      selon les choix   une prise en
                                      du site.          charge par tous
                                                        les modèles.
  -----------------------------------------------------------------------

## 7. Concevoir `llms.txt` comme un travail documentaire

La création d'un fichier `llms.txt` relève d'abord d'un travail de
sélection, de description et d'organisation. Il ne s'agit pas seulement
de produire un fichier technique.

### 7.1. Définir le périmètre

Le fichier doit décrire le site concerné. Il ne s'agit pas de dresser un
inventaire général du Web ou de documenter des ressources externes sans
rapport avec le site.

Il faut déterminer :

-   la finalité du site ;
-   ses publics ;
-   ses grandes rubriques ;
-   les types de ressources proposés ;
-   les pages de référence ;
-   les éventuelles ambiguïtés terminologiques ;
-   les contenus qui doivent être mis en avant.

### 7.2. Sélectionner les ressources

Une page Web peut contenir de nombreux éléments : navigation, pied de
page, contenus secondaires, scripts, bandeaux, éléments dynamiques. Une
cartographie éditoriale vise à identifier les ressources qui
représentent le mieux le site et à les hiérarchiser.

Cette sélection suppose une expertise humaine. La personne qui connaît
les collections, les fonds, les disciplines ou les missions de
l'institution est en mesure d'expliciter les priorités éditoriales et
scientifiques.

### 7.3. Décrire et hiérarchiser

Les descriptions doivent être courtes, exactes et suffisamment précises
pour distinguer les rubriques.

Exemple :

``` markdown
## Fonds d'archives

- [Inventaire du fonds X](https://www.exemple.fr/archives/fonds-x/)
  : inventaire descriptif du fonds X, couvrant la période 1920-1975.

- [Conditions de consultation](https://www.exemple.fr/archives/consultation/)
  : modalités d'accès, de reproduction et de consultation des documents.
```

Une description utile indique ce que contient la ressource et ce qui la
distingue. Les formulations vagues (« page importante », « en savoir
plus », « cliquez ici ») apportent peu d'information.

### 7.4. Vérifier et maintenir

Avant publication, il convient de vérifier :

1.  que le fichier est placé à l'emplacement prévu ;
2.  que les URL sont absolues et fonctionnelles ;
3.  que les liens pointent vers les bonnes ressources ;
4.  que les intitulés sont cohérents avec ceux du site ;
5.  que les descriptions sont exactes ;
6.  que le fichier est actualisé lorsque l'architecture ou les contenus
    évoluent.

La cartographie doit être considérée comme un document vivant, soumis à
une maintenance éditoriale.

## 8. Limites et précautions autour de `llms.txt`

La présence d'un fichier `llms.txt` ne signifie pas qu'un modèle de
langage va nécessairement le découvrir, le consulter ou l'utiliser.

Il faut distinguer plusieurs niveaux :

1.  **Disponibilité :** le fichier existe et peut être consulté à une
    URL publique.
2.  **Découverte :** un agent ou un outil identifie l'existence du
    fichier.
3.  **Lecture :** le système récupère effectivement son contenu.
4.  **Prise en compte :** le système utilise les indications et les
    liens proposés.
5.  **Interprétation :** le système comprend correctement les
    informations.
6.  **Réutilisation :** le système cite, résume ou mobilise les
    ressources dans une réponse.

Aucun de ces niveaux ne découle automatiquement du précédent. Les
systèmes ne prennent pas tous en charge `llms.txt`, et les pratiques
évoluent. La proposition ne garantit ni un meilleur classement, ni
davantage de citations, ni une diminution des hallucinations.

`llms.txt` ne remplace donc pas :

-   les métadonnées des pages ;
-   le HTML sémantique ;
-   les données structurées ;
-   les référentiels d'autorité ;
-   le sitemap ;
-   les mécanismes de sécurité et de contrôle d'accès ;
-   le travail de qualité éditoriale et documentaire.

Le fichier peut contribuer à expliciter la vision éditoriale d'un site.
Il ne constitue pas un mécanisme de contrôle sur les réponses produites
par les modèles.

## 9. Repères d'histoire des sciences : Alan Turing et Enigma

### 9.1. Alan Turing

**Alan Mathison Turing (1912-1954)** est un mathématicien et logicien
britannique. Ses travaux ont profondément marqué les fondements
théoriques de l'informatique.

En 1936, dans son article *On Computable Numbers, with an Application to
the Entscheidungsproblem*, il formalise le modèle abstrait aujourd'hui
appelé **machine de Turing**. Ce modèle permet de raisonner sur la
calculabilité et les limites du calcul mécanique.

En 1950, dans l'article *Computing Machinery and Intelligence*, il
propose le jeu de l'imitation, devenu connu sous le nom de **test de
Turing**. Il s'agit d'une expérience de pensée portant sur la capacité
d'une machine à soutenir un échange conversationnel qui ne serait pas
distinguable, dans certaines conditions, de celui d'un humain.

Turing est une figure majeure de l'histoire de l'informatique et des
réflexions sur l'intelligence artificielle. Il n'a toutefois pas inventé
à lui seul l'intelligence artificielle, domaine constitué
progressivement par des travaux collectifs.

### 9.2. Enigma : une histoire collective de la cryptanalyse

La machine **Enigma** est une machine électromécanique de chiffrement
développée en Allemagne à partir de dispositifs antérieurs. Elle a été
utilisée par les forces armées allemandes pendant la Seconde Guerre
mondiale.

La cryptanalyse d'Enigma ne peut pas être attribuée à Turing seul :

-   des cryptologues polonais, notamment **Marian Rejewski**, avaient
    déjà réalisé des avancées décisives dans les années 1930 ;
-   en juillet 1939, les Polonais ont partagé avec les Britanniques et
    les Français des résultats, des méthodes et des éléments techniques
    essentiels ;
-   à Bletchley Park, les équipes britanniques ont poursuivi et
    développé les méthodes de décryptement ;
-   Alan Turing a joué un rôle important dans la conception de la Bombe
    britannique, avec notamment Gordon Welchman et de nombreux autres
    collaborateurs.

La **Bombe britannique** était une machine électromécanique conçue pour
accélérer la recherche de réglages possibles d'Enigma à partir
d'hypothèses cryptanalytiques. Elle prolongeait des travaux polonais
antérieurs, notamment ceux de la *bomba kryptologiczna*.

Il faut donc parler d'un effort collectif, international et cumulatif,
plutôt que d'une invention individuelle attribuée à Turing.

### 9.3. Les machines à oracle

Dans les travaux théoriques de Turing, la notion de **machine à oracle**
apparaît dans le cadre de la calculabilité. Une machine à oracle est un
modèle abstrait doté d'un accès à un oracle, c'est-à-dire à une source
qui fournit des réponses à certaines questions, sans que le
fonctionnement interne de cette source soit nécessairement modélisé.

Cette notion mathématique ne doit pas être confondue avec un assistant
conversationnel, un moteur de recherche ou un système RAG. La
comparaison peut être utilisée comme analogie pédagogique --- un système
peut solliciter une ressource extérieure --- mais elle ne constitue pas
une équivalence technique.

## 10. Repères historiques : la Pythie et l'oracle de Delphes

Dans la Grèce antique, le sanctuaire d'Apollon à **Delphes** accueillait
un oracle dont les réponses étaient délivrées par la **Pythie**,
prêtresse du dieu.

L'oracle occupait une place religieuse, sociale et politique importante.
Des individus et des cités consultaient le sanctuaire sur des questions
personnelles ou collectives. Les réponses étaient souvent formulées de
manière énigmatique et nécessitaient une interprétation.

Il faut éviter de réduire la Pythie à une figure de vieille femme
délirante. Elle était une officiant institutionnelle au sein d'un
sanctuaire majeur du monde grec. Les modalités précises de son état
rituel et de la production des réponses font l'objet de discussions
historiques.

L'analogie avec les systèmes d'IA doit rester prudente. Une réponse
ambiguë peut appeler une interprétation ; toutefois, l'oracle antique
s'inscrivait dans un dispositif religieux et politique, tandis qu'un LLM
repose sur une architecture computationnelle et des mécanismes
statistiques. La comparaison porte sur la réception et l'interprétation
des réponses, pas sur l'identité des mécanismes.

## 11. Le rôle de l'expertise documentaire

La découvrabilité des contenus par les systèmes automatisés dépend de
plusieurs couches complémentaires.

  -----------------------------------------------------------------------
  Couche                  Travail documentaire ou Exemple
                          technique               
  ----------------------- ----------------------- -----------------------
  Structure des contenus  Organiser les pages et  HTML sémantique, titres
                          expliciter leur         hiérarchisés, liens.
                          structure.              

  Description des         Décrire les entités,    Schema.org, JSON-LD,
  ressources              les œuvres, les         Microdata, RDFa.
                          personnes et les        
                          événements.             

  Désambiguïsation        Relier les entités à    Wikidata, VIAF, IdRef,
                          des identifiants et     BnF.
                          référentiels.           

  Cartographie éditoriale Présenter les rubriques `llms.txt`,
                          et les ressources       documentation
                          prioritaires du site.   éditoriale.

  Qualité et maintenance  Contrôler les liens,    Vérification
                          les contenus, les       périodique, gouvernance
                          métadonnées et les      documentaire.
                          mises à jour.           
  -----------------------------------------------------------------------

Le rôle des professionnels de l'information se situe à l'intersection de
la documentation, de l'éditorial, de la structuration des données et de
la médiation numérique.

La conception d'un site ne consiste pas uniquement à produire des pages
visuellement satisfaisantes. Elle suppose de rendre les contenus
identifiables, structurés, accessibles, contextualisés et maintenables.

On peut ainsi considérer `llms.txt` comme une forme de **scénographie
documentaire** : le site est présenté, organisé et hiérarchisé à travers
un document qui explicite les ressources jugées essentielles. Cette
scénographie complète les métadonnées et la structure des pages ; elle
ne s'y substitue pas.

## 12. À retenir

-   Un LLM génère du texte à partir de régularités apprises ; la
    fluidité ne garantit pas la vérité.
-   Le RAG apporte des documents ou passages au contexte du modèle, sans
    garantir leur fiabilité ni leur interprétation.
-   Exploration, indexation, récupération et génération désignent des
    opérations distinctes.
-   Le HTML sémantique, les métadonnées structurées et les référentiels
    d'autorité contribuent à rendre les ressources compréhensibles et
    désambiguïsables.
-   SEO et GEO sont des approches complémentaires, dont les résultats ne
    sont jamais garantis par un seul fichier.
-   `robots.txt` donne des consignes aux robots conformes ; il ne
    protège pas un contenu.
-   `sitemap.xml` signale des URL ; il ne garantit pas leur indexation.
-   `llms.txt` est une proposition de cartographie éditoriale destinée à
    faciliter le travail de certains agents et modèles de langage ; ce
    n'est pas une norme W3C ou IETF.
-   La création et la maintenance d'une cartographie documentaire
    supposent une expertise humaine.
-   L'histoire d'Enigma est collective : les travaux polonais ont
    précédé et rendu possibles une partie des avancées britanniques
    auxquelles Turing a contribué.
-   La Pythie doit être replacée dans le contexte religieux et
    institutionnel du sanctuaire de Delphes.

## 13. Exercice d'application : concevoir un `llms.txt`

### Consigne

Choisissez un site institutionnel, culturel, patrimonial ou
scientifique. À partir de son architecture réelle, concevez une première
version de son fichier `llms.txt`.

Vous devez produire un fichier texte en Markdown qui présente le site et
oriente un agent vers ses principales ressources.

### Étapes de travail

1.  Identifiez la finalité du site et ses publics.
2.  Repérez les rubriques principales.
3.  Sélectionnez les pages les plus représentatives.
4.  Organisez les pages en sections thématiques.
5.  Rédigez une description synthétique et précise pour chaque lien.
6.  Utilisez des URL absolues et vérifiez chaque lien.
7.  Vérifiez la cohérence entre la cartographie et le site réel.
8.  Enregistrez le fichier sous le nom `llms.txt` à la racine du site
    ou, pour l'exercice, dans le dépôt ou le répertoire de travail.

### Gabarit de départ

``` markdown
# Nom de l'institution ou du site

> Présentation synthétique de la mission et du périmètre du site.

Courte description du site, de ses publics et des types de ressources proposés.

## Collections / Ressources

- [Nom de la ressource](https://www.exemple.fr/ressource/)
  : description précise de son contenu et de son intérêt.

## Publications

- [Publications scientifiques](https://www.exemple.fr/publications/)
  : articles, ouvrages, rapports ou actes publiés par l'institution.

## Projets

- [Projets de recherche](https://www.exemple.fr/projets/)
  : présentation des projets et programmes de recherche.

## Équipe

- [Membres](https://www.exemple.fr/equipe/)
  : présentation des personnes et de leurs fonctions.
```

### Critères d'évaluation

  ------------------------------------------------------------------------
  Critère               Attendus                                    Points
  --------------------- --------------------- ----------------------------
  Compréhension du site La mission, le                                   3
                        périmètre et les      
                        publics sont          
                        clairement présentés. 

  Sélection             Les ressources                                   3
  documentaire          retenues sont         
                        pertinentes et        
                        représentatives.      

  Organisation          Les rubriques sont                               3
                        cohérentes et         
                        hiérarchisées.        

  Qualité des           Les descriptions sont                            3
  descriptions          précises,             
                        informatives et sans  
                        ambiguïté inutile.    

  Qualité technique     Markdown valide, URL                             3
                        absolues et liens     
                        fonctionnels.         

  Cohérence éditoriale  Le fichier restitue                              3
                        fidèlement l'identité 
                        et l'organisation du  
                        site.                 

  **Total**                                                         **18**
  ------------------------------------------------------------------------

### Questions de recul

-   Quelles ressources avez-vous choisi de mettre en avant, et pourquoi
    ?
-   Quels contenus ou rubriques avez-vous volontairement écartés ?
-   Certaines appellations du site sont-elles ambiguës ?
-   Quels identifiants ou référentiels pourraient contribuer à
    désambiguïser les personnes, lieux ou œuvres mentionnés ?
-   Comment le fichier devra-t-il être maintenu lorsque le site évoluera
    ?
-   Quelles limites subsistent, même si le fichier est correctement
    rédigé et accessible ?

------------------------------------------------------------------------

## Références et ressources

### Modèles de langage et RAG

-   Lewis, Patrick et al. (2020). "Retrieval-Augmented Generation for
    Knowledge-Intensive NLP Tasks." *Advances in Neural Information
    Processing Systems*. [Article](https://arxiv.org/abs/2005.11401).

### SEO, robots et sitemaps

-   Google Search Central. [Introduction aux fichiers
    robots.txt](https://developers.google.com/search/docs/crawling-indexing/robots/intro).
-   Google Search Central. [Créer et envoyer un
    sitemap](https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview).
-   Sitemaps.org. [Protocole
    Sitemap](https://www.sitemaps.org/protocol.html).

### Proposition `llms.txt`

-   Jeremy Howard. [The /llms.txt file](https://llmstxt.org/).
    Proposition publiée le 3 septembre 2024 ; version 2 modifiée le 10
    août 2026.
-   Référentiel de la proposition. [Dépôt GitHub
    AnswerDotAI/llms-txt](https://github.com/AnswerDotAI/llms-txt).

### Histoire de l'informatique et de la cryptanalyse

-   Alan Turing. "On Computable Numbers, with an Application to the
    Entscheidungsproblem" (1936).
-   Alan Turing. "Computing Machinery and Intelligence" (1950).
-   The Alan Turing Internet Scrapbook. [Documents sur le décryptement
    d'Enigma](https://www.turing.org.uk/sources/nov39.html).
-   National Archives and Records Administration (États-Unis). Lee A.
    Gladwin, "Alan Turing, Enigma, and the Breaking of German Machine
    Ciphers in World War II." [Article
    PDF](https://www.archives.gov/files/publications/prologue/1997/fall/turing.pdf).
-   Agence polonaise de renseignement. [Enigma
    decryption](https://aw.gov.pl/en/history/enigma-decryption/183,Enigma-decryption.html).

### Delphes

-   Ministère grec de la Culture. [Site archéologique de
    Delphes](https://delphi.culture.gr/).

------------------------------------------------------------------------

## Note éditoriale sur les corrections apportées

Ce support reprend les thèmes de la séance et corrige plusieurs
formulations trop catégoriques ou historiquement imprécises :

1.  **LLM :** la description comme simple « statistique sur du texte »
    est explicitée comme une simplification ; le fonctionnement par
    tokens et modèles neuronaux est présenté.
2.  **Hallucinations :** elles ne sont pas réduites à un simple
    mécanisme volontaire de réponse ; elles sont décrites comme des
    productions plausibles mais non étayées ou erronées.
3.  **RAG :** le recours à des sources externes n'est pas présenté comme
    une garantie de vérité.
4.  **Crawling et indexation :** les opérations sont distinguées de la
    récupération documentaire et de la génération.
5.  **Markdown :** aucun ratio universel de réduction du nombre de
    tokens n'est avancé.
6.  **`robots.txt` :** il est présenté comme un protocole de consignes
    pour les robots conformes, et non comme un mécanisme de sécurité.
7.  **`sitemap.xml` :** il est décrit comme un inventaire d'URL qui
    facilite la découverte, sans garantir l'indexation.
8.  **`llms.txt` :** son statut de proposition communautaire est précisé
    ; il n'est pas présenté comme une norme W3C ou IETF, ni comme un
    facteur de visibilité garanti.
9.  **`llms-full.txt` :** son statut de convention d'implémentation est
    distingué de la structure de la proposition.
10. **Turing et Enigma :** le rôle des cryptologues polonais, notamment
    Marian Rejewski, et le caractère collectif des travaux alliés sont
    rétablis.
11. **Machines à oracle :** le concept théorique de calculabilité est
    distingué de l'usage métaphorique d'un service externe par un
    système d'IA.
12. **Pythie :** son rôle est replacé dans le contexte religieux, social
    et institutionnel du sanctuaire de Delphes.
