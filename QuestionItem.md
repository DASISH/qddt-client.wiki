![questionItem model](https://github.com/DASISH/qddt-service/blob/master/docs/diagrams/questionitem.png)

QuestionItem is a wrapper of question, responsedomain and their versions.

    {
    "id" : "",
    "modified" : [ 2016, 4, 6, 9, 28, 22 ],
    "modifiedBy" : {
      "id" : "83d4c034-4ff9-11e5-885d-feff819cdc9f",
      "username" : "admin",
      "email" : "admin@example.org",
      "agency" : {
        "id" : "1359dede-9f18-11e5-8994-feff819cdc9f",
        "modified" : null,
        "modifiedBy" : null,
        "name" : "NSD-qddt"
      }
    },
    "agency" : {},
    "name" : "",
    "basedOnObject" : null,
    "version" : {
      "major" : 1,
      "minor" : 0,
      "versionLabel" : ""
    },
    "changeKind" : "CREATED",
    "changeComment" : null,
    "questionRevivsion" : null,
    "question" : {},
    "responseDomainRevision" : null,
    "responseDomain" : {}
    }

updating/creating a questionitem should be done by modifying the parent Concept.

    "concept":{
        "id":"<id>",
        "questionitems" :[{
                "responseDomain":{"id":"a9fe6c58-5572-18d2-8155-723fcdbf0000"}
                "question":{"id":"a9fe6c58-53ea-1875-8153-ea78ddcb0000"}
        }]
    }

