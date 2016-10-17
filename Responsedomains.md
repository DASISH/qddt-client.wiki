CodeList A special form of maintainable that allows a single codelist to be maintained outside of a CodeListScheme.


QuestionGrid
    Structures the QuestionGrid as an NCube-like structure providing dimension information, labeling options, and response domains attached to one or more cells within the grid.

QuestionItem
    Structure a single Question which may contain one or more response domains (i.e., a list of valid category responses where if "Other" is indicated a text response can be used to specify the intent of "Other").

ResponseInMixed
    A structure that provides both the response domain and information on how it should be attached, or related, to other specified response domains in the question.

Category
    A category (without an attached category) response for a question item.
    Implemented as: Code.Category = Code.codeValue;

Code
    A coded response (where both codes and their related category value are displayed) for a question item.
    Implemented as: Code.Category = "A_NAME", Code.CodeValue = "A_VALUE"

Numeric
    A numeric response (the intent is to analyze the response as a number) for a question item.
    Implemented as: Code = NULL; (no category is needed)

Scale
    A scale response which describes a 1..n dimensional scale of various display types for a question.
    Implemented as: Code.CodeValue = valid values 1..n + control codes (N/A, Refuses, can't answer, don't know etc)

Text
    A textual response.
    Implemented as: Code = NULL; (no category is needed)

These to be implemented later
    * DateTime; A date or time response for a question item.
    * Distribution;A distribution response for a question, may only be included in-line.
    * Geographic; A geographic coordinate reading as a response for a question item.
    * GeographicLocationCode; A response domain capturing the name or category of a Geographic Location as a response for a question item, may only be included in-line.
    * GeographicStructureCode;A geographic structure category as a response for a question item, may only be included in-line.
    * Location; A location response (mark on an image, recording, or object) for a question, may only be included in-line.
    * Nominal; A nominal (check off) response for a question grid response, may only be included in-line.
    * Ranking; A ranking response which supports a "ranking" of categories. Generally used within a QuestionGrid, may only be included in-line. 

![rd](https://cloud.githubusercontent.com/assets/3939393/19436332/bbf1189e-946f-11e6-893e-59aea367b8d6.png)
[Json Responsedomain](https://github.com/DASISH/qddt-client/wiki/Json-Responsedomain)


![Complete rd](https://cloud.githubusercontent.com/assets/3939393/19436128/b88360a0-946e-11e6-9b57-27249f623da9.png)
![schematic of responsedomain](https://cloud.githubusercontent.com/assets/3939393/19312630/9df59dd6-9093-11e6-9206-d840ad3a5f92.png)