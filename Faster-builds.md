### Faster builds

edeliver __cleans all downloaded and generated files__ from the previous build __before the next build__ is started by using `git clean -fdx` in the build directory on the build host.
This __includes__ all __dependencies__, all __compiled__ files and all __generated__ and __copied__ release __files__.

This is __recommended__ and done to ensure building a __clean release__ that **work**s __as expected__ and to produce a release, which is __exactly the same for every build__.

But to __build a release faster__, you can use the `--skip-git-clean` command line option to __skip this step completely__. 

When the option `--skip-mix-clean` is used __in addition__, the build process will be fully __incremental__. This also __skips__ the step to __clean__ the __compiled__ files, e.g. in `_build`.

You can also __adjust__ the `GIT_CLEAN_PATHS` env in your `.deliver/config` file to __clean only selected__ files before each build. This value is set to `.` by default which means, that all files are cleaned, but you can set it e.g. to `GIT_CLEAN_PATHS="build rel priv/static/generated"` to clean all files but 
__don't download and compile dependencies for each build__.

To make `--skip-git-clean` the default, you can set `SKIP_GIT_CLEAN="true"` in the config, same with `SKIP_MIX_CLEAN="true"`

#### Caveats

Depending on the build tools your are using there might be deleted or renamed __modules or files from previous builds included into the new release__.
This might produce __runtime errors__ or __unexpected behaviour during runtime__ or deployment of your releases, not during the build process. 