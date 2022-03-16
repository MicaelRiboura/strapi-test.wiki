```typescript

interface GenericObjectDTO {
  [key: string]: any
}

interface BaseModelDTO<GenericObject=GenericObjectDTO> {
  id: string;
  attribute: GenericObject;
}

const model: BaseModelDTO = {
  id: 1,
  attribute: {
    x: 1
    y: a
    z: true
  }
}

interface UserDTO extends GenericObjectDTO {
  name: string;
  createdAt: Date;
  updatedAt: Date;
}

type UserResponseDTO = BaseModelDTO<UserDTO>;

const user: UserResponseDTO = {
  id: "1";
  attribute: {
    name: "Teste"
    createdAt: new Date()
    updatedAt: new Date()
  }
}

```