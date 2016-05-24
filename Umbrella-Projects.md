#### Build and Deploy Umbrella Projects

To be able to build and deploy releases and hot code upgrades for [umbrella projects](http://elixir-lang.org/getting-started/mix-otp/dependencies-and-umbrella-apps.html) you __need to set__ the `RELEASE_DIR` env in the `./deliver/config` to:

```bash
# .deliver/config
RELEASE_DIR="$BUILD_AT/apps/$APP/rel/$APP"
``` 

This is necessary because the release dir can't be auto-detected by edeliver. When using [exrm](https://github.com/bitwalker/exrm), the old release must be copied and extracted to the correct (release) directory already before building, and detecting the release dir automatically is possible only after the build process. In addition exrm generates a release for each umbrella project and it is not possible for edeliver to detect the correct release containing the main application automatically.

In addition __[auto-versioning](https://github.com/boldpoker/edeliver/wiki/Auto-Versioning) does not work for umbrella projects__. You need to implement auto-versioning yourself by modifying the application version __for each umbrella project__, e.g. like this:

```elixir
 # apps/master_app/mix.exs

 def project do
    [app: :master_app,
     version: append_revision("0.0.1"),
     deps_path: "../../deps",
     lockfile: "../../mix.lock",
     elixir: "~> 1.0",
     deps: [{:app_one, in_umbrella: true}, {:app_two, in_umbrella: true}]
  end

  def append_revision(version) do
    "#{version}+#{revision}"
  end

  defp revision() do
    System.cmd("git", ["rev-parse", "--short", "HEAD"])
    |> elem(0)
    |> String.rstrip
  end
```

This should be done for all umbrella projects to be able to generate upgrade instructions for them:

```elixir
 # apps/app_one/mix.exs

  def project do
    [app: :app_one,
     version: append_revision("0.0.1"),
     deps_path: "../../deps",
     lockfile: "../../mix.lock",
     elixir: "~> 1.0",
     deps: deps]
  end

  def append_revision(version) do
    "#{version}+#{revision}"
  end

  defp revision() do
    System.cmd("git", ["rev-parse", "--short", "HEAD"])
    |> elem(0)
    |> String.rstrip
  end
```

You can find more examples how to automatically add metadata to the version in the [`Mix.Tasks.Release.Version`](https://github.com/boldpoker/edeliver/blob/master/lib/mix/tasks/release_version.ex) task.

-----
Examples are taken from the [exrm umbrella test project](https://github.com/bitwalker/exrm-umbrella-test).