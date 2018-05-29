Numeric representation

    {
    "name" : "NUMERIC 0-100000",
    "label" : "Numeric 0-100000",
    "inputLimit" : {
      "minimum" : "0",
      "maximum" : "100000"
    },
    "hierarchyLevel" : "ENTITY",
    "categoryType" : "NUMERIC"
    }

TEXT -> minimum and maximum length of response (if maximum is greater than 80 or 100 we should paint it as <textarea> not <input type="text">

    {
      "name" : "TEXT 0-200",
      "label" : "Text no more than 200 characters",
      "inputLimit" : {
        "minimum" : "0",
        "maximum" : "200"
      },
      "hierarchyLevel" : "ENTITY",
      "categoryType" : "TEXT"
    }

DateTime representation

    {
      "description" : "YYYY-MM-DD",
      "label" : "Date between 1900-2100",
      "inputLimit" : {
        "minimum" : "1900-00-00",
        "maximum" : "2100-00-00"
      },
      "hierarchyLevel" : "ENTITY",
      "categoryType" : "DATETIME"
    }


    {
      "description" : "HH:MM:SS",
      "label" : "Time of day",
      "inputLimit" : {
        "minimum" : "00:00:00",
        "maximum" : "23:59:59"
      },
      "hierarchyLevel" : "ENTITY",
      "categoryType" : "DATETIME"
}