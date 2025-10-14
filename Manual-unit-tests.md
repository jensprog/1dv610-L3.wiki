# Manual Unit Tests

| Test                 | Input       | Expected | Result | Explanation                      | Pass or Fail |
|-----------------------|-------------|-----------|---------|-----------------------------------|---------------|
| UnitConversionService | 10 ml to dl | 1 dl      | 1 dl    | Testing the conversion module     | Pass          |
| handleIncompatibleUnitException | 10 xx to dl              |  Incompatible units: xx to dl      | Incompatible units: xx to dl       |                                   |     Pass          |
| removeConversionByIndex  |  "Remove"-button clicked           |   Conversion is removed from the list        |  Conversion is removed from the list       |       "Remove"-button deletes one conversion from list                            |     Pass          |
| Row 4                 |             |           |         |                                   |               |
| Row 5                 |             |           |         |                                   |               |
