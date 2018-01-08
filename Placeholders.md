Data within the Testzeug beans can contain placeholders in order to represent values which are not known during the definition of the test data (e.g. current date or random texts). The list of the placeholders will be developed over time upon requests.

## Examples for the usage of placeholders

```yaml
- id: Fresh Account First Example
  description: An account which was opened today
  data:
    accountName: FreshAccount
    creationDate: $currentDate

- id: Fresh Account Second Example
  description: Placeholders can have parameters. E.g. date formatting
  data:
    accountName: FreshAccount
    creationDate: $currentDate yyyy-MM-dd

- id: Open Account Length Constraints
  description: >
    Invalid formular data for the validation of the length constraints.
    On this example the accountName can have maximal 100 characters.
    The password can have maximal 128 characters.
  data: 
    accountName: $randomText 101
    password: $randomText 129
```