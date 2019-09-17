![](/DASISH/qddt-client/wiki/images/seriss-logo.jpg)
# ![](/DASISH/qddt-client/wiki/images/qddt.png) Welcome to the QDDT wiki!

This project has received funding from   the European Union’s FP7 Infrastructures programme under grant agreement No 283646  and the European Union’s Horizon 2020 research and innovation programme under grant agreement No 654221.

The EC is not responsible for the content of this site. Neither the EC nor the project beneficiaries are liable for any use made of the information contained herein or for the content of linked external websites or pages.

### Sites
[qddt.nsd.no - (production)](https://qddt.nsd.no/) 
 
[qddt-test.nsd.no - (dev)](https://qddt-test.nsd.no/)

## Purpose of the QDDT
The Questionnaire Design and Documentation Tool is intended to provide an interactive and dynamic web-based tool which can be used to both document and retrieve information on the complex process of designing a cross-national survey questionnaire.  It should provide a more streamlined and user friendly replacement for the current paper-based word template used to document the European Social Survey’s questionnaire design process.

The QDDT is intended to improve the efficiency of the questionnaire design process.  The tool will provide a means of managing the design process, tracking the development of question items over different stages of pre-testing and review and incorporating input from multiple stakeholders. The QDDT should also provide the basis for generating the final field ready questionnaire from the question items developed and recorded within the tool.  

The QDDT is also intended to improve the transparency of the questionnaire design process and to facilitate knowledge transfer both within the same survey infrastructure across time and across different survey infrastructures.  The tool will serve as an archive of survey metadata, including the rationale behind questions and results from pre-testing as well as the final questions developed,   providing a complete and searchable record of the questionnaire design process.

The tool is intended to form part of a suite of tools documenting different stages of the survey lifecycle including questionnaire design, translation and data processing.  The QDDT’s underlying database for the tool will be structured in line with the internationally coordinated Data Documentation Initiative (DDI).  This will make it possible to import and export data from other DDI-compliant tools being developed under SERISS including a Translation Management Tool (TMT) and Question Variable Database (QVDB). 

The QDDT is being developed primarily with the European Social Survey in mind.   However, it is anticipated that the tool will also be usable by other national and cross-national surveys including SERISS partners SHARE, GGP and EVS and the International Social Survey Programme (ISSP).  The tool’s reusable database model can also be extended to other questionnaire development and documentation

## For users

### General
* [Technical report](https://github.com/DASISH/qddt-client/blob/devel/documents/Annex%201%20QDDT%20Technical%20Documentation%20V1.1.pdf)
* [Domian Model QVDB / QDDT ](https://github.com/DASISH/qddt-client/blob/devel/documents/QVDB_QDDT_domain_model.pdf)
* [Domain model QDDT (extract of QVDB / QDDT model)](https://github.com/DASISH/qddt-client/wiki/QDDT-core-domain-model-v1.5) 
* [QDDT Versioning](https://github.com/DASISH/qddt-client/blob/devel/documents/Versioning%20in%20the%20QDDT%20v1.pdf)
* [QDDT Controlled Vocabularies](https://github.com/DASISH/qddt-client/blob/devel/documents/Controlled_Vocabularies_v1.pdf)
* [QDDT User Acess Rights](https://github.com/DASISH/qddt-client/blob/devel/documents/QDDT%20User%20Roles%20and%20Characteristics%20v1.1.pdf)
* [Saving-hierarchal-structures](https://github.com/DASISH/qddt-client/wiki/User-guide---Saving-hierarchal-structures)
* [Search-Selector-List](https://github.com/DASISH/qddt-client/wiki/User-guide---Search-Selector-List)
* [Example questionnaire to DDI: Sequence](https://github.com/DASISH/qddt-client/wiki/User-guide---Sequence-example)
* [Example questionnaire to DDI: Missing values](https://github.com/DASISH/qddt-client/wiki/DDI---Example-of-defining-missing-values-of-a-response-domain)
* [QDDT Handling of missing values](https://github.com/DASISH/qddt-client/wiki/DDI---Handling-of-missing-values-in-the-QDDT)
* [Supported html tags for text fields](https://github.com/DASISH/qddt-client/wiki/Html-codes-supported-by-text-fields)
### For European Social Survey
* [User guide](https://github.com/DASISH/qddt-client/blob/devel/documents/Annex%202%20QDDT%20User%20manual%20V2.1.pdf)

## For developers 

* [Getting started](https://github.com/DASISH/qddt-client/wiki/Dev---Getting-started)
* [Qddt-Structures-(Json)](https://github.com/DASISH/qddt-client/wiki/Dev---Qddt-Structures-(Json))
* [General-structure-of-QDDT](https://github.com/DASISH/qddt-client/wiki/Dev---General-structure-of-QDDT)
* [Rest api](https://github.com/DASISH/qddt-client/wiki/QDDT---Rest-api)
* [User-roles](https://github.com/DASISH/qddt-client/blob/devel/documents/QDDT%20User%20Roles%20and%20Characteristics%20v1.pdf)
* [Api ref](https://docs.google.com/spreadsheets/d/1VoHg9Xje4KbM1dCmtqChy5r5IBwftYtuQPyOMhpZ3oE/edit#gid=0)
* [Materialize design CSS](http://materializecss.com/)
* [QDDT service (backend) documentation](https://dasish.github.io/qddt-service/)


### DDI master profiles QDDT
* [DDI specification](https://www.ddialliance.org/explore-documentation)
* [Xml profile QuestionItem](https://github.com/DASISH/qddt-client/blob/devel/documents/QDDT%20master%20profile%20QuestionItem%20v1.xml)
* [Xml profile QuestionConstruct](https://github.com/DASISH/qddt-client/blob/devel/documents/QDDT%20master%20profile%20QuestionConstruct%20v1.xml)
* [Xml profile Sequence](https://github.com/DASISH/qddt-client/blob/devel/documents/QDDT%20master%20profile%20Sequence%20v1.xml)
