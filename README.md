# Ports des splitters FTTH

Application web de suivi de l'occupation des ports des splitters FTTH. Chaque splitter principal a 8 sous-splitters (A à H) de 8 ports clients.

Développée par Adel Sidi M'Hamed pour le Département Fibre Optique de RIMATEL, en Mauritanie.

> **Outil interne : le code source n'est pas publié.** Les captures ont été faites avec des données fictives.

## Aperçu

![Vue d'ensemble](captures/01-vue-ensemble.png)
*Chiffres clés du réseau et grille des ports d'un splitter : actifs, libres, à libérer, non relevés.*

![Modifier un port](captures/02-port.png)
*Fiche d'un port : statut, client, interface, état de l'ONT, date de raccordement et historique.*

![Ports à libérer](captures/03-sous-splitters.png)
*Listes d'action : ports résiliés à libérer et sous-splitters où raccorder un nouveau client.*

## Fonctionnalités

- **Grille des ports** de chaque splitter, avec un code couleur par statut : actif, libre, résilié à libérer, réservé, hors service, non relevé.
- **Chiffres clés** : clients actifs, ports libres, résiliés à libérer, sous-splitters saturés.
- **Listes d'action** pour les équipes : ports à libérer et sous-splitters les plus disponibles.
- **Clients non connectés** repérés sur leur port : ONT Down, Dying gasp, Inactive.
- **Recherche** par client, interface ou splitter, filtre par cabinet.
- **Journal des interventions** signé avec le nom de la personne connectée.
- **Travail à plusieurs** : la page se met à jour seule quand un collègue modifie un port.
- Données de départ reprises du fichier Excel de relevé des ports.

## Technologies

Interface en HTML, CSS et JavaScript. Serveur Python (Flask) avec une API JSON et une base SQLite, comptes avec mots de passe hachés.
