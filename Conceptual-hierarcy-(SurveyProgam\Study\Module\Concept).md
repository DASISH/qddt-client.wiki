**Survey**
	{
	  "id" : "84c4d878-f938-498f-8e08-cfe0b83bd832",
	  "modified" : 1529411052547,
	  "modifiedBy" : {},
	  "agency" : {},
	  "name" : "Absolutt første Survey",
	  "basedOnObject" : null,
	  "basedOnRevision" : null,
	  "version" : {},
	  "changeKind" : "IN_DEVELOPMENT",
	  "changeComment" : "testes",
	  "comments" : [ ],
	  "classKind" : "SURVEY_PROGRAM",
	  "studies" : [ {
		"id" : "77f63b41-a00e-4d4a-b1f2-eddf57414e1a",
		"modified" : 1528807120043,
		"modifiedBy" : {},
		"agency" : {},
		"name" : "Første Studie",
		"basedOnObject" : null,
		"basedOnRevision" : null,
		"version" : {},
		"changeKind" : "UPDATED_HIERARCHY_RELATION",
		"changeComment" : "TopicGroup [Module 1] added",
		"comments" : [ ],
		"classKind" : "STUDY",
		"description" : "resttrdyhf",
		"topicGroups" : null,
		"authors" : [ ],
		"archived" : false
	  } ],
	  "description" : "Observable classes\n\nAll observable classes (https://github.com/ReactiveX/rxjs/tree/5.5.8/src/observable) have been removed from v6, in favor of existing or new operators that perform the same operations as the class methods. For example, ArrayObservable.create(myArray) can be replaced by from(myArray), or the new operator fromArray().\n\n    ConnectableObservable is hidden from direct use in v6 and is accessible only through operators multicast, publish, publishReplay, and publishLast.\n\n    SubscribeOnObservable is hidden from direct use in v6 and is accessible only through operator subscribeOn.\n",
	  "authors" : [ ],
	  "archived" : false
	}

**Module (TopicGroup)**

	[ {
	  "id" : "49e43773-bbba-43ad-89d9-d24408df00be",
	  "name" : "Tredje Modul",
	  "modified" : 1525765863572,
	  "modifiedBy" : {},
	  "agency" : {},
	  "basedOnObject" : null,
	  "basedOnRevision" : null,
	  "version" : {},
	  "changeKind" : "TYPO",
	  "classKind" : "TOPIC_GROUP",
	  "abstractDescription" : "“We showed that we all carry genetic variants for depression, but those with a higher burden are more susceptible,” Professor Wray said.\n\n“We know that many life experiences also contribute to the risk of depression, but identifying the genetic factors opens new doors for research into the biological drivers.\n\n“We also want to understand the factors that contribute to differences between people in their responses to anti-depressants, so we need to recruit more people into studies that analyse the genomes of depression sufferers.”\n\nThe study analysed DNA from more than 135,000 people with major depressive disorders and more than 344,000 control samples.",
	  "topicQuestionItems" : [ ],
	  "authors" : [ ],
	  "otherMaterials" : [ {
		"originalOwner" : "49e43773-bbba-43ad-89d9-d24408df00be",
		"originalName" : "Tesla-in-space.jpeg",
		"fileName" : "TESLA-IN-SPACE_JPEG00",
		"fileType" : "image/jpeg",
		"size" : 41129,
		"description" : null
	  } ],
	  "comments" : [ ... ],
	  "studyRef" : {
		"name" : "Andre Studie",
		"id" : "9f08a62f-3448-4532-bbc7-40ba0ef58541",
		"surveyRef" : {
		  "name" : "Første Survey",
		  "id" : "4771614f-f5bf-4a02-a639-82596910dbc3"
		}
	  },
	  "archived" : false
	}, {
	  "id" : "b7188b30-e17f-4640-9243-e93a44062667",
	  "name" : "Arkiver module?",
	  "modified" : 1525338535778,
	  "modifiedBy" : {},
	  "agency" : {},
	  "basedOnObject" : null,
	  "basedOnRevision" : null,
	  "version" : {},
	  "changeKind" : "ARCHIVED",
	  "classKind" : "TOPIC_GROUP",
	  "abstractDescription" : "reterstd",
	  "topicQuestionItems" : [ ],
	  "authors" : [ ],
	  "otherMaterials" : [ ],
	  "comments" : [ ],
	  "studyRef" : {
		"name" : "Andre Studie",
		"id" : "9f08a62f-3448-4532-bbc7-40ba0ef58541",
		"surveyRef" : {
		  "name" : "Første Survey",
		  "id" : "4771614f-f5bf-4a02-a639-82596910dbc3"
		}
	  },
	  "archived" : true
	} ]