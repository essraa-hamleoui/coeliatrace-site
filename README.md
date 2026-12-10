# CoeliaTrace — Passeport Numérique & Assistant IA Sans Gluten

**Coelia** (cœliaque) + **Trace** (traçabilité) : plateforme numérique permettant aux personnes cœliaques en Tunisie d'accéder, via un QR Code, au passeport daté d'un plat et d'interroger **CoeliaTrace Assistant**, une IA qui répond uniquement à partir de fiches sourcées et contrôlées.

> **Note importante :** CoeliaTrace facilite la transparence et l'aide à la décision ; elle **ne remplace jamais un avis médical** et ne garantit jamais qu'un plat est « sans danger ». *(Les données du scénario et du prototype sont fictives à des fins pédagogiques).*

---

## ÉTAPE 1 : Du problème à l'idée

* **Problème :** En Tunisie, une personne cœliaque ne sait pas si un plat est réellement sans gluten (ingrédients, mode de préparation, contamination croisée). L'information reste souvent orale et non vérifiée, alors que la cuisine locale utilise beaucoup de blé (couscous, pâtes, brik, pain) et que le gluten peut se cacher dans les sauces et mélanges d'épices.
* **Cible :**
  * Personnes cœliaques et consommateurs sans gluten.
  * Restaurateurs (établissements 100 % sans gluten ou restaurants classiques proposant des options).
* **Solution :** Plateforme **CoeliaTrace** (`QR Code → passeport du plat`) associée à un assistant IA qui répond exclusivement d'après les fiches vérifiées.

---

## ÉTAPE 2 : Fonctionnalités et originalité

1. **Répondre aux questions du client** sur un plat, d'après sa fiche.
2. **Aider le restaurateur** à remplir sa fiche en repérant les informations manquantes.
3. **Alerter** sur les informations périmées, les échéances proches ou les données contradictoires.

**Originalité et règle de fiabilité :**
* L'assistant répond **uniquement à partir de fiches sourcées, datées et dotées d'un statut clair** (*déclaré / justifié / vérifié*).
* Si une information manque : réponse **« Non disponible »**.
* Jamais de formulation telle que **« Sans danger »** ou **« Garanti »**.
* La valeur ajoutée vient de la **fiabilité et de la traçabilité de l'information**, pas de l'IA seule.

---

## ÉTAPE 3 : Approche IA — RAG + Multi-Agents

