[Return to Backlog](https://github.com/CMPUT301F21T24/Habot/wiki/Part4-Product-Backlog)

## Manuel d'application Habot < version française >

Lorsque l'utilisateur appuie sur l'icône de l'application, il est dirigé vers la page de connexion.

``` diff
+ (US 03.01.01)
```
Sur la page de connexion, le nom de notre application, la zone d'entrée du nom d'utilisateur, la zone d'entrée du mot de passe, le bouton de connexion et le bouton d'inscription sont affichés séparément du haut.
L'utilisateur doit utiliser le clavier pour saisir un nom d'utilisateur et un mot de passe uniques afin que l'application puisse les identifier de façon unique; Si l'utilisateur n'a pas de compte ou de nom d'utilisateur, il peut appuyer sur inscription.
Une fois le bouton d'inscription enfoncé, l'utilisateur pourra saisir un nom d'utilisateur et un mot de passe. Le bouton Clear effacera tous les caractères des deux zones d'entrée; Une fois que l'utilisateur appuie sur le bouton OK, un message d'avertissement apparaît si le nom d'utilisateur est utilisé ou vide (NULL); Les mots de passe vides ne sont pas non plus autorisés. Si l'utilisateur veut quitter la création d'un compte, il suffit d'appuyer sur le bouton retour bleu dans le coin supérieur gauche. Le bouton retour et le bouton confirmation guideront l'utilisateur vers la page de connexion.
Une fois que l'utilisateur a entré le nom d'utilisateur et le mot de passe corrects existants, il doit appuyer sur le bouton de connexion avec son doigt ou son curseur.
Lorsque l'utilisateur entre dans la page de menu. En haut se trouvent les habitudes d'aujourd'hui, les détails des habitudes, les événements des habitudes, les adeptes et les boutons de suivi.

``` diff
+ (US 01.07.01) (US 01.09.01)
```
Lorsque l'utilisateur appuie sur le bouton habitudes d'aujourd'hui dans le menu, il peut voir les habitudes d'aujourd'hui. Il s'agit d'une liste pour afficher le contenu, le nom de l'habitude est affiché sur le côté gauche de la liste, et un indicateur visuel
est affiché sur le côté droit de la liste pour afficher la progression de l'événement d'habitude parce qu'une habitude peut avoir plusieurs événements d'habitude à différents moments.
Le bouton bleu en haut à gauche est le bouton pour rediriger vers la page du menu.

``` diff
+ (US 01.03.01)
```
Lorsque l'utilisateur appuie sur le bouton détails des habitudes dans le menu, il peut voir toutes les habitudes enregistrées dans la liste.

``` diff
+ (US 01.08.02)
```
L'application permet également à l'utilisateur de Réarranger les habitudes, en tapant simplement le nom des deux habitudes et en cliquant sur swap, puis les deux habitudes changeront de position.

Sur le côté gauche de la liste, il affiche les noms usuels et les indicateurs visuels sur le côté droit de la liste.

``` diff
+ (US 01.01.01) (US 01.02.01) (US 01.06.01)
```
En bas, il y a un bouton Ajouter une nouvelle habitude qui permet à l'utilisateur d'ajouter une nouvelle habitude. Lorsque les utilisateurs cliquent sur le bouton, ils sont dirigés vers la page ajouter de nouvelles habitudes. Sur cette page, il y a des boutons nom d'habitude, description d'habitude, date de début, sélection de date et confidentialité en haut. L'utilisateur peut cliquer sur le bouton date de début pour sélectionner la date à laquelle cette habitude a commencé et la date à laquelle elle a été exécutée au cours de la semaine. Le bouton confidentialité permettra à l'utilisateur de définir la confidentialité de cette habitude, et les autres utilisateurs ne pourront voir que vos habitudes d'état public. Il y a deux boutons en bas, annuler et ajouter des boutons; Lorsque l'utilisateur clique sur le bouton Annuler, il refuse d'ajouter une nouvelle habitude et est renvoyé à la page détails de l'habitude; Lorsque l'utilisateur appuie sur le bouton Ajouter, il est renvoyé à la page détails des habitudes et peut voir les habitudes nouvellement ajoutées dans la liste.

Note: la longueur du nom usuel et la longueur de la raison sont limitées à 20 et 30 caractères, respectivement.

``` diff
+ (US 01.04.01) (US 01.05.01)
```
Sur la page détails de l'habitude, lorsque l'utilisateur clique sur chaque habitude, il peut voir les détails de l'habitude, et lorsque l'utilisateur clique sur le bouton Supprimer en bas, il peut modifier les détails de l'habitude au besoin (à l'exception des noms d'habitude, parce que si vous voulez des noms d'habitude différents, vous pouvez ajouter de nouvelles habitudes avec des noms différents), Cette habitude est supprimée de la liste.

