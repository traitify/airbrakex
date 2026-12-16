# Airbrakex [![Package Version](https://img.shields.io/hexpm/v/airbrakex.svg)](https://hex.pm/packages/airbrakex) [![Code Climate](https://codeclimate.com/github/fazibear/airbrakex/badges/gpa.svg)](https://codeclimate.com/github/fazibear/airbrakex) [![Build Status](https://travis-ci.org/fazibear/airbrakex.svg?branch=master)](https://travis-ci.org/fazibear/airbrakex)
Elixir client for the [Airbrake](https://airbrake.io) service!

## Installation

Add Airbrakex as a dependency to your `mix.exs` file:

```elixir
defp deps do
  [{:airbrakex, "~> 0.1.9"}]
end
```

If on Elixir 1.3 or lower you will need to add it to your applications.

```elixir
def application do
  [applications: [:airbrakex]]
end
```


Then run `mix deps.get` in your shell to fetch the dependencies.

### Configuration

It requires `project_key` and `project` parameters to be set
in your application environment, usually defined in your `config/config.exs`.
`logger_level` and `environment` are optional.

```elixir
config :airbrakex,
  project_key: "abcdef12345",
  project_id: 123456,
  logger_level: :error,
  environment: Mix.env
```

#### Advanced Configuration

If you want to use errbit instance, set custom url as `endpoint`.
If you connect through a proxy or need to pass other specific options to
`HTTPoison` you can use `http_options`, see https://hexdocs.pm/httpoison/HTTPoison.html#request/5
for a list of the available options.

```elixir
config :airbrakex,
  project_key: "abcdef12345",
  project_id: 123456,
  endpoint: "http://errbit.yourdomain.com",
  http_options: [ssl: [cacertfile: "/path/to/certfile.pem"]]
```

## Usage

```elixir
try do
  IO.inspect("test",[],"")
rescue
  exception -> Airbrakex.notify(exception)
end
```

### Logger Backend

There is a Logger backend to send logs to the Airbrake,
which could be configured as follows:

```elixir
config :logger,
  backends: [:console, Airbrakex.LoggerBackend]
```

The backend never waits on Airbrake. Each notice is built and sent in a
supervised task, off the Logger process, so a slow or unreachable Airbrake
adds no latency to `Logger` calls. At most `max_concurrent_notices` notices
(default 10) are in flight at once; notices beyond that are dropped, not queued.
The value is read when the `:airbrakex` application starts.

```elixir
config :airbrakex,
  max_concurrent_notices: 10
```

When the `:airbrakex` application stops, it waits up to 2 seconds for notices
already in flight. Once the VM is stopping, new requests can no longer be
started, so an error logged immediately before shutdown is only reported if
the service flushes first. That wait is opt-in, because a flush blocks every
Logger backend while it waits and `ExUnit.CaptureLog` flushes after each capture:

```elixir
# e.g. config/prod.exs
config :airbrakex,
  drain_on_flush: true
```

With it set, `Logger.flush/0` waits up to 2 seconds for notices in flight.
Leave it unset in `config/test.exs`, or better, do not attach the backend in test.

A notice that has not finished after `notice_deadline` (default 5000 ms) is
stopped, so a trickling Airbrake cannot hold a slot indefinitely. The value
must be a positive integer of milliseconds; anything else (a string read from
an env var, `:infinity`, zero, a negative number) falls back to the default.

```elixir
config :airbrakex,
  notice_deadline: 5_000
```

Dropped notices are counted. `Airbrakex.dropped_notices/0` returns the number
dropped since the application started; export it as a metric to see when
Airbrake is under-reporting.

Logger notices use their own hackney connection pool (`:airbrakex`), sized to
`max_concurrent_notices`, so they neither take connections from the service's
default pool nor wait behind the service's own requests when that pool is full.
Setting a `hackney:` key in `http_options` replaces this and puts notices back
on whichever pool you name (or the default pool).

Logger notices use a 1 second connect and receive timeout.
`Airbrakex.notify/2` and `Airbrakex.Plug`, which send in the caller's process,
use 3 seconds. `http_options` overrides both:

```elixir
config :airbrakex,
  http_options: [timeout: 2_000, recv_timeout: 2_000]
```

### Plug

You can plug `Airbrakex.Plug` in your web application Plug stack to send all exception to Airbrake

```elixir
defmodule YourApp.Router do
  use Phoenix.Router
  use Airbrakex.Plug

  # ...
end
```

### Ignore

You can ignore certain types of errors by specifying a global `:ignore` as well as an `:ignore_backend` config key:

#### Global ignore

This will prevent errors from being sent from the notifier to Airbrake

```elixir
config :airbrakex,
  ...
  # List form
  ignore: [Phoenix.Router.NoRouteError]
  # OR
  # Function
  ignore: fn(error) ->
    cond do
      error.type == Phoenix.Router.NoRouteError -> true
      String.contains?(error.message, "Ecto.NoResultsError") -> true
      true -> false
    end
  end
```

#### Ignore Backend

This is only needed if you are using the [Logger Backend](#logger-backend).

`:ignore_backend` prevents logs from being sent from the backend to the notifier. For example, it can be used to prevent errors that are already being logged by the plug from double logging.

```elixir
config :airbrakex,
  ...
  # Function
  ignore_backend: fn(log) ->
    cond do
      {_, message, _, _} = log ->
        Enum.at(message, 2) == "MyApp.Endpoint"
      true -> false
    end
  end
```


## Thankx
 - [Airbrake Elixir](https://github.com/romul/airbrake-elixir)
 - [AirbrakePlug](https://github.com/romul/airbrake_plug)
 - [Rollbax](https://github.com/elixir-addicts/rollbax)

## Thank you!

[![Become Patreon](https://c5.patreon.com/external/logo/become_a_patron_button.png)](https://www.patreon.com/bePatron?u=6912974)
