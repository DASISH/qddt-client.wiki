Questions are always bound to a revisioned responsdomain. 
responseDomainName is included in the questionItem Json to simplify list view of questions.

    classKind:"QUESTION_ITEM"
    conceptRefs:[{…},…]
    intent:"question intent"
    question:"question text?"
    responseDomain:{id: "74b9be7d-dd7a-4ffd-9340-1456fce4517b",…}
    responseDomainName:"Scale 11-2"
    responseDomainRevision:15

conceptRefs are not always filed in .
 [responsdomains](https://github.com/DASISH/qddt-client/wiki/Json-Responsedomain)

    {
        "id": "8b85b739-c30c-4bef-bf79-e3ca20099e3f",
        "modified": 1525037428671,
        "modifiedBy": {},
        "agency": {},
        "name": "Q001",
        "basedOnObject": null,
        "basedOnRevision": null,
        "version": {},
        "changeKind": "CREATED",
        "changeComment": "New element status",
        "comments": [],
        "classKind": "QUESTION_ITEM",
        "responseDomain": {…},
        "responseDomainRevision": 15,
        "responseDomainName": "Scale 11-2",
        "question": "Hvor langt ville du dratt den?",
        "intent": null,
        "conceptRefs": [{
                "name": "Fjerde- original",
                "id": "839cc19e-b966-4bcc-afe9-7994a9828722",
                "topicRef": {
                    "name": "Tredje tester save,,,",
                    "id": "ec3f3011-dbaf-4810-9976-d8ee514cf30b",
                    "studyRef": {
                        "name": "Andre",
                        "id": "39a235c1-930e-4bb3-89ba-63c5e616fe78",
                        "surveyRef": {
                            "name": "Første",
                            "id": "b28d8203-81c4-4c79-8cde-6d049b8e6b79"
                        }
                    }
                }
            }
        ]
    }