In responsedomain we use responseCardinality to specify the minimum and maximum number of responses allowed for this response domain.
For scale domain this should always be minimum = 1 and maximum = 1  (only one value can be selected on a (simple) scale).
For List (catagoeylist/codelist/missingvalueslist/mixed) it can be from minimum = 1 and maximum = 1 to 
minimum = max#element and maximum = max#element.
When maximum is greater than 1 we have multiple choice and we need to change from **radiobuttons **to **checkboxes**

In managedRepresentation (Catagory root element) the meaning is the same as for responsedomain, and a responsedomain should, if possible use that from its template, as least as a default value (that the user can change)
it is called inputLimit, not responseCardinality.

For input catagories (DATETIME,TEXT, NUMERIC) it will have different meaning.

DATETIME -> valid start and end date.

TEXT -> minimum and maximum length of response (if maximum is greater than 80 or 100 we should paint it as `<textarea>` not `<input type="text">`

NUMERIC -> valid range (i.e. number between 10 and 100)
