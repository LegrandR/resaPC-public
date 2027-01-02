## Pre-release : 2026-01-03
 - Création d'un dépôt github
 - Ajout de la licence, liste des auteurs et politique de confidentialité
 
## v0.1.0beta : 2026-01-04
 - rédaction du README
 - Corrections multiples d'erreur de comportement du planning général
 - Ajout d'options de menu pour annuler les placements
 - Modification du layout général du planning personnel : ajout de visuels pour les tickets et menus contextuels pour modification des tickets
 - Corrections de bugs associés à l'interface du planning personnel
  
## v0.2.0beta : 2026-01-05
 - Ajout d'une condition de détection de conflit lié aux utilisateurs : il est interdit de créer un créneau pour lequel l'utilisateur a déjà un autre créneau qui chevauche
 - Bug : "Refuser la demande" n'efface pas tout le temps une demande dans le planning global
 - Amélioration du scrolling automatique dans le planning global
 - Bug : A la mise à jour, les créneaux temporaires voyaient leur hauteur réduite
 - Le marquage des conflits est maintenant appliqué lorsqu'on utilise la fonction "Accepter" (de la même manière que la fonction "Vérifie")
 - Correction du bug #7 lié à la fonction "annuler"
 - Ajout d'un système de notes plus complet associés aux créneaux
 - Ajout d'un système de messagerie entre utilisateur et administrateur associés aux tickets
   
## v0.3.0beta : 2026-01-06
 - Modification de l'UI "Gestion des activités" pour permettre une pré-saisie du nombre d'élèves et du type de salle en fonction de l'activité
 - Création de deux nouveaux rôles "laboratoire" et "Gestionnaire"
 - Modification du mode "lock" : un nouveau bouton apparait sur les comptes éditeur pour verrouiller l'édition des autres comptes éditeurs
 - Modification raccourci administrateur : un bug renvoyait vers les tickets personnels au lieu de l'interface de gestion des tickets
  
## v0.4.0beta : 2026-01-07
 - Bug fix : un créneau déjà placé par un administrateur n'est pas replacé de nouveau quand on lance le placement automatique. Seuls les créneaux issus de la zone de demandes sont placés automatiquement
 - Ajout d'un menu sous le clic droit : placer ce créneau, permettant un placement automatique du créneau concerné
 - Placement "Auto" place automatiquement les créneaux sous conflit (rouge), les créneaux sous demande de modification (violet) et les créneaux de la zone "demandes"
 - Ajout d'une logique d'épinglage pour interdire le placement automatique et le déplacement de créneau (fonctionne pour tout type de créneau. Ils sont ignorés de la fonction placement automatique et ne peuvent pas être déplacé par cette dernière)
  
## v0.5.0beta : 2026-01-16
 - Reprise du planning pour restructuration complète : implémentation du planning générale V2
  
## v0.6.0beta : 2026-01-22
 - Réécriture de la database pour utiliser une logique multi-établissement
 - utilisation généralisé de wrapper sur les appels DB pour assurer l'utilisation d'un filtre établissement relatif à l'utilisateur
  
## v0.7.0beta : 2026-01-26
 - Modification du système d'inscription et de promotion des administrateurs
 - Ajout d'utilisateur virtuel
  
## v0.8.0beta : 2026-01-26
 - Refonte du système d'importation : utilisation directe de PDF ou ICS dans l'application
  
## v0.9.0beta : 2026-01-29
 - Audit de sécurité et amélioration du code vis à vis de la sécurité de l'application
 - Ajout pepper dans l'encodage des mots de passe.
  
## v0.10.0beta : 2026-01-31
 - Audit de performance et amélioration des performances générales de l'application : refactorisation et modification des queries
  
## v0.11.0beta : 2026-02-01
 - Ajout outils de monitoring et logging.
  
## v0.12.2 : 2026-02-15
 - Ajout politique CSP
 - Ajout système de rotation des secrets applicatifs
 - Corrections de bugs divers
 - Amélioration du logging d'erreurs
 - Ajout multiples CSV pour classe/salle/activités
  
