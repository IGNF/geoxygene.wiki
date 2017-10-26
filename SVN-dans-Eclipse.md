Git est pratiquement complètement intégré dans les versions récentes de Eclipse, mais pas SVN.
Pour pouvoir interagir avec un dépôt SVN (par exemple pour utiliser le dépôt privé du COGIT) aussi aisément qu'avec un dépôt Git, on pourra utiliser le plugin Subclipse.

Pour l'installer : 
 - dans le menu Help > Eclipse Marketplace
 - dans la zone de recherche, saisir subclipse
 - dans la liste des plugins, clicker sur install du plugin Subclipse (version 4.2.3 présentement)

<img src="https://github.com/IGNF/geoxygene/blob/gh-pages/_images/suclipse_marketplace.png" width=500 />

 - Tout sélectionner 
<img src="https://github.com/IGNF/geoxygene/blob/gh-pages/_images/subclipse_features.png" width=500 />

Puis suivre la procédure habituelle, accepter les licences, les messages de sécurité (Install Anyway !) et les redémarrages demandés.

Ensuite, aller dans Help > Install New Software : 
 - dans "Work with", choisir le dépôt "Subclipse Latest 4.2.x Release - https://dl.bintray.com/subclipse/releases/subclipse/4.2.x/"
 
 - Sélectionner Core SVN Kit Library, Subclipse, et SubClipse - Maven Integration

<img src="https://github.com/IGNF/geoxygene/blob/gh-pages/_images/subclipse_install.png"  width=500 />

 - Puis continuer avec l'installation comme d'habitude

On pourra vérifier qu'il est désormais possible d'importer un projet SVN directement depuis Eclipse 
 - File > Import > Maven > Check Out Maven Projects from SCM
 - dans SCM URL, on peut désormais choisir aussi svn

<img src="https://github.com/IGNF/geoxygene/blob/gh-pages/_images/svn_scm_checkout.png" width=500 />

