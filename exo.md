# exo MongoDB - gestion des etudiant

## objectif
gerer une base de données d'étudiants avec MongoDB

---

## etapes

### 1. créer la base de données et la collection

use exo

db.createCollection("etudiants")


### 2. ajouter 5 étudiants
db.etudiants.insertMany([
  { nom: "Dupont", prenom: "Alice", age: 20, ville: "Paris" },
  { nom: "Martin", prenom: "Bob", age: 21, ville: "Lyon" },
  { nom: "Bernard", prenom: "Charlie", age: 19, ville: "Marseille" },
  { nom: "Thomas", prenom: "Diana", age: 22, ville: "Toulouse" },
  { nom: "Robert", prenom: "Eva", age: 20, ville: "Nice" }
])

### 3. afficher tous les étudiants
db.etudiants.find()

### 4. trouver les étudiants de plus de 20 ans
db.etudiants.find({ age: { $gt: 20 } })

### 5. modif la ville de bernard
db.etudiants.updateOne({ nom: "Bernard" }, { $set: { ville: "Clermont-Ferrand" } })

### 6. ajouter un champs "notes" sous tableau à tous les étudiant
db.etudiants.updateMany({}, { $set: { notes: [] } })

### 7. supprimer tous les étudiant de la ville paris
db.etudiants.deleteMany({ ville: "Paris" })

### 8. compter le nombre d'étudiant restant
db.etudiants.countDocuments()