## v0.13.0 : 2026-02-19
 - Corrections de bugs multiples dans le planning générale
 - Ajout d'une interface d'édition des alias et clés de reconnaissance pour l'importation de planning.
 - Correction d'erreur d'affichages.
 - Ajout de l'export pdf par jour et par semaine.

## v0.14.0 : 2026-03-20
 - Implémentation d'un worker asynchrone
 - Mise en place de sauvegarde globale par établissement (snapshots)

## v0.15.0 : 2026-03-22
 - Implémentation du menu "Mes protocoles"

## v0.16.0 : 2026-03-22
 - Implémentation de workers multiples.
  
## v0.17.0 : 2026-03-30
 - Amélioration de la prise en charge de l'expiration de session
 - Amélioration de la typographie dans les protocoles
 - Amélioration de fenêtres de confirmation
 - Amélioration de la gestion de la liste du matériel pour les protocoles
 
## v0.18.0 : 2026-04-16
 - Amélioration de la logique de suppression de comptes
 - Les emails envoyés sur les boites professionnels arrivent maintenant de manière fiable
  
## v0.19.0 : 2026-04-25
 - Implémentation d'une version de démonstration (beta)
 - Amélioration mineur des notations scientifiques et mise en page de l'export pdf pour les protocoles
 - Correction d'un but empêchant la génération de l'export pdf pour les protocoles
 - Ajout d'un formulaire de demande d'inscription d'un établissement.

## v0.19.1 : 2026-04-26
 - Amélioration de l'interface de réservation

## v0.20.0 : 2026-05-01
 - Ajout de pièces jointes pour les notes de protocole
 - Ajout d'un quota utilisateur pour ces pièces jointes
 - Modification de l'export PDF pour inclure des images dans les notes de protocole.

## v0.21.0 : 2026-05-05/1
 - Ajout d'extensions pour les images téléversées
 - Changement de standard de stockage pour AVIF
 - Ajout application mobile pour téléversement d'images/fichiers

## v0.22.0 : 2026-05-05/2
 - Mise à jour php 8.2 vers php 8.4

## v0.22.1 : 2026-05-06
 - Amélioration du fonctionnement de l'interface de rapport de bugs
 - Amélioration du fonctionnement de l'interface d'envoi de messages
 
## v0.23.0 : 2026-05-15
 - Implémentation d'un système de news
 - Correction d'un bug empêchant un gestionnaire d'avoir accès au planning général

## v0.24.0 : 2026-05-27
 - Implémentation d'une application mobile PWA pour les opérations simples de consultation

## v0.24.1 : 2026-06-01
 - Implémentation d'une application mobile pour visiteur : consultation du planning d'une classe

## v0.24.2 : 2026-06-04
 - Correction de bugs : 
	- les tickets traités ou supprimé n'apparaitront plus dans la zone de demandes
	- le saut de date journalier faisait parfois sauter plusieurs années
	- le filtre de tickets déjà existant dans le processus d'import va maintenant ignorer les tickets traités ou supprimés
	- les tickets "toute l'année" seront maintenant correctement interprété dans le processus d'import d'emploi du temps
 - Amélioration du placement auto : maintenant le système cherchera à placer un même utilisateur dans la même salle si les créneaux se suivent.
 - Ajout d'une option d'export de planning dans /laboratory/planning
 
## v0.24.3 : 2026-06-05
 - amélioration de la géométrie du planning général

## v0.24.4 : 2026-06-06
 - amélioration du processus d'importation des emplois du temps : création d'une grille de prévisualisation
 - amélioration de l'affichage des conflits dans le cas où des classes sont partagées en groupes dont l'effectif est inférieur à 100%
 - ajout d'une option de création de planning PDF par utilisateur
 - ajout d'une option de génération pdf en portrait
 - ajout d'un filtre de mise en avant dans le planning général

## v0.24.5 : 2026-06-07
 - ajout d'un modificateur avec la touche "ctrl" :
   - affichage des notes par survol de la souris en appuyant sur ctrl
   - affichage de l'heure dans le planning en appuyant sur ctrl
   - déplacement d'un créneau avec modification automatique de l'heure avec ctrl + déplacement
 - modification de divers menus pour inclure un champ de recherche
 - ajout copier/coller de créneau
 - ajout d'une bascule pour changer les couleurs des créneaux en fonction des activités
 - modification de l'interface de gestion des activités pour y modifier leurs couleurs
 
