Une surcouche de typage pour [[javascript]]

## Introduction

interfaces, types, 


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
