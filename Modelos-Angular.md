# Modelo Promesas Por Categoria
``` typescript
    export class promesasXCa {
        constructor(
            public categoria: string
        ){}
    }
```

# Agregar Partido

``` typescript

export class Partido {
        constructor(
            public nombre: string,
            public imagen: string
        ){}
    }
```

# Agregar Usuario
```typescript
    export class Usuario {
        constructor(
            public nombre: string,
            public correo: string,
            public password: string
        ){}
    }
```
# Agregar Promesa
```typescript
    export class Promesa {
        constructor(
            public nombre: string,
            public candidato: string,
            public titulo: string,
            public descripcion: string,
            public avance: number,
            public categoria: string,
            public evidencia: string
        ){}
    }
```

# Agregar Candidato
```typescript
    export class Candidato {
        constructor(
            public nombrePartido: string,
            public nombre: string,
            public imagen: string,
            public rol: string
        ){}
    }
```