## v0.25.6 : 2026-06-11
 - ajout d'un redimensionnement de créneau avec enregistrement automatique de l'heure par appuis sur ctrl + clic
 - modification de l'interface de création d'une demande de matériel pour y inclure une sélection de créneau
 
## v0.25.7 : 2026-06-12
 - fiabilisation de la detection du mode édition
 - ajout entrée/sortie automatique du mode édition lors de la création directe de créneau et de la consultation des demandes

## v0.25.8 : 2026-06-13
 - ajout d'une option pour afficher/cacher le mot de passe sur la page d'authentification
 - possibilité de modifier l'ordre des salles affichées dans les planning

## v0.25.9 : 2026-06-15
 - ajout d'une nouvelle relation entre les utilisateurs : la représentation. Un utilisateur peut représenter un autre utilisateur virtuel ou non pour réaliser des demandes de création de créneau et de modification de créneau en son nom

## v0.25.10 : 2026-06-18
 - ajout couper/coller d'un créneau (ctrl+x/v)
 - modification de l'UI planning général et planning laboratoire pour basculer en vue jour/semaine et plein écran
 - correction d'un bug qui empéchait le rôle laboratoire de réaliser les exports pdf
 - modifications mineures sur la structure des exports pdf
 - ajout d'un menu pour modifier les couleurs par défaut

## v0.25.11 : 2026-06-20
 - modification du système de journal
 - ajout d'onglet pour supprimer complétement certaines données liées à l'établissement
 
## v0.25.12 : 2026-06-27
 - correction d'un bugde formatage empéchant la reception d'email sur certaines boites
 - modification du processus de validation de certaines opérations administrateur critiques : une demande de confirmation de mot de passe est redemandé
 - les administrateurs ne sont plus autorisé à modifier l'email des utilisateurs. Les emails sont uniquement modifiables de manière individuelle
 
## v0.25.13 : 2026-07-21
 - remplacement et optimisation du système anti-spam et detection de robots

## v0.25.14 : 2026-08-03
 - correction d'un bug qui empéchait le téléversement de nom de fichiers avec certains caractéres
 - correction d'un bug lors du déplacement de créneau revenant à leur position initiale (couleur non rétablie)

## v0.26.0 : 2026-08-10
 - renforcement structurel du chiffrement et du cloisonnement inter-établissement
 - ajout d'une option pour autoriser ou non l'accés visiteur au niveau de l'établissement

## v0.26.1 : 2026-08-14
 - implémentation d'une architecture modulaire pour le chargement de fonctionnalités
 - passage des outils de gestions des protocoles en fonctionnalité modulaire

## v0.26.2 : 2026-08-26
 - correction de bugs d'interfaces diverses
 - modification de certaines indications dans l'interface
 - ajout d'un menu pour édition plus compléte d'un créneau récurrent à partir de l'interface de modification
 
## v0.26.3 : 2026-08-27
 - ajout modules "Vie de classe" : Plan de classe, Trombinoscope, assistant d'appels (désactivé par défaut)
 - ajout d'un champ de confirmation relatif au droit à l'image avant d'utiliser le module "Trombinoscope"
 - modification du système de colorisation des créneaux avec colorisation croisée Activité/Niveau
 - correction d'un bug dans le wizard d'importation des emplois du temps
 - ajout de l'activité dans le textes d'information des créneaux

## v0.26.4 : 2026-09-01
 - correction d'un bug empéchant un utilisateur de réaliser un "bug report"
 - correction d'un bug empéchant les paramètres de marges d'être réellement utilisé pour les exports pdf
 - ajout d'une consultation lecture seule du planning général pour les utilisateurs
 - amélioration de la visibilité des horaires de début et fin d'un créneau lors d'un déplacement avec changement d'horaire.

## v0.26.5 : 2026-09-04
 - implémentation d'une logique de verrou par zone pour les utilisateurs laboratoires et gestionnaires
 - correction de bugs divers
 
