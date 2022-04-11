Venue types endpoint, supports pagination.

## Fetch venue types

Providing pagination data is optional:

```ruby
types = client.venue_types itemsPerPage: 3, page: 2
types[0].name # => 'Разовая'
```

## Fetch a single venue type

```ruby
type = client.venue_type 1
venue_type.name # => 'Постоянная'
```

## Create venue type

```ruby
venue_type = client.create_venue_type name: 'Новый тип'
venue_type.name # => 'Новый тип'
```