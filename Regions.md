Regions endpoint, supports pagination.

## Fetch regions

Providing pagination data or search params is optional:

```ruby
regions = client.regions itemsPerPage: 3, country: 'Россия'
regions[1].name # => 'Адыгея'
```

## Fetch a single region

Provide region ID:

```ruby
region = client.region 3
region.country['name'] # => 'Казахстан'
```