## v0.26.6 : 2026-09-06
 - corrections de bugs divers lié au renouvellement des données côté client
 - correction d'un bug lié au placement d'un créneau avec demande de modification
 - ajouts de divers menu clic droit pour les créneaux avec demande de modification

## v0.27.0 : 2026-09-10
 - implémentation d'une feuille de préparation du matériel pour le laboratoire
 - amélioration du fonctionnement des UI planning général et laboratoire

## v0.27.1 : 2026-09-12
 - correction d'un bug qui empéchait de déplacé un créneau d'un jour à un autre
 - implémentation d'un nouveau panneau de filtre des planning
 - correction d'un bug qui empéchait de placer un créneau dans une salle recement créé
 - ajout d'une fonctionnalité d'export du trombinoscope
 - correction d'un bug d'affichage relatif au verrouillage d'horraires

## v0.27.2 : 2026-09-19
 - correction d'un bug d'affichage de l'état du serveur sur les applications mobiles
 - amélioration de l'affichage du brouillon pour les créneaux récurrents

## v0.27.3 : 2026-09-21
 - correction d'un bug qui empéchait la sauvegarde d'un créneau
 - correction d'un bug de sécurité qui interdisait la modification d'un protocole

## v0.27.4 : 2026-09-26
 - correction d'un bug qui interdisait de voir la visualisation concernant les demandes de modification
 - ajout d'un rappel dans la zone de demande concernant les demandes de modification
 - correction du comportement de l'affichage des demandes expirées dans le planning général
 - mise en mémoire locale du choix de colorisation du planning
 - corrections de bugs divers

## v0.28.0 : 2026-10-05
 - modification mineurs d'interfaces des plannings
 - ajout d'une option établissement pour permettre aux utilisateurs d'inviter d'autres utilisateurs
 - mécanisme d'invalidation de cache pour les protocoles
 - réécriture du systèmed d'information
 - modification de la politique de format du mot de passe
 - implémentation d'une double authentification optionnelle
 - refonte du système de sauvegarde établissement

## v0.29.0 : 2026-10-11
 - ajout d'une interface de gestions des documents
 - ajout d'une interface de création de schémas
 - amélioration de l'intégration d'images et de schémas dans les protocoles
 - corrections de bugs divers

## v0.30.0 : 2026-10-19
 - il est maintenant possible d'associer plusieurs protocoles à une demande de matériel
 - ajout d'une interface permettant de définir des plages horaires reservées pour des examens
 - ajout de boutons permettant de basculer d'un ticket au jour ou créneau concerné dans le planning
 - alignement de l'interface de filtres et recherches entre les vues administrateur et laboratoire

## v0.31.0 : 2026-10-31
 - ajout d'un module de planification d'examens : banalisation de salles, de classes et de personnels sur une période, gestion des épreuves et du tiers-temps, affectation des surveillants, placement des candidats, plan d'examen et convocations en PDF
 - affichage des surveillances d'examen dans le planning personnel
 - ajout d'un module de tirage aléatoire d'élèves, avec statistiques par catégorie et constitution de groupes
 - nouveau planning personnel : fiche du créneau au clic, affichage des jours fériés et des vacances, bouton « Planning des représentés », raccourcis clavier
 - ajout d'une page « Disposition des plannings » pour personnaliser par établissement le contenu des créneaux et des infobulles
 - ajout d'un réglage des informations affichées dans l'en-tête des salles du planning général
 - laboratoire : recherche et filtres dans la liste des demandes, pagination des demandes en attente, accès direct au créneau concerné dans le planning
 - éditeur de schémas : flèches de trait personnalisables, outil polygone, déplacement des jonctions, pas fin avec la touche Ctrl
 - possibilité de redimensionner les images dans les textes des protocoles
 - corrections de bugs divers
 
