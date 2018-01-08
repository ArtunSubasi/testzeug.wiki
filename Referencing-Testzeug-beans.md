Testzeug beans can be referenced by the keyword $ref in order to define tree or graph structures.

## Examples of Testzeug beans with references

```yaml
- id: Homer
  data: 
    name: Homer Simpson
    children:
      - $ref Bart
      - $ref Lisa
    
- id: Bart
  data: 
    name: Bart Simpson
    father: $ref Homer

- id: Lisa
  data: 
    name: Lisa Simpson
    father: $ref Homer
```