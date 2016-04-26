Une surcouche de typage pour [[javascript]]

## Introduction

## Utilisation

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