Lorsque l'utilisateur clique sur le bouton retour bleu en haut à gauche, il retourne à la page du menu.

``` diff
+ (US 02.01.01) (US 02.02.01) (US 02.03.01)
+ (US 02.03.02) (US 06.01.01) (US 06.01.02)
```
Lorsque l'utilisateur appuie sur le bouton Événement d'habitude, vous pouvez voir l'événement d'habitude créé par l'utilisateur et afficher le nom d'habitude et l'heure de l'événement d'habitude;

Le bouton en bas est le bouton Ajouter un nouvel événement d'habitude qui permet à l'utilisateur d'ajouter un événement d'habitude en fonction de l'habitude existante. Dans l'événement ajouter une nouvelle habitude, l'utilisateur est autorisé à ajouter un emplacement géographique optionnel. L'utilisateur clique sur le bouton Ajouter un emplacement et une fois que vous cliquez sur le bouton Ajouter une image, vous pouvez ajouter une image optionnelle à l'événement habitude. L'état doit être défini manuellement par l'utilisateur et ne représente que trois états de cet événement habituel. Note: les commentaires sont limités à 20 caractères et prennent toujours du temps. Lorsque l'utilisateur clique sur le bouton télécharger, le nouvel événement d'habitude sera affiché dans la liste des événements d'habitude; Si l'utilisateur appuie sur le bouton Annuler, cette action est considérée comme une renonciation à l'ajout d'un nouvel événement d'habitude.

``` diff
+ (US 02.04.01) (US 02.05.01) (US 02.06.01)
```
Lorsque l'utilisateur entre dans la page des événements d'habitude et que l'utilisateur appuie sur chaque événement d'habitude individuel, l'utilisateur est dirigé vers la page des détails de l'événement d'habitude, qui affiche l'image de l'événement d'habitude, les commentaires, l'emplacement géographique, l'état et l'heure de l'événement d'habitude, et l'utilisateur sera en mesure de modifier
certains détails. Lorsque l'utilisateur clique sur le bouton Supprimer, cet événement d'habitude sera supprimé; Le bouton mise à jour est utilisé pour enregistrer les détails des modifications.
Lorsque l'utilisateur appuie sur le bouton retour bleu dans le coin supérieur gauche, il entre dans la page de menu.

```diff
+ (US 05.02.01) (US 05.03.01)
```
Cliquez sur le bouton followers dans le menu et vos followers seront affichés ici, ce qui signifie qu'ils peuvent parcourir vos habitudes publiques et les ajouter à leur liste d’habitudes.

Lorsque l'utilisateur appuie sur le bouton suspendre en bas, d'autres utilisateurs envoient une demande non résolue, où l'utilisateur peut choisir d'approuver ou de rejeter la demande.

Lorsque l'utilisateur appuie sur le bouton retour bleu dans le coin supérieur gauche, il entre dans la page de menu.

```diff
+ (US 05.01.01)
```
Cliquez sur le bouton suivant dans le menu pour afficher les utilisateurs que vous suivez, ce qui signifie que vous avez le droit de parcourir leurs habitudes publiques et de les ajouter à votre propre liste d'habitudes. Lorsque l'utilisateur appuie sur le bouton demande en bas, vous pouvez rechercher les noms d'utilisateurs d'autres utilisateurs pour leur envoyer la demande.

Lorsque l'utilisateur appuie sur le bouton retour bleu dans le coin supérieur gauche, il entre dans la page de menu.