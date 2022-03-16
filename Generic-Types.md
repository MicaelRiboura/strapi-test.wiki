```typescript

type GenericObjectDTO = {
  [key: string]: any
}

interface BaseModelDTO<GenericObject=GenericObjectDTO> {
  id: string;
  attribute: GenericObject;
}
```