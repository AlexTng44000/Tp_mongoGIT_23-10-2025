# Rendu TP MongoDB / GIT

## Réponse aux questions : 

### 1 - Combien de documents dans la collection ?  
> Commande utilisée : `db.listings.estimatedDocumentCount()`  
>> Résultat :  12383

### 2 - Combien d’offres pour le hôte `4310833` (host_id) ?  
> Commande utilisée : `db.listings.countDocuments({ host_id: 4310833 })`  
>> Résultat :  16

### 3 - Quels sont les différents quartiers des offres (neighbourhood) ?  
> Commande utilisée : `db.listings.distinct("neighbourhood")`  
>> Résultat :  [
  '3M-Bourgailh',
  'Ambars-et-Lagrave',
  'Ambs',
  'Arago-La Chataigneraie',
  'Arlac',
  'Artigues-Prs-Bordeaux',
  'Bassens',
  'Beaudsert',
  'Beutre',
  'Bgles',
  'Blanquefort',
  'Bordeaux Maritime',
  'Bordeaux Sud',
  'Bouliac',
  'Bourran',
  'Brivazac-Candau',
  'Bruges',
  'Cap de Bos',
  'Capeyron',
  'Carbon-Blanc',
  'Casino',
  'Caudran',
  'Centre ville (Bordeaux)',
  'Centre ville (Merignac)',
  'Chartrons - Grand Parc - Jardin Public',
  'Chemin Long',
  'Chiquet-Fontaudin',
  'Eysines',
  'Floirac',
  'France Alouette',
  'Gambetta-Mairie-Lissandre',
  'Gradignan',
  'La Bastide',
  'La Glacire',
  'La Paillre-Compostelle',
  'Le Bourg',
  'Le Bouscat',
  'Le Burck',
  'Le Haillan',
  'Le Monteil',
  'Le Taillan-Mdoc',
  'Le Vallon-Les Echoppes',
  'Les Eyquems',
  'Lormont',
  'Magonty',
  'Martignas-sur-Jalle',
  'Nansouty - Saint Gens',
  'Nos',
  'Palmer-Gravires-Cavailles',
  'Parempuyre',
  'Plaisance-Loret-Maregue',
  'Saige',
  'Saint Augustin - Tauzin - Alphonse Dupeux',
  'Saint-Aubin-de-Mdoc',
  'Saint-Louis-de-Montferrand',
  'Saint-Mdard-en-Jalles',
  'Saint-Vincent-de-Paul',
  'Sardine',
  'Talence',
  'Toctoucau',
  'Verthamon',
  "Villenave-d'Ornon"
]  

### 4 - Combien d’offres pour le quartier (neighbourhood) de `Lormont` ?  
> Commande utilisée : `db.listings.countDocuments({ neighbourhood: "Lormont" })`  
>> Résultat :  195

### 5 - Lister les 5 offres les plus chères (field: price) ?  
> Commande utilisée : `db.listings.find({}, { name: 1, price: 1 }).sort({ price: -1 }).limit(5)`  
>> Résultat :  [
  {
    _id: ObjectId('68f9edf6824620e13551236b'),
    name: 'Villa aux portes de Bordeaux, Arcachon et Bassin',
    price: '$990.00'
  },
  {
    _id: ObjectId('68f9edf6824620e135511fb0'),
    name: 'Aptmt 1st floor close to city GARAGE L:480 H:230',
    price: '$99.00'
  },
  {
    _id: ObjectId('68f9edf6824620e135511f6d'),
    name: 'maison bordelaise avec piscine dans jardin calme',
    price: '$99.00'
  },
  {
    _id: ObjectId('68f9edf6824620e13551207b'),
    name: 'Logis du Grand Théâtre',
    price: '$99.00'
  },
  {
    _id: ObjectId('68f9edf6824620e135512034'),
    name: 'Proche Bordeaux ,Agréable maison 90m2 avec jardin',
    price: '$99.00'
  }
]  

### 6 - Mettre à jour le prix de l’offre `33947052` pour qu’elle soit la plus chère ?  
> Commande utilisée : `db.listings.updateOne({ id: 33947052 }, { $set: { price: 9999 } })`  
>> Résultat :  {
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 1,
  upsertedCount: 0
}  

### 7 - Calculer le prix moyen des offres dans le quartier Lormont ?  
> Commande utilisée : `db.listings.aggregate([
  { $match: { neighbourhood: "Lormont" } },
  { $group: { _id: null, prix_moyen: { $avg: "$price" } } }
])`  
>> Résultat :  [ { _id: null, avgPrice: 94.43795620437956 } ]
