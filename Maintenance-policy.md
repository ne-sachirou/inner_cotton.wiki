We are maintaining these Docker images :

* [docker-elixir](https://github.com/ne-sachirou/docker-elixir)

& these Erlang/Elixir libraries :

* [ConfigZ](https://github.com/cctiger36/config_z)
* [InnerCotton][InnerCotton]
* [KomachiHeartbeat](https://github.com/ne-sachirou/ex_komachi_heartbeat)
* [Mnemonics](https://github.com/ne-sachirou/mnemonics)
* [Mnemonics.ExMachina](https://github.com/ne-sachirou/mnemonics_ex_machina)
* [Phoenix.PubSub.RedisZ](https://github.com/cctiger36/phoenix_pubsub_redis_z)
* [PQueue2](https://github.com/ne-sachirou/pqueue2)
* [RedisZ](https://github.com/ne-sachirou/redis_z)
* [StreamGzip](https://github.com/ne-sachirou/stream_gzip)
* [StreamHash](https://github.com/ne-sachirou/stream_hash)

Here is the maintenance policy of above.

Basic rule
--
The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC 2119][RFC 2119].

### Support 2 major ver. of both Erlang/OTP & Elixir
MUST support 2 major ver. of Erlang/OTP & Elixir.

Erlang/OTP has `MAJOR.minor.patch.patch` versioning & Elixir has `SUPER_MAJOR.MAJOR.minor` one.
We support 2 SUPER_MAJOR & MAJOR ver.
We don't support major ver. older than 3 generations.

Example. When Erlang/OTP X.y & Elixir x.Y.z are the latest, we support :

* Erlang/OTP X.y
* Erlang/OTP X-1.y
* Elixir x.Y-1.z
* Elixir x.Y.z

### Respect Semver
We respect [Semantic Versioning][semver]. `0.y.z` is not stable, but we are using them in our production.

### Keep latest
SHOULD keep dependencies to latest.

We don't lock patch ver. in most cases.
`mix.exs` is set in `~> major.minor` style.
We SHOULD NOT rewrite the assignment when the latest & assigned ver. are compatible.

```elixir
{:example, "~> x.y"},
```

### Use InnerCotton
Use latest or HEAD of [InnerCotton][InnerCotton]. MUST be green `mix cotton.lint`.
SHOULD write [Typespecs](https://hexdocs.pm/elixir/typespecs.html) to all public functions.

### Test
SHOULD write tests by [ExUnit][ExUnit] to all public functions. We want to be the coverage 100%.

[ExUnit]: https://hexdocs.pm/ex_unit/ExUnit.html
[InnerCotton]: https://github.com/ne-sachirou/inner_cotton
[RFC 2119]: https://tools.ietf.org/html/rfc2119
[semver]: https://semver.org/
