# Transition Conditions
- operate on a `Valuesable`

### Assertions
- do not mutate values
- always returns values



# Event Fulfillment
- Must return either:
    - `EventSuccessDecoratorResult`
    - `EventFailureResult`

## Unit Tests
- Test for success case and return type assertion
- Test on the failure case and return type assertion



# Initiators
- Returns an object which implements `Valueable`

## Unit Tests
- Test on the assert type
