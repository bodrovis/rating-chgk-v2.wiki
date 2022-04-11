Towns endpoint, support pagination.

## Fetch towns

Providing pagination data is optional:

```ruby
towns = client.towns itemsPerPage: 2, page: 3
towns[0].name # => 'Анапа'
```

## Fetch a single town

Provide town ID:

```ruby
town = client.town 1
town.name # => 'Абакан'
```