# What is testzeug data?
Test data defined in YAML using a testzeug schema.

## Why?
- YAML is human readable and a great way to store test data!
- Test data should be maintainable, reuseable and easy to identify.

## Examples
```
- id: Martin L.
  description: An adult test person
  type: Person
  data: 
    name: Martin L.
    age: 25
    
- id: Kiddy
  description: A test person who is a minor
  type: Person
  data: 
    name: Kid A.
    age: 17
```