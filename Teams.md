Teams endpoint, supports pagination.

## Fetch teams

Providing pagination data and search params is optional:

```ruby
teams = client.teams itemsPerPage: 2, name: 'Н', page: 3
teams[0].id # => 11
```

## Fetch a single team

Provide team ID:

```ruby
team = client.team 2
team.name # => 'Афина'
```

## Fetch team seasons

```ruby
seasons = client.team_seasons 2, idseason: 9
seasons.first.idseason # => 9
```

Alternatively:

```ruby
team = client.team 2
seasons = team.seasons
seasons.first.idseason # => 9
```

## Fetch team tournaments

```ruby
tournaments = client.team_tournaments 2, pagination: true
tournaments[2].idtournament # => 8
```

Alternatively:

```ruby
team = client.team 2
tournaments = team.tournaments pagination: true
tournaments[2].idtournament # => 8
```