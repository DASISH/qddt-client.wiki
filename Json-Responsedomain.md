This is the content of a responsedomain

    classKind : "RESPONSEDOMAIN" 
    description : "test" 
    displayLayout : "0" 
    managedRepresentation : {id: "dfad6007-990e-4ec3-9ba1-e5a5d1dc0eb8", modified…} 
    responseCardinality : {minimum: "1", maximum: "1"}
    responseKind : "SCALE"|"LIST"|"NUMBER"|"TEXT"|"DATETIME"|"MIXED"

Different responskind will use responseCardinality differently and displayLayout is only in use by SCALE domains.

    {
        "id" : "a9fe6c58-57d1-1faf-8157-d1f796d8000d",
        "modified" :1525529633936 ,
	"modifiedBy" : {…},
	"agency" : {…},
	"name" : "First RD",
	"basedOnObject" : null,
	"version" : {…},
	"changeKind" : "CONCEPTUAL",
	"changeComment" : "testing2",
	"description" : "scale 1-11",
	"managedRepresentation" :{...}

* [LIST](https://github.com/DASISH/qddt-client/wiki/Json-Managed-Representation-(LIST))
* [SCALE](https://github.com/DASISH/qddt-client/wiki/Json-Managed-representation-(Scale))
* [SCALE-complete](https://github.com/DASISH/qddt-client/wiki/Json-Managed-Representation-(SCALE)--complete)
* [NUMERIC-TEXT-DATETIME](https://github.com/DASISH/qddt-client/wiki/Json-Managed-Representation-(NUMERIC-TEXT-DATETIME))
''

     },
       "displayLayout" : "0",
       "responseKind" : "SCALE",
       "responseCardinality" : { "minimum" : "1", "maximum" : "1" }
     }