## v0.31.1 : 2026-11-06
 - ajout des épreuves à passages (oraux, ECE, épreuves pratiques), en module optionnel du planificateur d'examens : chaque candidat passe à son tour devant un évaluateur
   - réglages de l'épreuve : durée des passages, pauses, nombre de candidats par évaluateur, postes par salle, contraintes (dispenses, temps supplémentaire, indisponibilités, élèves d'un professeur confiés à un autre évaluateur)
   - plusieurs modes de remplissage : chronologique, équilibré par demi-journée, regroupement par classe, réserve de places, répartition entre évaluateurs au prorata de leurs heures
   - planning des passages consultable par épreuve, par évaluateur ou par classe, avec un tableau récapitulatif de la charge de chaque évaluateur
   - retouche des passages à la main, par glisser-déposer ou depuis la fiche de l'élève, en ne proposant que les choix possibles
   - diffusion aux évaluateurs sur l'application mobile, avec une anonymisation des candidats possible jusqu'à l'heure de passage
   - relevé de présence sur mobile ou depuis l'ordinateur
   - exports PDF : planning des passages, convocations des candidats, feuilles d'évaluateur avec émargement
 - planificateur d'examens : un seul compte peut modifier un examen à la fois (mode édition), les autres le consultent en lecture seule
 - planificateur d'examens : la grille « Surveillance/Évaluation » affiche l'occupation de chaque surveillant et les plages disponibles des personnels, et permet de vider ou de placer automatiquement un jour ou une salle
 - planificateur d'examens : les comptes virtuels peuvent être affectés aux surveillances ; les convocations de surveillance sont désormais annoncées par une news plutôt que par e-mail
 - sessions : une session se ferme après 2 heures d'inactivité ; un bandeau prévient avant l'expiration
 - planning personnel : les créneaux comportant une demande de matériel apparaissent en vert
 - l'infobulle de la pastille « +n » affiche la couleur d'état des créneaux regroupés
 - les compteurs de la page de gestion des demandes se mettent à jour plus rapidement
 - corrections de bugs divers et renforcement de la sécurité
 
## v0.32.0 : 2026-11-15
 - les nouvelles versions des plannings général, laboratoire et personnel deviennent définitives : le lien de retour vers l'ancienne version disparaît
 - plannings général, laboratoire et consultation : l'espace sous la barre de navigation est réduit, pour afficher davantage de planning
 - l'effectif des créneaux s'affiche désormais sous la forme d'un simple nombre (le détail « Élèves : n » reste dans l'infobulle)
 - l'infobulle de la pastille « +n » montre les éléments regroupés, chacun à sa place dans le texte
 - nouveau réglage d'établissement pour choisir les badges affichés sur les créneaux : récurrent (R), exceptionnel (E) ou les deux
 - page « Disposition des plannings » : nouvel onglet « Réglages généraux », qui regroupe les badges R/E et les informations de l'en-tête des salles
 - planning personnel : les lignes de la grille suivent le pas horaire de l'établissement, avec des repères horaires plus lisibles
 - planning personnel : le bouton « Télécharger ma convocation » revient pour les surveillances d'examen
 - l'export PDF du planning laboratoire utilise maintenant la disposition propre au laboratoire
 - créneaux récurrents : la modification « cette occurrence et les suivantes » s'applique correctement à toute la suite de la série
 - une occurrence modifiée seule devient un créneau exceptionnel, détaché de sa série
 - gestionnaires : droits clarifiés. Ils consultent et modifient les notes des créneaux de leurs zones et peuvent lire la note du laboratoire. Seul le laboratoire peut accepter ou refuser les demandes de matériel ; les gestionnaires suivent leurs échanges en lecture.
 - le bouton « Refuser la demande » n'apparaît plus sur une demande déjà refusée ou déjà acceptée
 - application mobile : les notes d'un créneau sont en lecture seule quand on consulte le planning d'un collègue
 - import des emplois du temps : l'analyse du fichier se fait en arrière-plan, avec un indicateur d'attente
 - compte : le nombre de tentatives de mot de passe est limité lors d'un changement de mot de passe ou d'une suppression de compte
 - correction d'un bug qui empêchait d'ouvrir la page de modification d'un créneau
 - renforcement général de la sécurité et de la fiabilité de l'application