* **RAG (Retrieval-Augmented Generation) :** Les fiches et justificatifs évoluent régulièrement ; le modèle s'appuie sur la base de données (MySQL) et la recherche documentaire sur les pièces jointes pour répondre sans inventer.
* **Architecture Multi-Agents :**
  * **Analyste :** cherche et extrait les informations pertinentes dans la fiche et les preuves.
  * **Rédacteur :** formule une réponse claire et compréhensible en quelques secondes.
  * **Contrôleur :** vérifie le statut, les dates et les sources (et renvoie pour correction en cas d'erreur).
* **Réalisme technique :** Démarrage avec 1 agent + un contrôle simple, puis passage à 3 agents dès que le gain de fiabilité est confirmé.

---

## ÉTAPE 4 : Données — Sources, saisie et mise à jour

| Donnée | Source (preuve) | Qui saisit | Mise à jour |
| :--- | :--- | :--- | :--- |
| **Ingrédients, allergènes** | Recette + photo des étiquettes | Restaurateur, aidé de l'agent terrain | À chaque changement |
| **Fournisseurs** | Factures, bons de livraison | Restaurateur / agent terrain | À chaque changement + tous les 3 mois |
| **Pratiques de cuisine** (friteuse, ustensiles, four) | Checklist + photos | Restaurateur + agent terrain | Tous les 3 mois |
| **Statut « Vérifié »** | Contrôle des justificatifs | Vérificateur (diététicien, partenaire envisagé) | Tous les 6 mois |
| **Signalements** | Constat du client | Consommateur | En continu |

### Déploiement terrain & garanties d'actualisation
* **Sur le terrain :** Un agent terrain CoeliaTrace (porteur du projet + étudiants formés) visite le restaurant et remplit la fiche avec le restaurateur sur smartphone (formulaire simple + photos). Démarrage pilote sur **5 à 10 restaurants à Tunis** (~10 plats phares par établissement, en commençant par les 100 % sans gluten).
* **Actualisation garantie (5 mécanismes) :**
  1. Changement d'ingrédient ou de fournisseur → fiche bascule automatiquement en **« À renouveler »**.
  2. Rappels automatiques par **WhatsApp / SMS** avant l'échéance.
  3. Échéance dépassée → statut **« Vérifié » suspendu** et visible publiquement.
  4. **Signalements des clients** en continu.
  5. **Contrôles ponctuels** sur place.
* **Motivation du restaurateur :** Obtention d'un badge visible **« Fiche à jour »**, gage de confiance et de fidélisation d'une clientèle de niche. *(Les périodes de 3 et 6 mois sont des règles internes propres au projet, et non des obligations légales).*

---

## ÉTAPE 5 : Schéma de fonctionnement (2 flux)

### Flux A — Alimenter les données
`Restaurateur + agent terrain (formulaire + photos des preuves)`  
`↓`  
`Base de données MySQL (fiche, statut, dates)`  
`↓`  
`Vérificateur (valide ou demande une correction)`

### Flux B — Répondre au client
`Entrée : QR Code du plat + question du client`  
`↓`  
`Analyste (base + RAG) → Rédacteur → Contrôleur (renvoie si erreur)`  
`↓`  
`Résultat : réponse sourcée + statut + date de vérification`

---

## ÉTAPE 6 : Scénario concret d'utilisation

1. **Saisie :** Le chef Mehdi *(scénario fictif)* remplit la fiche de sa pizza sans gluten avec l'agent terrain : étiquette de farine photographiée (**statut : justifié**), cuisson au four commun déclarée (**statut : déclaré**).
2. **Consultation :** Sarra, cœliaque, scanne le QR Code à table et demande : *« Même four que les pizzas au gluten ? »*
3. **Réponse de CoeliaTrace Assistant :** *« Four commun déclaré, non vérifié récemment (date). Risque de contamination croisée. Confirmez auprès du restaurant. »*
4. **Signalement :** Si Sarra signale une anomalie sur place, la fiche passe immédiatement en **« À renouveler »** et le vérificateur est alerté.

---

## ÉTAPE 7 : Contrainte, enjeu éthique et faisabilité en Tunisie

* **Contrainte technique (coût IA) :** Chaque requête génère un appel au modèle de langage.
  * *Mesures :* Mémorisation (cache) des réponses tant que la fiche ne change pas ; pas d'appel IA pour une simple consultation visuelle du passeport ; régénération uniquement lors d'une mise à jour de la fiche.
* **Enjeu éthique et médical :** Une réponse erronée ou faussement rassurante peut avoir des conséquences graves sur la santé.
  * *Mesures :* Réponses strictement limitées aux fiches (avec statut + date) ; mention **« Non disponible »** en cas de doute ; interdiction du mot **« Garanti »** ; avertissement systématique sur la contamination croisée pour les restaurants classiques ; double contrôle (signalement client + vérificateur humain).
* **Faisabilité en Tunisie :**
  * *Besoin réel :* Forte présence du blé dans la gastronomie locale (couscous, pâtes, brik, pain) et gluten caché dans les sauces/épices. À notre connaissance, aucune solution locale ne propose ce suivi documentaire daté (à confirmer par étude approfondie).
  * *Facilité d'adoption :* Aucune application à installer (accès direct via QR Code dans le navigateur), interface bilingue **français / arabe**, et rappels via **WhatsApp** déjà utilisé au quotidien par les restaurateurs.
  * *Modèle économique et progressif :* Pilote léger sur quelques établissements à Tunis (hébergement et QR Codes à faible coût), puis extension progressive avec test d'un abonnement restaurateur après essai gratuit.
