Venues endpoint, supports pagination.

## Fetch venues

Providing pagination data is optional.

```ruby
venues = client.venues itemsPerPage: 3, page: 2
venues[0].name # => 'Ереван'
```

## Fetch a single venue

```ruby
venue = client.venue 3601
venue.town['name'] # => 'Витебск'
```

## Create venue

```ruby
venue = client.create_venue name: 'Демо', type: {name: 'Демо тип'}
venue.name # => "Демо"
```

## Update venue

```ruby
client.update_venue 123, name: 'Обновлённая'
venue.name # => 'Обновлённая'
```

Alternatively:

```ruby
venue = client.venue 3601
venue.update name: 'Обновлённая'
venue.name # => 'Обновлённая'
```

## Delete venue

```ruby
client.delete_venue 3601
```

Alternatively:

```ruby
venue = client.venue 3601
venue.destroy
```

## Venue requests

```ruby
venue = client.venue 3601
requests = venue.requests
```