## v0.33.0 : 2026-11-19
 - gestionnaires : accès retrouvé au laboratoire (planning, préparation, demandes de matériel, protocoles), sur tout l'établissement
 - plannings : la grille s'adapte à la taille de l'écran et affiche davantage d'informations sur grand écran ou en plein écran
 - planificateur d'examens : travail à plusieurs facilité, la saisie en cours n'est plus perdue quand un collègue modifie l'examen ; affichage adapté au téléphone
 - épreuves à passages : explications plus claires et convocations PDF en A4 portrait
 - éditeur de schémas : enregistrement toujours accessible, confirmation avant de fermer sans enregistrer, palette plus lisible
 - import de protocoles avec schémas : choix d'ajouter ou de remplacer les schémas avant l'import
 - export PDF des protocoles plus rapide
 - application mobile : lien « Modifier sur le web » pour ses propres protocoles, sur tablette
 - corrections et améliorations diverses

## v0.33.1 : 2026-11-20
 - demandes de matériel : changement de créneau possible sur le web et dans l'application mobile, y compris pour reporter une demande expirée sur un nouveau créneau
 - mon planning : nouvelle icône des messages sur les créneaux avec une demande, qui signale les nouveaux messages ; la conversation s'ouvre par un clic droit
 - mon planning : barre réorganisée, les boutons ne bougent plus d'une semaine à l'autre ; retour automatique au planning après une demande
 - « Mes demandes » : demandes classées par date du créneau, sur le web et dans l'application mobile
 - éditeur de schémas : copier-coller amélioré
 - titres de protocole longs abrégés dans « Mes demandes » et le planning du laboratoire
 - plus de demande possible sur un créneau déjà passé
 - site d'information : présentation de ResaPC, documentation et démonstration en ligne, sur une adresse dédiée
 - sécurité : la session est mieux protégée ; tout le monde devra se reconnecter une fois, sur le web comme dans l'application mobile
 - corrections et améliorations diverses

## v0.34.0 : 2026-12-10
 - plannings général, laboratoire et consultation : nouveau bouton « Inverser les axes » pour afficher les salles en lignes et les heures en colonnes, en jour comme en semaine ; votre choix est mémorisé
 - en affichage inversé, toutes les actions habituelles restent disponibles : déplacer, redimensionner, sélectionner, copier-coller, glisser une demande
 - export PDF possible dans l'affichage inversé, sur le planning général, laboratoire et consultation
 - page « Disposition des plannings » : les créneaux peuvent avoir une présentation propre à l'affichage inversé, avec un aperçu dans l'éditeur
 - petits créneaux plus lisibles : textes abrégés et alertes regroupées quand la place manque
 - application mobile : consultation du planning général (à activer par l'administrateur de l'établissement) et actualisation des listes en glissant vers le bas
 - planning personnel : une demande acceptée reste visible sur son créneau ; maintenir Ctrl affiche le détail des demandes
 - messages : une seule entrée « Messages » regroupe toutes les conversations d'un créneau
 - demandes de matériel : le matériel suit sa séance quand celle-ci est déplacée, même vers une autre semaine
 - gestion des demandes : refus possible directement depuis la liste ; un refus ne retire plus les séances déjà validées ou passées
 - corrections et améliorations diverses

