QuestionConstruct have earlybound to QuestionItem 
and
QuestionItem have earlybound to ResponseDomain

This almost work like normal operation. (atleast for creating element)

In order to bound to a specific revision, a revision number has to be saved with their parent element (QuestionConstruct & QuestionItem), when these are created and no revisionnumber is specified, the backend assumes that the latest version of these element are to be bound. They are then bound to the latest version at save time, when new revisons are available they will need to be bound again (or current revisionnumber cleared) in order to bind to a new revision.

This QuestionItem will bind to responsdomain revision 34

`

    {
	"id": "0a004b01-5968-1643-8159-68637404000f",
	"name": "Q4",
	"basedOnObject": null,
	"version": {},
	"changeKind": "EXTERNAL",
	"changeComment": "new version of rd",
	"responseDomain": {
		"id": "0a004b01-5968-1177-8159-6934d0e2000c",
	
	},
	"responseDomainRevision" : 34,
	"question": {
		"id": "0a004b01-5968-1643-8159-686373b5000e",
		"question": "Er dette vanlig for deg?"
	}
    }
`
These 2 will bind to latest version of the current responsedomain:

`

    {
	"id": "0a004b01-5968-1643-8159-68637404000f",
	"name": "Q4",
	"basedOnObject": null,
	"version": {},
	"changeKind": "EXTERNAL",
	"changeComment": "new version of rd",
	"responseDomain": {
		"id": "0a004b01-5968-1177-8159-6934d0e2000c",
	
	},
	"responseDomainRevision" : 0,
	"question": {
		"id": "0a004b01-5968-1643-8159-686373b5000e",
		"question": "Er dette vanlig for deg?"
	}
    }

    {
	"id": "0a004b01-5968-1643-8159-68637404000f",
	"name": "Q4",
	"basedOnObject": null,
	"version": {},
	"changeKind": "EXTERNAL",
	"changeComment": "new version of rd",
	"responseDomain": {
		"id": "0a004b01-5968-1177-8159-6934d0e2000c",
	
	},
	"question": {
		"id": "0a004b01-5968-1643-8159-686373b5000e",
		"question": "Er dette vanlig for deg?"
	}
    }
`
