Une surcouche de typage pour [[javascript]]

https://www.typescriptlang.org/

## Introduction

interfaces, types, 


## installation
```bash
npm install --save-dev typescript
```


## Utilisation
fichiers **.ts** ou **.tsx**

```
type DummyMember = {
  email?: string
  name: string
  admin?: boolean
}
```

```
function status(params: { auth: Auth, teamId: string }): Promise<StatusResult> {
...
}
```
