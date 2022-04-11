Seasons endpoint, doesn't support pagination.

## Fetch seasons

```ruby
seasons = client.seasons
seasons.first.dateStart # => '2002-09-01T00:00:00+04:00'
```

## Fetch a single season

Provide season ID:

```ruby
season = client.season 5
season.dateEnd # => '2000-08-31T00:00:00+04:00'
```

## Create season

```ruby
season = client.create_season dateStart: '2022-02-05T19:37:45.004Z', dateEnd: '2022-02-05T19:37:45.004Z'
season.dateStart # => '2022-02-05T19:37:45.004Z'
```

## Update season

Provide season ID and params:

```ruby
client.update_season 1, dateStart: '2022-02-05T19:37:45.004Z', dateEnd: '2022-02-05T19:37:45.004Z'
season.dateStart # => '2022-02-05T19:37:45.004Z'
```

Alternatively:

```ruby
season = client.season 5
season.update dateStart: '2022-02-05T19:37:45.004Z', dateEnd: '2022-02-05T19:37:45.004Z'
```

## Delete season

```ruby
client.delete_season 5
```

Alternatively:

```ruby
season = client.season 5
season.destroy
```