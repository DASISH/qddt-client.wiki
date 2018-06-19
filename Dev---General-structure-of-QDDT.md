This is a simplified view of the datamodel
Comments, Groups, Agent and UserAccess is hidden

[[https://github.com/DASISH/qddt-service/blob/master/docs/diagrams/qddt-data-model-simple.jpg]]

* A [Survey](https://github.com/DASISH/qddt-client/wiki/Conceptual-hierarcy-(SurveyProgam%5CStudy%5CModule%5CConcept)) is a root element of this model. Every Survey has atleast one Study and one Instrument.
  * A Study will have of one or more Modules.
    * An [Instrument](https://github.com/DASISH/qddt-client/wiki/Dev---Instrument) will have a ordered list of Questions, contained in Question constructs ([Control Constructs](https://github.com/DASISH/qddt-client/wiki/Dev---Question-Construct-(ControlConstruct))).
    * A Questionnaire module (Topic Group) will have one or more Concepts.
      * A Concept consist of one or more [QuestionItems](https://github.com/DASISH/qddt-client/wiki/Dev---QuestionItem).
        * Every QuestionItem will have a [Responsedomain](https://github.com/DASISH/qddt-client/wiki/Dev---Responsedomains). 
