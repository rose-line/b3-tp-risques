## Cours - DICP, Typologie des risques et leurs impacts

### Données à caractère personnel (DCP)

#### Données à caractère personnel (DCP)

- Les DCP sont des informations qui permettent d'identifier directement ou indirectement une personne physique

- Exemples : nom, prénom, adresse, numéro de téléphone, adresse e-mail, numéro de sécurité sociale, données de localisation, données biométriques, etc.

- Les DCP sont protégées par le *Règlement Général sur la Protection des Données (RGPD)* et d'autres lois nationales sur la protection des données

- Les organisations doivent mettre en place des mesures de sécurité appropriées pour protéger les DCP contre la perte, l'accès non autorisé, la divulgation, l'altération ou la destruction

#### Comment savoir si une donnée est à caractère personnel ?

- S'il existe une BDD quelque part, même très confidentielle, qui permet de relier une donnée à une personne physique, alors cette donnée est considérée comme à caractère personnel

- Exemples :

  - Directement : nom, prénom, numéro de sécurité sociale
  - Indirectement : adresse IP, identifiant de connexion, données de localisation

Parfois, c'est ambigu :

- un numéro de téléphone peut être considéré comme une DCP s'il est associé à une personne identifiable, mais pas s'il est utilisé pour un service public ou une entreprise
- Un nom peut correspondre à de nombreuses personnes, mais la CNIL considère toujours que c'est une DCP, comme le prénom, l'adresse, l'adresse e-mail, les données de localisation ou les données biométriques

### Critères DICP

Les critères DICP sont des principes de sécurité fondamentaux qui permettent de protéger les données à caractère personnel (DCP) et les systèmes d'information (SI) contre les risques liés à la sécurité de l'information.

#### **D**ICP - Disponibilité

- On se protège contre *l'interruption d'un service* pour les personnes qui sont censées pouvoir y accéder (notion associée : *accessibilité*)

  - ressource doit être utilisable en des temps de réponse acceptables
  - en interne : dimensionner correctement (redondance) et gérer efficacement
  - en externe : fournisseurs de service s'engagent à fournir une certaine *continuité de service*

- Mise en place d'une *politique de sauvegarde* (rapport coût/risque)

#### D**I**CP - Intégrité

- On se protège contre *la modification (voire la destruction) non souhaitée d'informations* => L'information est *authentique et complète*

- On parle donc ici de *protection en écriture*

- Problèmes liés :

  - systèmes d'exploitation & applications
  - transmission des données
  - procédures de sauvegarde
  - hashing & cryptographie

#### DI**C**P - Confidentialité

- On se protège contre *la divulgation d'informations* en dehors des personnes autorisées
  - => Maintien du secret (*non-divulgation*)

- On parle donc ici de *protection en lecture*

- Problèmes liés :

  - contrôle d'accès
  - cryptographie

#### DIC**P** - Preuve

- Identification / authentification participent donc à confidentialité + intégrité, mais aussi à la notion de *preuve* :

  - *non-répudiation* : ne pouvoir nier qu'un événement a eu lieu
  - *imputabilité* : attribution d'une action à une entité donnée
  - *traçabilité* : reconstitution des événements à partir de données enregistrées (_logging_)

#### Preuve et journalisation

- La journalisation (_logging_) est un mécanisme de sécurité qui consiste à enregistrer les événements survenus

- Permet de conserver une trace des actions effectuées par les utilisateurs et les applications, ainsi que des événements système

- Essentielle pour la sécurité, la conformité et la résolution des problèmes

- Quand on logue, on enregistre des informations comme :

  - date et l'heure
  - nature/description de l'événement
  - identité de l'utilisateur ou du système ayant généré l'événement (imputabilité)
  - détails pertinents (fichiers ou ressources affectés...)

#### Journalisation - Exemple

Voici un exemple simple de ligne d'un fichier de log :

```
2026-06-01 14:30:45 - User: JohnDoe - Action: Login - Status: Success - IP: 192.168.1.1
```

#### Preuve - Pour quoi faire ?

