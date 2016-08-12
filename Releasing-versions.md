# How to release a new verison

This guide is intended to help the maintainer of this project (Me, pretty much)
release new versions to the public. The project uses OpenSUSE's Open Build
Service to build and distribute repositories for Linux, as well as GitHub and
Travis CI to release binaries, releases and release notes.

## Preparation

Packaging with OBS is a somewhat intricate process. This is because OBS VSs do
not have any kind of internet activated. This means all assets need to be placed
in the source tarball that is sent to OBS. This includes:

 - Rust language and tooling
 - Third party dependencies

The `prepare-release.sh` script handles the packaging of the tarball for us, but
some preparation is required. Ensure these steps are done before you run the
script.

 - Update man page and run `make wsta.md`
 - Bump all versions to the version you want to release
   - `Cargo.toml`
   - `HomebrewFormula/wsta.rb`
   - `build/wsta.spec`
   - `build/debian/`
   - `wsta.1`
 - Run `make wsta.md` to persist version to `wsta.md`
 - Run `cargo build --release` to persist version to `Cargo.lock`
 - Write release notes
   - `build/debian/changelog`
   - `build/wsta.spec`
 - Create a `rust` folder in the project containing the tarball of both the 32-
   and 64-bit rust language and toolchain
 - Ensure `cargo` is at least version 0.10

## Release

Now you can run `prepare-release.sh X.Y.Z`, where `X.Y.Z` is the version number
of the release  and it should package what you need into a `deploy/X.Y.Z.tar.gz`
file. This can be uploaded to OBS, and the build and subsequent release will
kick off automatically.

You probably need to do the former on both a 64- and 32-bit machine, but this is
not yet confirmed. It may be the reason why 32-bit builds on OBS are currently
failing.

Also remember to upload the following files to OBS:

 - `wsta.spec`
 - `wsta.dsc`
 - `debian.tar.gz`

Now, ensure you are on master, and that the commit you are on is tagged with
`X.Y.Z`. If not, fix this and push to master.

Now make a release from that tag on GitHub and attach the release notes you
wrote earlier.

Afterwards you need update the version and ensure the sha in
`HomebrewFormula/wsta.rb` is correct. This can only be done by creating a release
on GitHub and actually checking the hash on the tarball manually. Thus, the
homebrew ruby script needs to be updated after the release has been released.

## Travis cli

*TODO, still missing ARM*

When you create a tag on master, travis cli will see the change and start up. It
will then start createing binaries for all supported platforms, and once done,
attach those to the release of that tag. Thanks to the `rust-eveywhere` project,
you don't actually have to compile any binaries yourself.

IMPORTANT: If appveyor is to work, you must push your stuff first, then tag 
the latest commit, then push the tag. If you do it in any other order, you may
find yourself in a situation where appveyor refuses to build the tag, and thus,
the artifacts. If this happens and you don't want to move tags, you can create
another tag on the `appveyor` branch and push it correctly, have appveyor trigger
and deploy artifacts, then upload those manually and delete the tag.