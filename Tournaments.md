Tournaments endpoint, supports pagination.

## Fetch tournaments

Providing pagination data is optional:

```ruby
tours = client.tournaments itemsPerPage: 2, page: 3
tours[0].name # => 'Бостонское чаепитие'
```

## Fetch a single tournament

Provide tournament ID:

```ruby
tour = client.tournament 7798
tournament.name # => 'Игры доброй воли'
```

## Fetch tournament appeals

```ruby
appeals = client.tournament_appeals 7798
appeals[0].questionNumber # => 20
```

Alternatively:

```ruby
tour = client.tournament 7798
appeals = tour.appeals
appeals[0].questionNumber # => 20
```

## Fetch tournament requests

```ruby
requests = client.tournament_requests 7798
requests[0].id # => 101_060
```

Alternatively:

```ruby
tour = client.tournament 7798
requests = tour.requests
requests[0].id # => 101_060
```

## Fetch tournament results

```ruby
results = client.tournament_results 7798, includeTeamMembers: 1, includeMasksAndControversials: 1, includeTeamFlags: 1, includeRatingB: 1, town: 202
results.first.position # => 1
```

Alternatively:

```ruby
tour = client.tournament 7798
results = tour.results includeTeamMembers: 1, includeMasksAndControversials: 1, includeTeamFlags: 1, includeRatingB: 1, town: 202
results.first.position # => 1
```

## Create tournament result

```ruby
result = client.create_tournament_result 1, team: "123", position: 2
result.position # => 2
```

Alternatively:

```ruby
tournament= client.tournament 7798
tournament.create_result team: "123", position: 2
```

## Update tournament result

```ruby
result = client.update_tournament_result 1, team: "123", position: 3
result.position # => 2
```

## Delete tournament result

```ruby
client.delete_tournament_result(1)
```