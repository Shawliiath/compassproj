# TP fraudshield


## Installation et import dataset 

### 1.1.1 création de la db fraudshield_banking

### 1.1.2 importation des data du fichier csv et 1.1.3 l'import est dans transactions 

je copie d'abord le fichier dans mon container via docker cp ~/Desktop/fraudShield_Banking_Data.csv compass-mongo:/fraudShield_Banking_Data.csv

puis je l'importe docker exec compass-mongo mongoimport --db fraudshield_banking --collection transactions --type csv --headerline --file /fraudShield_Banking_Data.csv

50k documents importés les types de donnée sont du int et du str

certain champs num sont considéré en str car il y'a des "" avant import pour modifier ça on peut utiliser db.transactions.updateMany

### 1.2.1 Validation de l'import

db.transactions.find().limit(5).pretty() j'utilise prety pr les détails

### 1.2.2 champs YES NO convert bool

pour se faire j'utilise sur les 3 champs pertinent; Is_International_Transaction Is_New_Merchant Unusual_Time_Transaction cette cmd


db.transactions.updateMany({}, [
  { $set: {
      Is_International_Transaction: { $eq: ["$Is_International_Transaction", "Yes"] },
      Is_New_Merchant: { $eq: ["$Is_New_Merchant", "Yes"] },
      Unusual_Time_Transaction: { $eq: ["$Unusual_Time_Transaction", "Yes"] }
    }
  }
])

puis je db.transactions.findOne() pour verif la modif meme si j'ai une sortie positive

 {
  acknowledged: true,
  insertedId: null,
  matchedCount: 50000,
  modifiedCount: 50000,
  upsertedCount: 0
}

comme si dessous tout est bien modifié

{
  _id: ObjectId('69aec90201e6ca5a90852655'),
  Transaction_ID: 431438,
  Customer_ID: 24239,
  'Transaction_Amount (in Million)': 6,
  Transaction_Time: '10:54',
  Transaction_Date: '2025-03-08',
  Transaction_Type: 'POS',
  Merchant_ID: 97028,
  Merchant_Category: 'ATM',
  Transaction_Location: 'Singapore',
  Customer_Home_Location: 'Lahore',
  Distance_From_Home: 466,
  Device_ID: 363229,
  IP_Address: '231.92.159.84',
  Card_Type: 'Credit',
  'Account_Balance (in Million)': 30,
  Daily_Transaction_Count: 4,
  Weekly_Transaction_Count: 17,
  'Avg_Transaction_Amount (in Million)': 2,
  'Max_Transaction_Last_24h (in Million)': 4,
  Is_International_Transaction: true,
  Is_New_Merchant: true,
  Failed_Transaction_Count: 0,
  Unusual_Time_Transaction: false,
  Previous_Fraud_Count: 1,
  Fraud_Label: 'Normal'
}

## Exploration et CRUD

### 2.1.1 check fraud + taux fraud %

db.transactions.countDocuments({ Fraud_Label: "Fraud" }) donne 2423 en sortie donc 2423 transaction frauduleuse
je sais que y'a 50k doc mais pour être sur db.transactions.countDocuments() qui a bien donné 50000 transaction au total

(2423/50000) × 100 = 4.846% de fraude

### 2.1.2 check higher transaction
y'avait des transactions corrompus/vide qui m'empechais de trouver la plus grande je les ai delet avec 
db.transactions.deleteMany({ "Transaction_Amount (in Million)": "" })

puis j'ai rechercher avec
db.transactions.find().sort({ "Transaction_Amount (in Million)": -1 }).limit(1)
qui m'a sortis une transac a 9M qui n'est pas frauduleuse, Label normal

### 2.1.3 10 higher customers id and numb transaction

la aussi j'ai des customerID vide donc je les supr
 db.transactions.deleteMany({ Customer_ID: "" })

puis je refais ma recherche
db.transactions.aggregate([
  { $group: { _id: "$Customer_ID", nbTransactions: { $sum: 1 } } },
  { $sort: { nbTransactions: -1 } },
  { $limit: 10 },
  { $project: { _id: 1, nbTransactions: 1 } }
])

qui me donne ça en sortie
[
  { _id: 10985, nbTransactions: 6 },
  { _id: 88220, nbTransactions: 6 },
  { _id: 15303, nbTransactions: 6 },
  { _id: 43223, nbTransactions: 6 },
  { _id: 23615, nbTransactions: 5 },
  { _id: 94337, nbTransactions: 5 },
  { _id: 53513, nbTransactions: 5 },
  { _id: 11481, nbTransactions: 5 },
  { _id: 42633, nbTransactions: 5 },
  { _id: 75129, nbTransactions: 5 }
]

### 2.2.1 advance filter

db.transactions.find({
  "Transaction_Amount (in Million)": { $gt: 5 },
  Is_International_Transaction: true,
  Card_Type: "Credit",
  Previous_Fraud_Count: { $gt: 0 }
})

