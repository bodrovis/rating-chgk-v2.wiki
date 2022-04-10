Countries endpoint, supports pagination.

## Fetching countries

Providing pagination data or search params is optional:

```ruby
countries = client.countries itemsPerPage: 2, name: 'Бе'
countries.first.name # => "Беларусь'
```

## Fetch a single country

Provide country ID:

```ruby
country = client.country 20
country.name # => Нидерланды
```

## Create country

```ruby
country = client.create_country name: 'Тестовая страна'
country.name # => 'Тестовая страна'
```

## Update country

Provide country ID and its data:

```ruby
country = client.update_country 20, name: 'Лирия'
country.name # => 'Лирия'
```

Alternatively:

```ruby
country = client.country 20
country.update name: 'Обновлённая страна'
```

## Delete country

Provide country ID:

```ruby
client.delete_country 1
```

Please note that the response has status code 204 and does not contain any data.

Alternatively:

```ruby
country = client.country 20
country.destroy
```