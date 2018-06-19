All entities in QDDT will have the following attributes.

    id:"11111111-1111-1111-1111-1111111111111E"
    agency : {id: "11111111-1111-1111-1111-11111111111111", name: "TheAgnecy", modified…}
    changeComment : "first save" 
    changeKind : "CREATED" 
    classKind : "CLASS_NAME" 
    comments : [] 
    modified : 11111111111111 
    modifiedBy : {id: "11111111-1111-1111-1111-11111111111112", username: "stig",…} 
    name : "entityName"
    version : {major: 1, minor: 0, versionLabel: "", revision: null}

And many entities will have the following, which indicates that these entities can reference a source entity that are their origin. Since all entities in QDDT are revisioned we also need to know which revision of an entity that the current entity originates from.

    basedOnObject : 11111111-1111-1111-1111-11111111111113
    basedOnRevision : 1234

In the overview I will omit these elements, so it will be easier to see what is unique with each class
* [Survey](https://github.com/DASISH/qddt-client/wiki/Json--Survey-Study-Module-Concept)
  * [Study](https://github.com/DASISH/qddt-client/wiki/Json--Survey-Study-Module-Concept)
    * [Instrument](https://github.com/DASISH/qddt-client/wiki/Json--Instrument)
    * [Module](https://github.com/DASISH/qddt-client/wiki/Json--Survey-Study-Module-Concept)
      * [Concept](https://github.com/DASISH/qddt-client/wiki/Json-Concept)

* [Instrument]()
  * [Question-Construct](https://github.com/DASISH/qddt-client/wiki/Json-Question-Construct)
    * [QuestionItem](https://github.com/DASISH/qddt-client/wiki/Json-questionItem)
    * [Responsedomain](https://github.com/DASISH/qddt-client/wiki/Json-Responsedomain)
      * [Scale](https://github.com/DASISH/qddt-client/wiki/Json-Managed-representation-(Scale))
      * [List](https://github.com/DASISH/qddt-client/wiki/Json-Managed-Representation-(LIST))
      * [Simple](https://github.com/DASISH/qddt-client/wiki/Json-Managed-Representation-(NUMERIC-TEXT-DATETIME))
      * [Scale complete](https://github.com/DASISH/qddt-client/wiki/Json-Managed-Representation-(SCALE)--complete)


* [Publication](https://github.com/DASISH/qddt-client/wiki/Json-Publication)

* [Agency](https://github.com/DASISH/qddt-client/wiki/Json-agency)
* [User](https://github.com/DASISH/qddt-client/wiki/Json-user)

* [Audit Responsedomain](https://github.com/DASISH/qddt-client/wiki/Json-audit-responsedomain)