fraudshield_banking> db.transactions.countDocuments({
|   "Transaction_Amount (in Million)": { $gt: 5 },
|   Is_International_Transaction: true,
|   Card_Type: "Credit",
|   Previous_Fraud_Count: { $gt: 0 }
| })
| 
2666 

donc 2666 transactions avec ce filtre

ou la cmd complète et détailler avec fraud + % calculé

db.transactions.aggregate([
  {
    $facet: {
      total: [
        { $match: {
            "Transaction_Amount (in Million)": { $gt: 5 },
            Is_International_Transaction: true,
            Card_Type: "Credit",
            Previous_Fraud_Count: { $gt: 0 }
          }
        },
        { $count: "count" }
      ],
      fraud: [
        { $match: {
            "Transaction_Amount (in Million)": { $gt: 5 },
            Is_International_Transaction: true,
            Card_Type: "Credit",
            Previous_Fraud_Count: { $gt: 0 },
            Fraud_Label: "Fraud"
          }
        },
        { $count: "count" }
      ]
    }
  },
  {
    $project: {
      totalTransactions: { $arrayElemAt: ["$total.count", 0] },
      fraudTransactions: { $arrayElemAt: ["$fraud.count", 0] },
      percentageFraud: {
        $round: [
          {
            $multiply: [
              { $divide: [{ $arrayElemAt: ["$fraud.count", 0] }, { $arrayElemAt: ["$total.count", 0] }] },
              100
            ]
          },
          2
        ]
      }
    }
  }
])

  {
    totalTransactions: 2666,
    fraudTransactions: 173,
    percentageFraud: 6.49
  }

  ### 2.2.2 unusual time transaction / fraud

  db.transactions.aggregate([
  {
    $match: {
      Unusual_Time_Transaction: true,
      Distance_From_Home: { $gt: 100 }
    }
  },
  {
    $facet: {
      total: [{ $count: "count" }],
      fraud: [
        { $match: { Fraud_Label: "Fraud" } },
        { $count: "count" }
      ]
    }
  },
  {
    $project: {
      totalTransactions: { $arrayElemAt: ["$total.count", 0] },
      fraudTransactions: { $arrayElemAt: ["$fraud.count", 0] },
      percentageFraud: {
        $round: [
          {
            $multiply: [
              { $divide: [{ $arrayElemAt: ["$fraud.count", 0] }, { $arrayElemAt: ["$total.count", 0] }] },
              100
            ]
          },
          2
        ]
      }
    }
  }
])

  {
    totalTransactions: 20727,
    fraudTransactions: 1230,
    percentageFraud: 5.93
  }

donc 20727 transaction a une heure pas normal 1230 frauduleuse ce qui donne 5.93%

### 2.2.3 filter by category with only fraud status

db.transactions.find({
  Merchant_Category: { $in: ["Electronics", "Jewelry", "Luxury Goods"] }
},
{
  Transaction_ID: 1,
  "Transaction_Amount (in Million)": 1,
  Merchant_Category: 1,
  Fraud_Label: 1,
  _id: 0
})

### 2.3.1 switch fraud to non fraud

db.transactions.updateMany({
  Customer_ID: "CUST0012345",
  Transaction_Date: "2024-01-15"
},
{
  $set: { Fraud_Label: "Normal" }
})

(il existe pas)

### 2.3.2 add new champs risklevel

db.transactions.updateMany({}, [
  {
    $set: {
      risk_level: {
        $cond: [
          {
            $or: [
              { $gt: ["$Transaction_Amount (in Million)", 10] },
              { $gt: ["$Previous_Fraud_Count", 2] },
              { $gt: ["$Distance_From_Home", 500] }
            ]
          },
          "HIGH",
          {
            $cond: [
              {
                $or: [
                  { $gt: ["$Transaction_Amount (in Million)", 5] },
                  { $eq: ["$Is_International_Transaction", true] },
                  { $gt: ["$Failed_Transaction_Count", 3] }
                ]
              },
              "MEDIUM",
              "LOW"
            ]
          }
        ]
      }
    }
  }
])

### 2.3.3 anonymized +2yo acc

db.transactions.updateMany({
  Transaction_Date: { $lt: "2023-01-15" }
},
{
  $set: { IP_Address: "ANONYMIZED" }
})

### 2.4.1 archive transaction added

db.createCollection("archive_transactions") cree la collec

on cp les transav fraud 
db.transactions.find({
  Fraud_Label: "Fraud",
  Failed_Transaction_Count: { $gte: 3 }
}).forEach(doc => {
  db.archive_transactions.insertOne(doc)
})

delet du champs principal principal

db.transactions.deleteMany({
  Fraud_Label: "Fraud",
  Failed_Transaction_Count: { $gte: 3 }
})

### 3.1.1
















