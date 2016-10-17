This is a simplified view of the datamodel
Comments, Groups, Agent and Useraccess is hidden
![qddt datamodel](https://cloud.githubusercontent.com/assets/3939393/19431618/7ac8b9c8-9459-11e6-8a63-fbe2a11ce86f.png)

* A Survey is a root element of this model. Every Survey has atleast one Study and one Instrument.
    * A Study will have of one or more Modules.
        * A Questionnaire module (Topic Group) will have one or more Concepts.
            * A Concept consist of one or more QuestionItems.
                * Every QuestionItem will have one or more Questions. 
                * Every QuestionItem will have a [Responsedomain](https://github.com/DASISH/qddt-client/wiki/Responsedomains). 
    * An Instrument will have a ordered list of Questions, contained in Question constructs (Control Constructs).