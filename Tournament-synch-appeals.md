Tournament synch appeals endpoint, doesn't support pagination or fetching collections.

## Fetch a single tournament synch appeal

```ruby
appeal = client.tournament_synch_appeal 1000
appeal.issuedAt # => '2013-04-19T22:28:10+04:00'
```