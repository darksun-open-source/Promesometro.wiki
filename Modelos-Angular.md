

# Partido

``` typescript

export class Partido {
        constructor(
            public nombre: string,
            public imagen: string,
            public candidatos: []
        ){}
    }
```

# Usuario
```typescript
    export class Usuario {
        constructor(
            public nombre: string,
            public correo: string,
            public password: string
        ){}
    }
```
# Promesa
```typescript
    export class Promesa {
        constructor(
            public nombre: string,
            public candidato: string,
            public titulo: string,
            public descripcion: string,
            public avance: number,
            public categoria: string,
            public evidencia: []
        ){}
    }
```

# Candidato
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