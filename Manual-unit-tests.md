# Manual Unit Tests

| Test                 | Input       | Expected | Result | Explanation                      | Pass or Fail |
|-----------------------|-------------|-----------|---------|-----------------------------------|---------------|
| UnitConversionService(module) | 10 ml to dl | 1 dl      | 1 dl    | Testing the conversion module     | Pass  ✅        |
| handleIncompatibleUnitException | 10 xx to dl              |  Incompatible units: xx to dl      | Incompatible units: xx to dl       |  Displays an error message                                 |     Pass    ✅      |
| removeConversionByIndex()  |  "Remove"-button clicked           |   Conversion is removed from the list        |  Conversion is removed from the list       |       "Remove"-button deletes one conversion from list                            |     Pass   ✅       |
| clearConversionHistory()   |   "Clear History"-button          |   The whole list of conversions is deleted        | The whole list of conversions is deleted         |    "Clear History"-button deletes the whole list                             |     Pass    ✅      |
| getConversionHistory()         |    Displays a list of conversions saved in session storage         |  Displaying a list of conversions         |  Diplaying a list of conversions       |       Displays a history of recipes with different conversions             |   Pass    ✅        |
| validate()         |    Recipe name, ingredient, amount, fromUnit, toUnit        |  Validating null and if the field is empty or only blankspaces       |   Validated each field correctly      |       Displays proper error message to user             |   Pass     ✅       |
