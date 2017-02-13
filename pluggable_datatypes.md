# Pluggable data types

Here we will discuss API and implementation details of epgsql's pluggable datatypes.

Corresponding issue is [#109](https://github.com/epgsql/epgsql/issues/109)

Example of pluggable data types for postgresql driver can be found in [Elixir's postgrex driver](https://github.com/elixir-ecto/postgrex/blob/master/lib/postgrex/types.ex)

## Client's API

_How epgsql users may interact with datatype plugins, configure/enable them._

## Plugin API

_Which callbacks they should have? State?_

## Backward compatibility

_May we keep backward compatibility? Should we move some datatypes from epgsql to separate repository (`postgis`, `decimal`, `json` etc)?_

## Implementation details

_Caching? Optimizations? Benchmarks?_
