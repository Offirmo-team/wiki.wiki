Une [[base de données orientée graphe]] distribuée.


## Introduction
https://dgraph.io/
> Dgraph is a distributed, low-latency, high throughput graph database, written in Go. It puts a lot of emphasis on good design, concurrency and minimizing network calls required to execute a query in a distributed environment.
* graph
* UTF-8
* multi-locales https://tour.dgraph.io/basic/4/
* geoloc


https://tour.dgraph.io/basic/3/
> There are two kinds of nodes in a graph, let’s call them nodes and values (or literals). In the example, nodes representing people have a name edge to a string value and an age edge to an int value. A value can’t have any edges coming out of it.

> Here are the types you can use to store values in Dgraph: (Dgraph Type/Description)
* `int`	signed 64 bit integer
* `float	` double precision floating point number
* `string` string
* `bool` boolean
* `id` ID’s stored as strings
* `dateTime` RFC3339 time format with optional timezone eg: 2006-01-02T15:04:05.999999999+10:00 or * 2006-01-02T15:04:05.999999999
* `geo` geometries stored using go-geom
* There’s also the `uid` type, for nodes. The schema tells us the friend edge goes from one node to another, but not to a value.

## Installation


## Utilisation
* Query language https://docs.dgraph.io/query-language/
* UX ("ratel") http://localhost:8000/

```
ENDPOINT: /ALTER

name: string @index(term) .
age: int @index(int) .
friend: uid @count .
industry: string @index(term) .
boss_of: uid .
boss_of: uid @reverse .

director.film: uid @reverse @count .
genre: uid @reverse .
initial_release_date: dateTime @index(year) .
name: string @index(term) .
starring: uid @count .


ENDPOINT: /MUTATE
// _:myID <an_edge> "something"@en .
{
  set {
    _:michael <name> "Michael" .
    _:michael <age> "39" .
    _:michael <friend> _:amit .
    _:michael <friend> _:sarah .
    _:michael <friend> _:sang .
    _:michael <friend> _:catalina .
    _:michael <friend> _:artyom .
    _:michael <owns_pet> _:rammy .

    _:amit <name> "अमित"@hi .
    _:amit <name> "অমিত"@bn .
    _:amit <name> "Amit"@en .
    _:amit <age> "35" .
    _:amit <friend> _:michael .
    _:amit <friend> _:sang .
    _:amit <friend> _:artyom .

    _:luke <name> "Luke"@en .
    _:luke <name> "Łukasz"@pl .
    _:luke <age> "77" .

    _:artyom <name> "Артём"@ru .
    _:artyom <name> "Artyom"@en .
    _:artyom <age> "35" .

    _:sarah <name> "Sarah" .
    _:sarah <age> "55" .

    _:sang <name> "상현"@ko .
    _:sang <name> "Sang Hyun"@en .
    _:sang <age> "24" .
    _:sang <friend> _:amit .
    _:sang <friend> _:catalina .
    _:sang <friend> _:hyung .
    _:sang <owns_pet> _:goldie .

    _:hyung <name> "형신"@ko .
    _:hyung <name> "Hyung Sin"@en .
    _:hyung <friend> _:sang .

    _:catalina <name> "Catalina" .
    _:catalina <age> "19" .
    _:catalina <friend> _:sang .
    _:catalina <owns_pet> _:perro .

    _:rammy <name> "Rammy the sheep" .

    _:goldie <name> "Goldie" .

    _:perro <name> "Perro" .
  }
}
{
  delete {
    # Delete a single triple
    <0x1c3eb> <name> "Steven" .
    <0x1c3eb> <age> "38" .

    # Delete all triples for a given edge
    <0x1c3eb> <friend> * .

    # Delete all triples for a given node
    <0x1c3eb> * * .
  }
}


ENDPOINT: /QUERY
{
  everyone(func: anyofterms(name, "Michael Amit")) {
    name
    friend {
      name@ru:ko:en
      friend { expand(_all_) { expand(_all_) } }
    }
  }
}
{
  find_michael(func: eq(name@., "Michael")) {
    uid
    name@.
    age
  }
}
{
  find_someone(func: eq(name, "...name in here...")) {
    name
    age
  }
}
{
  find_someone(func: uid(...uid number here...)) {
    name
    age
  }
}
{
  michaels_friends(func: eq(name, "Michael")) {
    name
    age
    friend {
      name@.
    }
  }
}
{
  michaels_network(func: eq(name, "Michael")) {
    name
    age
    friend {
      name@.
    }
    owns_pet {
      name@.
    }
  }
}
schema(pred: [name, age, friend, owns_pet]) {
  type
  index
}
{
  expand(func: allofterms(name, "Michael")) {
    expand(_all_) {
      expand(_all_) {
        expand(_all_)
      }
    }
  }
}
```


