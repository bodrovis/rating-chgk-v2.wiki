Tournament flags endpoint, doesn't support pagination.

## Fetch tournament flags

```ruby
flags = client.tournament_flags
flags.first.longName # => 'Общий зачёт'
```

## Fetch a single tournament flag

```ruby
flag = client.tournament_flag 2
flag.longName # => 'Младшие школьники (5-9 классы)'
```