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

Textual representation
when maximum is greater than 80 we need to use textarea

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
      "name" : "YYYY-MM-DD",
      "label" : "1900-2100",
      "inputLimit" : {
        "minimum" : "1900-00-00",
        "maximum" : "2100-00-00"
      },
      "hierarchyLevel" : "ENTITY",
      "categoryType" : "DATETIME"
    }
