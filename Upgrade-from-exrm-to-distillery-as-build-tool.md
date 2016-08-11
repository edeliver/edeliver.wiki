[Distillery](https://github.com/bitwalker/distillery) is a new release tool for elixir applications and will replace [exrm](https://github.com/bitwalker/exrm) in the future. It builds releases faster, is written in elixir, more configurable and [it's goal is to become a part of mix itself as the standard tooling for elixir releases](http://bitwalker.org/posts/2016-07-21-distillery-vs-exrm-vs-relx/). Switching to distillery as release tool requires the following steps:

 - remove `:exrm` as dependency from your `mix.exs` file
 - add `distillery` as dependency to your `mix.exs` file
```mix
defp deps do
  [ ...
    {:distillery, ">= 0.9.0", warn_missing: false},
    {:edeliver, ">= 1.4.0"},
  ]
end
```
 - ensure that you are using edeliver version `>= 1.4.0`
 - run `mix do deps.clean --unlock --unused, deps.get, mix deps.compile`
 - create initial config by running `mix release.init`
 - edit the config at `rel/config.exs`, according to the [distillery documentation](https://hexdocs.pm/distillery/configuration.html)
 - remove the `rel` dir from your `.gitignore` and add `rel/<your-apps>`
 - add the configuration file and changed `.gitignore` to your repository
 - convert existing [exrm plugins](https://hexdocs.pm/exrm/ReleaseManager.Plugin.html) to [distillery plugins](https://hexdocs.pm/distillery/Mix.Releases.Plugin.html)

For [umbrella projects](https://hexdocs.pm/distillery/umbrella-projects.html) it might be required that some paths need to be adjusted because releases are built and generated at the root folder of the project now. In addition all umbrella releases are built separately by default, but they can be built into a single release if desired.

See also [closed issue #128](https://github.com/boldpoker/edeliver/issues/128).