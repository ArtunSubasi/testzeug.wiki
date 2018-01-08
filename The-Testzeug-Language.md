# The Testzeug Language
The Testzeug Language is a DSL based on YAML. It can be used to define a Testzeug context which contains a collection of Testzeug beans. Each Testzeug bean consists of the following attributes:

* id (mandatory): A unique id to allow referencing by other Testzeug beans, test managers or automated test cases
* description (optional): A description to define the purpose or special properties of this Testzeug bean
* type (optional): This type can be used by automated test cases to interpret the Testzeug bean. The semantics is of the type is not strictly defined. This could be concrete Java class, the name of a GUI screen or something abstract.
* tags (optional): Tags (aka labels) for searching, grouping or filtering purposes
* data (optional): The actual test data

## Example of a Testzeug context containing two Testzeug beans
```yaml
- id: Martin
  data: 
    name: Martin L. Gore
    age: 25
    
- id: Kiddy
  description: A test person who is a minor
  type: Person
  tags: young
  data: 
    name: Kid A.
    age: 17
```
