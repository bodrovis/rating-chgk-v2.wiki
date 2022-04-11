Tournament types endpoint, doesn't support pagination.

## Fetch tournament types

```ruby
types = client.tournament_types
types.first.name # => 'Неизвестный'
```

## Fetch a single tournament type

```ruby
type = client.tournament_type 3
type.name # => 'Синхрон'
```