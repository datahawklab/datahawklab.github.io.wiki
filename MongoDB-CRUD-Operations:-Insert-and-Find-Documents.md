insertOne()
insertMany()

db.<collection>.insertOne()

db.grades.insert(one)
mongo will create the grades collection if it doesnt already exist

![image](https://github.com/datahawklab/datahawklab.github.io/assets/91769455/e2e285b4-d7e4-4576-b016-12fc004ea52d)

Insert Many:   
![image](https://github.com/datahawklab/datahawklab.github.io/assets/91769455/0126c086-2de9-4efe-b1b2-4632b7635159)

![image](https://github.com/datahawklab/datahawklab.github.io/assets/91769455/3e63aea0-658f-453a-85db-c9a3203c8247)

ack of the inserted documents:   
![image](https://github.com/datahawklab/datahawklab.github.io/assets/91769455/dd69632e-27e1-4236-9a6b-5144d7a50942)

sample_analytics.accounts.insertOne({
  "account_id": 111333,
  "limit": 12000,
  "products": [
    "Commodity",
    "Brokerage"
    ],
  "last_updated": new Date()
})

**Insert a Single Document**   
Use insertOne() to insert a document into a collection. Within the parentheses of insertOne(), include an object that contains the document data. Here's an example:

```
db.grades.insertOne({
  student_id: 654321,
  products: [
    {
      type: "exam",
      score: 90,
    },
    {
      type: "homework",
      score: 59,
    },
    {
      type: "quiz",
      score: 75,
    },
    {
      type: "homework",
      score: 88,
    },
  ],
  class_id: 550,
})
```

**Insert Multiple Documents**   
Use insertMany() to insert multiple documents at once. Within insertMany(), include the documents within an array. Each document should be separated by a comma. Here's an example:

```
db.grades.insertMany([
  {
    student_id: 546789,
    products: [
      {
        type: "quiz",
        score: 50,
      },
      {
        type: "homework",
        score: 70,
      },
      {
        type: "quiz",
        score: 66,
      },
      {
        type: "exam",
        score: 70,
      },
    ],
    class_id: 551,
  },
  {
    student_id: 777777,
    products: [
      {
        type: "exam",
        score: 83,
      },
      {
        type: "quiz",
        score: 59,
      },
      {
        type: "quiz",
        score: 72,
      },
      {
        type: "quiz",
        score: 67,
      },
    ],
    class_id: 550,
  },
  {
    student_id: 223344,
    products: [
      {
        type: "exam",
        score: 45,
      },
      {
        type: "homework",
        score: 39,
      },
      {
        type: "quiz",
        score: 40,
      },
      {
        type: "homework",
        score: 88,
      },
    ],
    class_id: 551,
  },
])
```

insert the following document with insertOne()   

```

```

solution:   

```
db.accounts.insertOne(
  {
    account_id: 111333,
    limit: 12000,
    products: [
      "Commodity",
      "Brokerage"
      ],
    "last_updated": new Date()
  }
)
```

insert the following documents using mongosh and insertMany

```
{
  "account_id": 111333,
  "limit": 12000,
  "products": [
  "Commodity",
  "Brokerage"
  ],
  "last_updated": new Date()
},
{
  "account_id": 678943,
  "limit": 8000,
  "products": [
  "CurrencyService",
  "Brokerage",
  "InvestmentStock"
  ],
  "last_updated": new Date()
},
{
  "account_id": 321654,
  "limit": 10000,
  "products": [
  "Commodity",
  "CurrencyService"
  ],
  "last_updated": new Date()
},
```


solution:   

```
db.accounts.insertMany(
  [
    {
      account_id: 111789,
      limit: 12000,
      products: [
      "Commodity",
      "Brokerage"
      ],
      "last_updated": new Date()
    },
    {
      account_id: 678943,
      limit: 8000,
      products: [
      "CurrencyService",
      "Brokerage",
      "InvestmentStock"
      ],
      "last_updated": new Date()
    },
    {
      account_id: 321654,
      limit: 10000,
      products: [
      "Commodity",
      "CurrencyService"
      ],
      "last_updated": new Date()
    },
  ]
)
```