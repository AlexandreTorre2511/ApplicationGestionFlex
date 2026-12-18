# Atelier du Climat · Suivi des inters

App de suivi des interventions des trois marques AZUR BTP : Dépannage 06, Atelier du Climat et Remis à Neuf.
Reprise du module « Suivi des inters » de l'app ETHEREA Services, avec un filtre par marque.

App web installable sur téléphone (Safari : Partager > Sur l'écran d'accueil ; Chrome : Installer l'application).

## Ce que fait l'app

- Inters : client, date, prestation, prix HT, statut (devis envoyé, devis validé à planifier, planifié, terminée ; une inter annulée se supprime), règlement (facture ou espèces), notes. Bilan du mois par marque : CA réalisé, marge après paie, inters à venir.
- Facture : inters terminées à facturer, à cocher une fois la facture faite.
- Répartition : sur une inter facturée, 10 % du prix HT reviennent à AZUR BTP. Le reste, après la paie des intervenants, est partagé entre Khalil et Alex selon le pourcentage choisi sur chaque inter (repris par défaut de la dernière inter saisie). Totaux du mois dans l'onglet Paie.
- Paie : ce qui reste à virer à chaque intervenant, inter par inter.
- To do : tâches communes ou rattachées à une marque.
- Choix de la marque en haut de l'écran : l'en-tête prend la couleur de la marque et tous les chiffres sont filtrés.

## Charte

Logo : celui d'Atelier du Climat dans l'en-tête (`assets/logo-atelier-du-climat.png`). Icône d'app : le toit, le flocon et la ligne tricolore du logo, sur fond blanc.

Couleurs reprises du logo Atelier du Climat : bleu marine #03244C (textes, boutons, sélection), fond #F6F8FB, bleu #0063BB (montants à traiter, statut planifié), rouge #DF181B (compteurs), ligne tricolore bleu, gris, rouge sous l'en-tête. Polices Montserrat (titres, comme le logo) et Figtree (texte). Les trois marques gardent chacune leur couleur de repère.

## Données

Pas de base de données ni de compte : les données sont enregistrées dans le navigateur de l'appareil.
Bouton de sauvegarde en haut à droite : exporter un fichier JSON, puis l'importer sur un autre appareil (l'import remplace les données de l'appareil).
Exporter régulièrement : vider les données du navigateur efface le suivi.

## Mise en ligne

GitHub > Settings > Pages : Source = Deploy from a branch, branche `main`, dossier `/ (root)`.
Adresse : https://alexandretorre2511.github.io/ApplicationGestionFlex/
