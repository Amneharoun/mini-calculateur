# mini-calculateur

 Mini Calculateur de Marge Bénéficiaire
Contexte du projet

Le client est un agriculteur qui souhaite disposer d’un outil simple et accessible sur une page web lui permettant de calculer automatiquement sa marge bénéficiaire.

Il saisit ses coûts de production (semences, engrais, main-d’œuvre, etc.) et le prix de vente de ses produits agricoles.

Le calculateur lui affiche instantanément sa marge bénéficiaire.

Objectif : éviter les calculs manuels répétitifs et faciliter la prise de décision sur la rentabilité de ses activités.

//html
On utilse la base input et label pour cree notre champs et un button pour cliquer apres avoir remplie les champs;

/les fonctionalites//

Formulaire simple pour saisir :

Coût total de production

Prix de vente des produits agricoles

Calcul automatique de la marge bénéficiaire

// js 
on utilise js pour interagier avec :

Affichage du résultat avec un message adapté selon que la marge soit :

Positive (activité rentable)

Nulle (activité à l’équilibre)

Négative (activité déficitaire)

//css
on utiliser css pour rendre jolie

//alerte
dans le cas ou utilisateur met un nombre negative
on mit une fonction qui permet afficher message " le nombre negative ne sont pas autorisees";
et deusieme message dans le cas oux utilisateur n'a pas remplie tout les champs " veuillez remplir"

 //Réponses aux questions pédagogiques
 Pourquoi utiliser une fonction pour calculer la marge bénéficiaire ?

On utilise  une fonction pour calculer la marge beneficiaire parce que:

Réutilisabilité : lui évite de répéter le même code à plusieurs endroits.

Lisibilité : le code principal est plus clair et facile à comprendre.

Maintenance : si la formule change, il suffit de modifier la fonction.

Testabilité : plus simple à tester avec des cas différents (positif, nul, négatif).

 Quelles conditions tester pour afficher un message adapté ?

Si marge > 0 → `Bravo vous aviez gagne , ${Marge}`

Si marge === 0 → `equilibre, ni perdant ni gagnant`

Si marge < 0 → `vous aviez perdu ${Math.abs(Marge)}`


