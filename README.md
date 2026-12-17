# Flex BTP · Suivi des inters

App de suivi des interventions des trois marques AZUR BTP : Dépannage 06, Atelier du Climat et Remis à Neuf.
Reprise du module « Suivi des inters » de l'app ETHEREA Services, avec un filtre par marque.

App web installable sur téléphone (Safari : Partager > Sur l'écran d'accueil ; Chrome : Installer l'application).

## Ce que fait l'app

- Inters : client, date, prestation, prix HT, statut (à planifier, planifié, terminée, annulée), règlement (facture ou espèces), notes. Bilan du mois par marque : CA réalisé, marge après paie, inters à venir.
- Facture : inters terminées à facturer, à cocher une fois la facture faite.
- Répartition : sur une inter facturée, 10 % du prix HT reviennent à AZUR BTP. Le reste, après la paie des intervenants, est partagé entre Khalil et Alex selon le pourcentage choisi sur chaque inter (repris par défaut de la dernière inter saisie). Totaux du mois dans l'onglet Paie.
- Paie : ce qui reste à virer à chaque intervenant, inter par inter.
- To do : tâches communes ou rattachées à une marque.
- Choix de la marque en haut de l'écran : l'en-tête prend la couleur de la marque et tous les chiffres sont filtrés.

## Charte

Logo : un F construit en trois pièces assemblées, une par marque. Le piquet bois pour Remis à Neuf, le bras orange pour Dépannage 06, le bras bleu pour Atelier du Climat. Planche complète dans `assets/charte.svg`.

Couleurs, ombres et polices reprises de l'app Flex : encre #1C0B3B, fond #FBF9FF, teinte #F5F1FE, indigo #4A1FF5, dégradé indigo, magenta, rose, ambre pour les boutons d'action. Polices Bricolage Grotesque (titres) et Figtree (texte). Couleurs des marques alignées sur Flex : Dépannage 06 #E85A12, Atelier du Climat #1E6FF0, Remis à Neuf #9A7A52.

## Données

Pas de base de données ni de compte : les données sont enregistrées dans le navigateur de l'appareil.
Bouton de sauvegarde en haut à droite : exporter un fichier JSON, puis l'importer sur un autre appareil (l'import remplace les données de l'appareil).
Exporter régulièrement : vider les données du navigateur efface le suivi.

## Mise en ligne

GitHub > Settings > Pages : Source = Deploy from a branch, branche `main`, dossier `/ (root)`.
Adresse : https://alexandretorre2511.github.io/ApplicationGestionFlex/
