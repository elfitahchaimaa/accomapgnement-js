--methode1:
filter() permet de garder uniquement les éléments qui respectent une condition.
--Paramétres acceptés
Une fonction callback(Une fonction callback est une fonction passée en paramètre à une autre fonction
et qui sera exécutée à l’intérieur de cette fonction)
   --Une fonction qui retourne true ou false
--Retourne:
Un nouveau tableau avec les éléments qui respectent la condition
--QUAND L’UTILISER
+Trier des donnes 
+Supprimer des éléments
+Garder seulement ce qui nous interesse


--CE QU’ELLE NE FAIT PAS

+ Ne modifie pas le tableau d’origine
+ Ne retourne jamais un seul élément


challenge1:
++phase 2:
---1
produits.filter(produit=>produit.stock>0);
---2
produits.reduce((acc,produit)=>acc+produit.prix,0);
---3
produits.map(p=>p.nom.toUpperCase());
---4
produits.every(p=>p.prix>20);
---5
produits.find(p=>p.id===2);
---6
produits.push({ id: 4, nom: "Clavier", prix: 50, catégorie: "électronique", stock: 10 });
---7
produits.shift();
---8
produits.sort((a,b)=>a.prix-b.prix);

//Niveau2--Expert
--function ajouteraupanier(idProduit,quantité){
    const produitdesire=produit.find(p=>p.id===idProduit);
    panier.push(produitdesire);
}
---function calculerTotal(){
      return panier.reduce(
    (acc, p) => acc + p.prix * p.quantité,
    0
  );
}

---function appliquerPromotion() {
  panier.forEach(p => {
    if (p.promo) {
      p.prix *= 0.9;
    }
  });
}

---function produitsChers(seuil) {
  return panier.filter(p => p.prix > seuil);
}

---function viderPanier() {
  panier.length = 0;
}

