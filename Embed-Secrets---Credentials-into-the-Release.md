If you want to embed __configuration containing secrets / credentials__ into the release which is not included into the repository (recommended), you have several options. 

If you use __different credentials for different deploy hosts or__ different deploy __destinations__ (production / staging) - or different configuration in general - one option is to [__link__ the sys.config or vm.args](https://github.com/boldpoker/edeliver/wiki/Use-per-host-configuration). Which means __not embedding__ them __but installing them on the deploy hosts__.

If the __configuration__ including the secret credentials __is the same for all deploy hosts or__ you __deploy only to a single host__ you can also use a [pre hook](https://github.com/boldpoker/edeliver/wiki/Run-additional-build-tasks) to __copy the secret credentials__ from your development machine to the build host __when building the release__:


```elixir
# config/config.exs
# checked in into your repository
...
import_config "secret.exs"
```

```elixir
# .secret/production.secret.exs
# not checked in into the repository
# available only on your local machine

config your_app, YourApp.Repo,
  database: "your_database"
  username: "your_user_name"
  password: "your_secret_password"

```

```sh
# exclude secret credentials from repository
echo ".secret/production.secret.exs" >> .gitignore
```

```sh
# .deliver/config

pre_erlang_get_and_update_deps() {
  # copy it from the local machine to the build host when building
  local _local_secret_config_file=".secret/production.secret.exs"
  if [ "$TARGET_MIX_ENV" = "prod" ]; then
    status "Copying '$_local_secret_config_file' file to build host"
    scp "$_local_secret_config_file" "$BUILD_USER@$BUILD_HOST:$BUILD_AT/config/secret.exs"
  fi
}
```

Or __if the config__ containing the secrets which should be embedded into the release __is stored on the buildhost itself__, e.g. at `~/production-config/secret.exs`:

```sh
pre_erlang_get_and_update_deps() {
  # copy it on the build host to the build directory when building
  local _secret_config_file_on_build_host="~/production-config/secret.exs"
  if [ "$TARGET_MIX_ENV" = "prod" ]; then
    status "Copying '$_secret_config_file_on_build_host' file to build dir"
    __sync_remote " # execute on build host
      cp '$_secret_config_file_on_build_host' '$BUILD_AT/config/secret.exs'
    "
  fi
}
```
