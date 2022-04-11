Tournament synch requests endpoint, doesn't support pagination or fetching collections.

## Fetch a single tournament synch request

```ruby
req = client.tournament_synch_request 1000
req.venue['name'] # => 'Павлодар'
```