- Systèmes de surveillance (détection d'incidents), IA

- Gestion des incidents (reconstitution d'attaque, _forensics_...)

- Analyse des comportements utilisateurs (optimisation)

- Audit (diagnostic de sécurité)

### Retour sur les vulnérabilités, les menaces et les risques

- **Menace** : cause intentionnelle (dans le cadre de la cybersécurité) ou non-intentionnelle (dans le cadre de la sécurité) qui peut entraîner des dommages sur le SI => **M**

- **Vulnérabilité** : faille, faiblesse de cybersécurité du SI qui peut affecter son fonctionnement normal => **V**

- **Probabilité d'exploitation** : probabilité de l'exploitation d'une **vulnérabilité** par une **menace** => **Proba = V x M**

- **Impact** : gravité de l'exploitation pour l'organisation => **I**

- On peut alors retenir cette définition du risque :

  - l'estimation du risque en fonction de sa **probabilité** et de son **impact** => **Risque = Proba x I**

- On n'a de levier que sur les vulnérabilités, les impacts, et les menaces non-intentionnelles pas sur les menaces intentionnelles

### La méthode EBIOS

La méthode _EBIOS Risk Manager_ (Expression des Besoins et Identification des Objectifs de Sécurité) développée par l'ANSSI et retenue par la CNIL permet d'identifier et de hiérarchiser les différents risques dans un contexte clairement défini.

Un risque est défini par l'ANSSI comme « un scénario qui combine un événement redouté et un ou plusieurs scénarios de menaces ». Un événement redouté désigne par exemple la possibilité d'atteindre des données avec des conséquences probables sur la vie privée des personnes concernées.

### L'évaluation des risques et cartographie

L'évaluation du niveau d'un risque est réalisée par le croisement de son niveau de vraisemblance et de sa gravité, et permet ensuite de réaliser une **cartographie des risques** dont voici une illustration :

![cartographie_des_risques](imgs/23_cartographie_risques.png)

La vraisemblance reflète la probabilité ou la possibilité que l'un des modes opératoires de l'attaquant aboutisse à l'objectif visé. Elle dépend des vulnérabilités des supports face aux menaces et des capacités des sources de risque à les exploiter.

La gravité évalue l'enjeu d'un événement redouté sur des « valeurs métier », c'est-à-dire stratégiques pour l'organisation (impact) (informations confidentielles, processus métier, matériels, logiciels, etc.). Voici un exemple :

| Valeur métier   | Événement redouté                     | Impacts                                                                                                       | Niveau gravité |
| --------------- | ------------------------------------- | ------------------------------------------------------------------------------------------------------------- | -------------- |
| **Facturation** | Altération des infos sur les factures | Impossibilité de recevoir un paiement, perte de crédibilité, impossibilité de remplir les obligations légales | **G3- Grave**  |

### Les impacts des risques informatiques

L'ANSSI, au travers de sa méthode EBIOS, identifie différentes catégories d'impacts :

- **Impacts sur les missions et les services de l'organisation** : conséquences directes ou indirectes sur la réalisation des missions et services

- **Impacts humains, matériels ou environnementaux** :

  - **impacts sur la sécurité ou sur la santé des personnes** : conséquences sur l'intégrité physique des personnes
  - **impacts matériels** : dégâts matériels ou destruction de biens supports
  - **impacts sur l'environnement** : conséquences écologiques à court ou long terme

- **Impact sur la gouvernance** :

  - **impacts sur la capacité de développement ou de décision** : conséquences sur la liberté de décider, de diriger, de mettre en oeuvre la stratégie de développement
  - **impacts sur le lien social interne** : conséquences sur la qualité des liens sociaux au sein de l'organisation
  - **impacts sur le patrimoine intellectuel ou culturel** : conséquences sur les connaissances non-explicites accumulées par l'organisation sur le savoir-faire, les capacités d'innovation, les références culturelles communes

- **Impacts financiers** : conséquences pécuniaires

- **Impacts juridiques** : conséquences suite à une non-conformité légale, réglementaire, normative ou contractuelle

- **Impacts sur l'image et la confiance** : conséquences sur l'image de l'organisation, la notoriété, la confiance des clients

### Le traitement du risque et le risque résiduel

La gestion des risques est un processus continu : il faut régulièrement réévaluer les risques, les vulnérabilités et les menaces, et ajuster les mesures de sécurité en conséquence. Tout se passe un peu comme dans une boucle infinie :

- On identifie les risques : à chaque itération, on peut découvrir de nouvelles vulnérabilités ou menaces, et certaines peuvent aussi disparaître.

- On évalue ou réévalue les risques identifiés ; un ancien risque peut bouger sur la cartographie, car :

  - la menace M et/ou la vulnérabilité V associées peuvent être réévaluées (en mieux ou en pire), donc P = M x V peut changer ;
  - l'impact I associé peut être réévalué (en mieux ou en pire), donc R = P x I peut changer.

- On place / déplace les risques sur la cartographie.

- On priorise les risques : les risques les plus éloignés de l'origine sont les plus critiques et doivent être traités en priorité (zone rouge).

- On identifie les risques à traiter : en fonction des moyens disponibles, on va décider de traiter certains risques (prioritaires) et d'en laisser d'autres en attente.

- On met en place des mesures de sécurité adéquates sur les risques choisis ; ces mesures peuvent faire baisser la probabilité P et/ou l'impact I associés au risque.

- On réévalue les risques traités et on détermine le **risque résiduel** (le risque qui subsiste après traitement). Le risque résiduel peut être acceptable ou non, et il peut nécessiter un traitement supplémentaire. Tout cela sera vu à la prochaine itération.

La gestion des risques n'est donc pas un travail ponctuel, qu'on fait une fois pour toutes, mais un processus permanent qui doit être intégré dans la culture de l'organisation. C'est un processus **itératif** (on revient sur les mêmes étapes régulièrement) et **continu** (on ne s'arrête jamais), qui nécessite une surveillance constante et une adaptation aux nouvelles menaces et vulnérabilités. Pour un professionnel de la cybersécurité, l'activité de **veille** est essentielle pour rester à jour sur les nouvelles menaces et vulnérabilités, et pour ajuster les mesures de sécurité en conséquence.
