Add <a href="https://github.com/rkotze/eye_drops">eye_drops</a> as a dependency to your app.

In your `config/dev.exs` add `eye_drops` to your watchers list and add config for eye_drops:

```elixir
watchers: [node: ["node_modules/brunch/bin/brunch", "watch", "--stdin"],
           mix: ["eye_drops"]]

config :eye_drops,
  tasks: [
    %{
      id: :graphql_update_schema,
      name: "Update GraphQL Schema",
      cmd: "mix graphql.gen.schema",
      paths: ["web/graphql/*"] # path to graphql files
    }
  ]
```

Create lib/mix/tasks/graphql.gen.schema.ex file with the following contents:

```elixir
defmodule Mix.Tasks.Graphql.Gen.Schema do
  @moduledoc """
  Updates GraphQL schema.json file.
  """

  use Mix.Task

  require Logger

  @doc false
  def run(_args) do
    GraphQL.Relay.generate_schema_json!

    # Update js entrypoint to force brunch to recompile
    # and load the new schema.
    # Without this line updating the schema has no effect.
    File.touch!("web/static/js/app.js")
  end
end
```
