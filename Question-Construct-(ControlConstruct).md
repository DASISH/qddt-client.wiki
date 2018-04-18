![ControlConstruct](https://github.com/DASISH/qddt-service/blob/master/docs/diagrams/controlconstruct.png)

Control construct have the same hierarchy as concepts. meaning the same logic to build and draw a CC can be used.
This is used by SequenceConstruct to create sequences. (the children of a sequence construct is the sequence)

    QUESTION_CONSTRUCT,
    STATEMENT_CONSTRUCT,
    CONDITION_CONSTRUCT,
    SEQUENCE_CONSTRUCT

All of these types are the same element in the backend a ControlConstruct

QuestionContruct will contain question(s), name,label,description, instructions and attachments (Othermaterials). When a QuestionContruct is included in a sequence, the indexRationale should be shown (editable). This field is used to give a rationale for its place in a sequence.

StatmentConstruct will only contain a statement (empty for all other elements), name optional.

LogicConstrict will only contain a logic (statment) and all other elements are empty, name optional.

SequenceConstruct will only contain child elements name/label/description, all other elements are empty

    {
      "id" : null,
      "modified" : null,
      "modifiedBy" : null,
      "agency" : null,
      "name" : "Posted entity",
      "basedOnObject" : null,
      "version" : null,
      "questionItem" : null,
      "questionItemRevision" : null;
      "changeKind" : null,
      "changeComment" : null,
      "children" : [ ],
      "indexRationale" : null,
      "label" : null;
      "description" : null;
      "questionItem" : null,
      "otherMaterials" : [ ],
      "preInstructions" : [ ],
      "postInstructions" : [ ],
      "logic" : null,
      "parameters" : [ ],
      "controlConstructionKind" : null
    }

a ControlConstruct(statement,logic,question(construct)) can only be used once in a sequence, if the user want to reuse an element in other sequences a basedon copy is needed of this element.