### Extend edeliver config to fit your needs

You can easily extend the `.deliver/config` file to fit your needs. 

It's
a __bash script__ which is loaded and __executed before__ each __edeliver task__. 
So you can for example do something like that with a few lines:

##### Add confirmation before deploying to production:

If you like to be asked before ~~destroying~~ deploying something ~~on~~ to production, you can add something like this to the `.deliver/config`:

```sh
  __config_confirm() {
    echo ; echo "${2}${1}${txtrst}"; echo
    while true; do
      echo -n -e "\r${2}Are you sure? (y|n): ${txtrst}"
      read -n 1 option
      [ "$option" = "y" ] && echo && break
      [ "$option" = "n" ] && echo && exit 1
    done  
  }

  [[ "$COMMAND" = "deploy" ]]  && [[ "$DEPLOY_ENVIRONMENT" = "production" ]] && \
      __config_confirm "DEPLOYING TO PRODUCTION!" "${txtred}" && \
      __config_confirm "REALLY SURE????!" "${txtred}"

```

##### Install migration only on a single production host if your cluster uses the same database:

If you like to __run__ the __migrations always__ just on __on a single__ production __host__, because serveral production hosts connect to the same database, you can either use the `--host=single-production-host.com` command line argument each time you run a migration like this...

  - `edeliver migrate up --version=new-version --host=single-production-host.com`

... or __add something like this__ to the `.deliver/config`

```sh
  [[ "$COMMAND" =~ migrat.*  ]] && [[ "$DEPLOY_ENVIRONMENT" = "production" ]] && \
      PRODUCTION_HOSTS="single-production-host.com"
```


##### Allow to build a release and download it to localhost, not to the release store:

If you like to __test and inspect__ your __release before uploading__ it to the remote release store,
where it can be deployed also by others, you can...

 - use a custom `LOCAL` flag for building: `LOCAL=true mix edeliver build release` 
 - inspect the release in `.deliver/releases/$RELEASE-$VERSION.tar.gz`
 - test your release on a staging host `mix edeliver deploy release to staging --version=$VERSION`
 - upload it to the release store if you thinks it's ready to be deployed by everybody: `edeliver upload release $VERSION` 

... if you add something like this to the `.deliver/config`

```sh
if [[ "$LOCAL" != "true" ]]; then # use remote release store
  RELEASE_STORE="user@remote-release-store-host.com:~/releases"
else # use default local release store
  echo -e "\n${txtylw}Using local release store.${txtrst}"
fi

```
