# Nafi Market – site public

Site de la boutique : https://nafi-market.netlify.app

- Site statique (pas de compilation) : Netlify publie ce dossier tel quel à chaque modification.
- Les produits, prix, lots, saveurs, photos et moyens de paiement viennent du logiciel de gestion (Firebase, projet `nafi-market`), document `boutiques/{UID}/public/catalogue`. Ils se modifient dans le logiciel, pas ici.
- Les commandes du site sont enregistrées dans `boutiques/{UID}/commandesSite`.
- `img/` : affiches des produits (nom = identifiant du produit dans le logiciel).
