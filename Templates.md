Testzeug beans can be used as templates which can be concretized by other Testzeug beans in order to reduce redundancy. In other words, Testzeug beans can inherit their data from other Testzeug beans.

## Examples for the usage of Templates

```yaml
- id: Simpson
  data: 
    surname: Simpson

- id: Homer
  template: Simpson
  data: 
    name: Homer
    gender: male
    
- id: Homers Daughter
  template: Simpson
  data: 
    gender: female
    father: $ref Homer

- id: Lisa
  template: Homers Daughter
  data: 
    name: Lisa

- id: Maggie
  template: Homers Daughter
  data: 
    name: Maggie
```