# Error List
## [CanBeTypeIncorrect](#CanBeTypeIncorrect)
This error is triggered when the value of any canBe property is trying to be set to anything else then true or false.
## [ValueSetToUndefined](#ValueSetToUndefined)
This error is triggered when the value property is set to an undefined variable. If this property must be turned to undefined one can use the .reset() method.
## [ValueSetToForbiddenType](#ValueSetToForbiddenType)
This error is triggered when the value trying to be set to a value type it was specified by canBe property to not permit value to be set to a certain type.
## [HistoryMaxTypeIncorrect](#HistoryMaxTypeIncorrect)
This error is triggered when the value of history max is tried to be set to a type which is not a number.
## [CanBeTypeIncorrect](#CanBeTypeIncorrect)
This error is triggered when all the canBe properties is set to false. The last canBe property you set will rollback to allow that the value can be set to something.