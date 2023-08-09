## User Story

Our company has been selling books online for many years. Recently, we decided to expand and acquired the rights to sell the books as ebooks and as audiobooks.

Currently, the books in our catalog looks like the example in the 1-Problem-Document editor tab (/m320/problem_document_1.json). Ebooks and audiobooks in our catalog look like the examples in the 2-Problem-Document editor tab (/m320/problem_document_2.json).

We decided to put all the documents, one per media type, in the same collection to minimize the impact on the current applications. As we retrieve a document, we can forward the information about the product to the right Web page to render the information about the book in a given format.

Please review the Problem Schema and the two different Problem Document editor tabs to help understand the old schema and how we need to change the schema to apply the pattern.

## Tasks

To address the schema changes, we will use the Polymorphic Pattern to identify the shape of each document depending on its format.

This will require a modification to the current schema so that all documents will share certain common elements:

All documents will have a new field called format that will have a value of book, ebook, or audiobook.
Across all documents, we will have a field called product_id that will accept an integer as its value.
The field description should be unified across all documents.
The field authors should be unified across all documents.
Please review the Answer Document and the Pattern Polymorphic editor tabs to help understand the layout for the new schema.

Start by creating a field format which is limited to a string value of book, or ebook, or audiobook. Next, add a field product_id to the ebook and audiobook documents. In order to unify the description across documents, you can either rename the field desc to description for the ebook and audiobook or you make a copy of the contents of desc into description to keep backward compatibility, either approach will work to unify the description.

Finally, for the authors, we need to turn the author of the audiobook documents from a string to an array of strings.

## problem schema
```
[{
  "_id": "<objectId>",
  "product_id": "<int>",
  "title": "<string>",
  "description": "<string>",
  "authors": ["<string>"],
  "publisher": "<string>",
  "language": "<string>",
  "pages": "<int>",
  "catalogues": {
    "isbn10": "<string>",
    "isbn13": "<string>"
  }
}, {
  "_id": "<objectId>",
  "title": "<string>",
  "desc": "<string>",
  "authors": ["<string>"],
  "publisher": "<string>",
  "language": "<string>",
  "eformats": {
    "epub": {
      "pages": "<int>"
    },
    "pdf": {
      "pages": "<int>"
    }
  },
  "isbn10": "<string>"
},{
  "_id": "<objectId>",
  "title": "<string>",
  "desc": "<string>",
  "author": "<string>",
  "narrator": "<string>",
  "publisher": "<string>",
  "language": "<string>",
  "length_minutes": "<int>"
}]
```

## problem document 1
```
{
  "_id": ObjectId("5caa9e799c0aa5e39686f000"),
  "product_id": 34538756,
  "title": "MongoDB: The Definitive Guide: Powerful and Scalable Data Storage",
  "description": "MongoDB explained by MongoDB champions",
  "authors": ["Shannon Bradshaw", "Eoin Brazil", "Christina Chodorow"],
  "publisher": "O'Reilly",
  "language": "English",
  "pages": 514,
  "catalogues": {
    "isbn10": "1491954469",
    "isbn13": "978-1491954461"
  }
}
```
## answer schema
```
[{
  "_id": "<objectId>",
  "format": "<string>",
  "product_id": "<int>",
  "title": "<string>",
  "description": "<string>",
  "authors": ["<string>"],
  "publisher": "<string>",
  "language": "<string>",
  "pages": "<int>",
  "catalogues": {
    "isbn10": "<string>",
    "isbn13": "<string>"
  }
}, {
  "_id": "<objectId>",
  "format": "<string>",
  "product_id": "<int>",
  "title": "<string>",
  "desc": "<string>",
  "description": "<string>",
  "authors": ["<string>"],
  "publisher": "<string>",
  "language": "<string>",
  "eformats": {
    "epub": {
      "pages": "<int>"
    },
    "pdf": {
      "pages": "<int>"
    }
  },
  "isbn10": "<string>"
},{
  "_id": "<objectId>",
  "format": "<string>",
  "product_id": "<int>",
  "title": "<string>",
  "desc": "<string>",
  "description": "<string>",
  "authors": ["<string>"],
  "narrator": "<string>",
  "publisher": "<string>",
  "language": "<string>",
  "length_minutes": "<int>"
}]
```

## Problem document 2
```
[{
  "_id": ObjectId("5caa9e799c0bb5e39687f000"),
  "title": "MongoDB: The Definitive Guide: Powerful and Scalable Data Storage",
  "desc": "MongoDB explained by MongoDB champions",
  "authors": ["Shannon Bradshaw", "Eoin Brazil", "Christina Chodorow"],
  "publisher": "O'Reilly",
  "language": "English",
  "eformats": {
    "epub": {
      "pages": 774
    },
    "pdf": {
      "pages": 502
    }
  },
  "isbn10": "1491954469"
},{
  "_id": ObjectId("5cbb9e799c1aa5e39686f000"),
  "title": "MongoDB: The Definitive Guide: Powerful and Scalable Data Storage",
  "desc": "The complete book of MongoDB by its employees",
  "author": "Eoin Brazil",
  "narrator": "Eoin Brazil",
  "publisher": "O'Reilly",
  "language": "English",
  "length_minutes": 1200
}]
```

## answer document
```
[{{
  "_id": ObjectId("5caa9e799c0aa5e39686f000"),
  "format": "book",
  "product_id": 34538756,
  "title": "MongoDB: The Definitive Guide: Powerful and Scalable Data Storage",
  "description": "MongoDB explained by MongoDB champions",
  "authors": ["Shannon Bradshaw", "Eoin Brazil", "Christina Chodorow"],
  "publisher": "O'Reilly",
  "language": "English",
  "pages": 514,
  "catalogues": {
    "isbn10": "1491954469",
    "isbn13": "978-1491954461"
  }
}, {
  "_id": ObjectId("5caa9e799c0bb5e39687f000"),
  "product_id": 44538756,
  "format": "ebook",
  "title": "MongoDB: The Definitive Guide: Powerful and Scalable Data Storage",
  "desc": "MongoDB explained by MongoDB champions",
  "description": "MongoDB explained by MongoDB champions",
  "authors": ["Shannon Bradshaw", "Eoin Brazil", "Christina Chodorow"],
  "publisher": "O'Reilly",
  "language": "English",
  "eformats": {
    "epub": {
      "pages": 774
    },
    "pdf": {
      "pages": 502
    }
  },
  "isbn10": "1491954469"
},{
  "_id": ObjectId("5cbb9e799c1aa5e39686f000"),
  "format": "audiobook",
  "product_id": 54538756,
  "title": "MongoDB: The Definitive Guide: Powerful and Scalable Data Storage",
  "desc": "The complete book of MongoDB by its employees",
  "description": "MongoDB explained by MongoDB champions",
  "authors": ["Eoin Brazil"],
  "narrator": "Eoin Brazil",
  "publisher": "O'Reilly",
  "language": "English",
  "length_minutes": 1200
}]
```