## v0.34.1 : 2026-12-23
 - à savoir : sur un ordinateur partagé, chaque compte a désormais ses propres données de travail des plannings (brouillons non enregistrés, presse-papiers, déplacements en attente). Les brouillons laissés avant la mise à jour sont perdus, une seule fois
 - plannings : préférences d'affichage, « Mes zones », filtres, mode Récurrence et dernière date consultée sont mémorisés pour chaque compte, et non plus pour l'ordinateur
 - comptes inactifs : un compte sans connexion depuis 12 mois devient un compte sans accès, après un préavis par e-mail au moins 30 jours avant (se connecter suffit à l'annuler). Rien n'est supprimé : le nom, le rôle et le planning restent, et une nouvelle invitation de l'administrateur rend le compte et ses contenus privés à son auteur
 - assistant « Nouvelle année » : nouvelle étape « Comptes inactifs », pour vérifier la liste et conserver les comptes à garder
 - notes de protocole : les visibilités « Propriétaire » et « Laboratoire » sont réunies en « Propriétaire et laboratoire » ; les notes « Propriétaire » existantes deviennent lisibles par le laboratoire
 - import d'une liste d'élèves : l'import complète la liste au lieu de la remplacer ; les élèves retrouvés gardent leurs données, et un élève absent du fichier n'est retiré que s'il est coché et confirmé à l'aperçu
 - listes de matériel : un responsable peut retirer une liste publique de la diffusion (elle redevient privée), seul son auteur peut la supprimer ; l'export PDF d'un protocole inclut ses listes de matériel associées
 - planning général : « Prioriser cette réservation » déplace réellement les créneaux déjà en place, qui repassent en demande ; « Libérer » les créneaux fixés est enregistré immédiatement
 - laboratoire : la feuille de préparation passe de Jour à Semaine d'un clic, et son PDF reprend exactement les filtres affichés à l'écran
 - demandes : « vider la corbeille » de l'onglet des demandes expirées ne touche plus qu'aux demandes expirées
 - formulaire de demande : nouveau bouton « ← Retour » pour revenir au planning d'origine
 - le badge « Demandes de matériel » et les messages non lus se mettent à jour en direct sur les plannings général et laboratoire
 - plannings : la position dans la grille est conservée à la sortie du plein écran
 - réglages de l'établissement et remplacements de salles : les modifications attendent le bouton « Enregistrer (n) » au lieu de partir aussitôt
 - en-têtes de salle plus lisibles, textes des créneaux du planning personnel et du laboratoire qui ne débordent plus, tailles de fichiers affichées à la française (Ko, Mo)
 - accepter une invitation n'affiche plus de page d'erreur
 - confidentialité : politique de confidentialité consultable par le lien « Confidentialité » en pied de page ; l'adresse IP d'une demande d'inscription est effacée dès son traitement et la demande est supprimée 6 mois après ; un établissement désactivé est effacé un an après sa désactivation
 - aide en ligne relue et corrigée sur l'ensemble des pages
 - renforcement de la sécurité et corrections diverses

## v0.35.0 : 2026-12-28
 - à savoir : un changement d'adresse e-mail en attente au moment de la mise à jour est à redemander
 - signaler une image : un bouton en forme de drapeau permet de signaler à l'administration une image ou un schéma déposé par une autre personne. L'image est masquée pour tous dès le premier signalement, jusqu'à la décision d'un administrateur ; l'auteur ne sait pas qui a signalé
 - administrateurs : nouvelle page « Modération » pour conserver ou retirer une image signalée, et pour restreindre ou suspendre un compte (envoi de fichiers, publication, connexion). Le motif est obligatoire et la personne est prévenue par e-mail
 - administrateurs : chaque établissement a maintenant un administrateur « responsable », seul à pouvoir nommer ou écarter un autre administrateur ; ce rôle se transmet depuis « Mon compte », et un administrateur peut demander la succession d'un responsable absent
 - « Mon compte » : un administrateur, un gestionnaire ou un compte laboratoire peut demander un rôle ayant moins de droits, à confirmer par e-mail
 - « Mon compte » : le changement d'adresse e-mail se confirme en deux fois, depuis l'adresse actuelle puis depuis la nouvelle ; il peut être annulé pendant 48 heures
 - documents : ajout de fichiers depuis le téléphone par un QR code, ou d'une image par son adresse internet ; un QR code ne sert qu'à un seul envoi
 - protocoles : les pièces jointes s'ajoutent dès la création du protocole ; elles s'affichent en vignettes, s'ouvrent en grand et ont leur propre menu
 - protocoles : une image hébergée sur un autre site n'est plus affichée directement, un lien la remplace ; son auteur peut la copier dans ses documents pour qu'elle s'affiche de nouveau
 - protocoles : une image qui vient d'être envoyée apparaît d'abord comme « Image en préparation » pour les autres lecteurs ; les photos prises en hauteur sont plus nettes
 - protocoles : un avertissement s'affiche si vous modifiez un protocole utilisé par une demande de matériel imminente, et le planning du laboratoire signale les protocoles modifiés récemment
 - notes de protocole : toute personne qui peut lire un protocole peut maintenant y ajouter une note, privée par défaut ; l'auteur du protocole peut masquer une note publique aux autres lecteurs, sans la supprimer
 - export PDF d'un protocole : l'auteur indiqué en tête est de nouveau celui du protocole, même si des notes d'autres personnes y figurent
 - protocoles : le matériel personnalisé se réordonne par glisser-déposer ; il est désormais affiché dans l'application mobile
 - éditeur de schémas : nouveaux éléments, potence simple, potence avec noix et tige, ressort
 - éditeur de plan de salle : la salle s'agrandit et se réduit directement à la souris, les poignées sont plus grandes, et un panneau indique les éléments obligatoires manquants et le résumé du plan
 - mon planning : les flèches de semaine passent directement par-dessus les semaines de vacances ; les jours fériés et les vacances restent toujours lisibles
 - demandes : une demande récurrente déjà commencée peut de nouveau être modifiée, à partir de sa prochaine date
 - confidentialité : nouvelle page « Conditions d'utilisation » et politique de confidentialité complétée (modération, signalements, origine des fichiers déposés) ; un fichier supprimé est effacé définitivement du serveur après 7 jours
 - site d'information : documentation mise à jour
 - thèmes clair et sombre : textes et boutons plus lisibles
 - traitements en arrière-plan (PDF, images, e-mails) plus rapides à démarrer
 - renforcement de la sécurité et corrections diverses

## v0.36.0 : 2027-01-01
 - à savoir : chaque fichier envoyé est limité à 10 Mo, pièces jointes des notes comprises
 - « Mes documents » : la page rassemble maintenant tous vos fichiers, y compris ceux joints à vos notes, avec un filtre par origine, un tri et l'indication du protocole qui les utilise ; elle s'ouvre directement depuis le menu
 - photos : deux boutons tournent une photo à gauche ou à droite, sans perte de qualité ; la nouvelle orientation est enregistrée à la fermeture de la fenêtre et reprise partout, export PDF compris
 - photos : elles sont réduites sur votre appareil avant l'envoi, depuis l'ordinateur, le téléphone ou l'application mobile ; l'envoi est plus rapide
 - envoi par téléphone : un envoi trop lourd ou une coupure de réseau est annoncé clairement
 - la même fenêtre affiche les images, les PDF et les fichiers sur « Mes documents », la page d'un protocole et sa modification
 - stockage : chacun est compté pour les fichiers qu'il dépose ; les notes d'un collègue sur votre protocole n'occupent plus votre espace. Un compte qui dépasse son plafond garde ses fichiers, seul l'ajout est refusé
 - notes de protocole : supprimer une note supprime aussi ses fichiers
 - export PDF d'un protocole : une photo en hauteur n'est plus coupée en bas de la page
 - menu : il se replie derrière le bouton ☰ sur les écrans de moins de 1200 pixels de large
 - renforcement de la sécurité et corrections diverses

## v0.36.1 : 2027-01-02
 - à savoir : si vous avez téléchargé un export PDF ou iCal du planning avant cette mise à jour, refaites-le pour les semaines A et B à partir du 4 janvier
 - semaines A et B : l'alternance ne se décale plus au passage de la nouvelle année ; la semaine du 4 janvier est bien une semaine A
 - plannings : les réservations en semaine A ou B prévues à partir du 4 janvier ont été replacées sur la bonne semaine, le même jour et dans la même salle
 - administrateurs : dans les options du planning, changer le début de l'année ne modifie plus la case « La première semaine de l'année scolaire est une semaine A » ; l'assistant « Nouvelle année scolaire » reprend votre réglage si l'année est déjà réglée
 - import d'emploi du temps : « semaine paire » et « semaine impaire » ne sont plus traduites d'office en A ou B, c'est à vous de choisir la correspondance
 - renforcement de la sécurité et corrections diverses

## v0.36.2 : 2027-01-02
 - informations : à la connexion, la fenêtre des informations non lues s'affiche maintenant toujours, y compris quand le planning s'ouvre sur la dernière date consultée ; il en va de même pour le bilan de vos demandes
 - informations : si vous n'avez encore rien fait dans cette fenêtre, elle reste proposée à la page suivante ; « Plus tard » la reporte à la prochaine connexion
