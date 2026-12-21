# Textes français du portail client (à saisir dans l'administration)

Ces textes restent en anglais sur `support.coderise.fr` parce qu'ils sont **stockés en base** (créés à
l'installation, en anglais) : ni le thème `parcours` ni le pack de langue ne les traduisent. Constat du
21/12/2026, pages publiques seulement (le formulaire d'ouverture de ticket et le suivi de ticket demandent
une connexion et n'ont pas été relus : voir la dernière section).

## Comment les saisir sans casser la version anglaise

Le portail propose le sélecteur EN / FR. **Ne renommez donc pas** les éléments en français : les visiteurs
anglophones verraient du français. Utilisez la traduction par langue d'osTicket : à côté du champ, l'icône de
drapeau (visible parce qu'une langue secondaire est configurée) ouvre la saisie de la version française. Le
texte anglais reste la valeur de base. Le principe est décrit dans `docs/guide-utilisateur.md`,
« Ce qui reste en anglais ».

## État : appliqué en production le 21/12/2026

Les traductions françaises des pages (accueil, remerciement, hors ligne, bannière de connexion), des 8 rubriques
d'aide, des titres de formulaires et de 15 libellés de champs ont été saisies directement dans la table
`ost_translation` (langue `fr`) ; l'anglais, langue principale, est inchangé. Sauvegarde avant : `/var/backups/osticket/osticket-2026-12-21-143714.sql` sur le Droplet.

Piège : une traduction de **page** (type `article`) doit avoir `flags = 8` (« complexe »). Avec `flags = 0`,
osTicket lève « Data consistency error. Translation is not complex » et les pages en français (accueil,
connexion) affichent une erreur fatale. Les traductions de type `phrase` (rubriques, formulaires, champs) ont
`flags = 0`. Le hachage est `substr(md5(étiquette), -16)` avec les étiquettes `page.name:body.<id>`,
`topic.name.<id>`, `form.title.<id>` et `field.label.<id>`.

## 1. Pages (Admin > Gérer > Pages)

### Accueil (type « landing »)

Texte actuel : « Welcome to the Support Center… ». Version française :

```html
<h1>Que souhaitez-vous faire ?</h1>
<p>Choisissez, nous vous guidons : quelques questions, un message, et votre demande part à la bonne personne. Faisons monter votre projet d'un niveau.</p>
```

(C'est la proposition du [README du thème](../deploy/themes/parcours/README.md), « Chaînes et langues ».)

### Bannière de connexion client (type « banner-client »)

Le titre est le **nom** de la page, le paragraphe est son **corps** :

- Titre : « Connexion à %{company.name} » (anglais : « Sign in to %{company.name} »).
- Corps : « Pour mieux vous servir, nous invitons nos clients à créer un compte. »

## 2. Rubriques d'aide (Admin > Gérer > Rubriques d'aide)

Les noms anglais sont visibles par les clients (voir `docs/configuration-osticket.md`). Proposition pour la
version française ; les noms de produits (Matomo, Heatlens, Auditlens, Reportlens) ne changent pas.

| Anglais | Français |
| --- | --- |
| Installation | Installation |
| Usage and configuration | Utilisation et configuration |
| Bug report | Signalement d'un bug |
| Matomo upgrade | Mise à jour de Matomo |
| Priority Support | Support Priority |
| License and billing | Licence et facturation |
| Feature request | Demande d'évolution |
| Other Coderise product | Autre produit Coderise |

Le bouton « Une autre demande » de l'accueil vient du thème et est déjà en français.

## 3. Formulaires (Admin > Gérer > Formulaires)

Formulaire utilisateur par défaut (affiché à la création de compte) :

| Anglais | Français |
| --- | --- |
| Contact Information (titre) | Coordonnées |
| Email Address | Adresse e-mail |
| Full Name | Nom complet |
| Phone Number | Téléphone |
| Ext | Poste |

Formulaire personnalisé « Product details » (voir `docs/configuration-osticket.md`) :

| Anglais | Français |
| --- | --- |
| Product details (titre) | Détails du produit |
| Product | Produit |
| Edition | Édition |
| Matomo version | Version de Matomo |
| Plugin version | Version du plugin |
| Other product (valeur) | Autre produit |
| Other or not sure (valeur) | Autre ou je ne sais pas |

Les valeurs « Heatlens », « Auditlens », « Reportlens », « Matomo 5 » et « Matomo 6 » restent telles quelles.
Les listes de choix se traduisent valeur par valeur, comme les champs.

Formulaire du ticket par défaut (« Ticket Details » et ses champs, par exemple « Issue Summary » et « Issue
Details ») et formulaire « Company » : leurs libellés exacts n'ont pas été relus en production. Ouvrez-les
dans l'administration, puis traduisez-les sur le même modèle (« Résumé de la demande », « Détail de la
demande », « Société »).

## 4. Ce qui ne se règle pas ici

- **Fuseaux horaires** de la création de compte (« Africa/Abidjan »…) : noms techniques d'osTicket, non
  traduits. À ne pas toucher.
- **Pages derrière connexion** (ouverture d'un ticket, suivi) : non vérifiées. Après avoir saisi les
  traductions ci-dessus, parcourez-les connecté en français et notez ce qui reste en anglais.
