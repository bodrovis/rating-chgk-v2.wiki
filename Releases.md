Releases endpoint, supports pagination.

## Fetch releases

Providing pagination data is optional:

```ruby
releases = client.releases itemsPerPage: 3, page: 2
releases.first.realDate # => '2005-04-01T00:00:00+04:00'
```

## Fetch a single release

Provide release ID:

```ruby
release = client.release 4
release.lastRunRefresh # => '2015-02-09T15:51:22+03:00'
```