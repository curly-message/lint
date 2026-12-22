# Lint

A linter for the [Curly Message Format](https://github.com/curly-message/spec).
Nothing in the format fails loudly: a placeholder that never closes is text, a
modifier nobody registered takes the fallback chain, a plural category nobody
wrote an option for renders whatever the chain holds. This finds them in the
text of a message or of a catalogue, before anyone renders it.

```
$ npx curly-lint "locales/{locale}/{namespace}.json"
locales/cs/common.json:3:17  error  `cs` puts 0.5, 1.5 and 2.5 in `many`, and this selection has no `many` option, so those take the fallback chain.  missing-category
```

## Packages

| Path | Package | What it is |
| --- | --- | --- |
| [`lint/`](./lint) | `@curly-message/lint` | The rules, a library over them, and the `curly-lint` command for JSON catalogues: the crate compiled to WebAssembly, for Node, Bun and Deno. |
| [`eslint-plugin/`](./eslint-plugin) | `@curly-message/eslint-plugin` | The rules a single message decides, as ESLint rules, for JSON and for messages in JavaScript and TypeScript. |
| [`rust/`](./rust) | `curly-message-lint` | The rules, the catalogue reader and the `curly-lint` command in Rust: a crate and a native program, and the code the npm packages run. |
| [`python/`](./python) | `curly-message-lint` on PyPI | The crate's `curly-lint` command as a native program, a wheel for each platform it is built for, for projects that install their tools from PyPI. |
| [`go/`](./go) | `github.com/curly-message/lint-go` | The crate's `curly-lint` command for projects that install their tools with the go command: a launcher in Go that carries the native program of each platform it is built for, served from [`curly-message/lint-go`](https://github.com/curly-message/lint-go). |
| [`php/`](./php) | `curly-message/lint` for Composer | The crate's `curly-lint` command for projects that install their tools with Composer: a launcher in PHP that runs the native program of the platform, of those it is built for, served from [`curly-message/lint-php`](https://github.com/curly-message/lint-php). |

The library's README lists every rule. The command line runs all of them,
those that compare one locale with another included. The plugin runs the ones a
single message decides, since ESLint hands a rule one file at a time.

The rules are written once, in the crate. `rust/wasm/` binds it for
WebAssembly, and the library's build compiles that and holds it in its
bundle, so `npm test`, `npm run bench` and a release each need Rust with the
`wasm32-unknown-unknown` target (`rustup target add wasm32-unknown-unknown`)
beside Node.

[`fixtures/`](./fixtures) is the linter's contract as data: messages, lists of
entries and catalogue files, each with the findings a linter answers for it,
and the plural rules it is read with in place of the host's. The library's
suite and the crate's each run every case, the library's through the crate it
holds compiled to WebAssembly, and the set's README says what a
runner in another language does with it.

Issues are filed in the family's shared tracker,
[`curly-message/spec`](https://github.com/curly-message/spec/issues).

## Benchmarks

`npm run bench --workspace <path>` measures what a workspace's build costs:
counts, such as what linting a catalogue reads of it, sizes, and times. A PR
that touches a workspace is benchmarked against its base by `bench.yml`,
which posts a table per workspace on the PR (a PR from a fork finds it in the
job's summary). The crate, the Python package, the Go module and the Composer
package are measured the same way, by the commands their READMEs name.

A time is marked `slower` or `faster` where two measurements in a row find it
so, by a difference significant at 99% and over 3%, and `noise` otherwise. A
count is the lowest of four readings, and `noise` where the lowest is the same
on both sides and another reading is not. A count that grew, a time `slower`
by over 10%, a row gone missing or changing kind, or a row that fails on the
base fails the check unless the PR carries the `bench-accepted` label, and
such a PR says which rows are slower or grew, and why; adding or removing the
label runs it again.

## Releasing

A workspace's release is cut from `main` by the **Publish** workflow
(`.github/workflows/publish.yml`, started by hand with the workspace to
publish and the kind of release). A workspace's changelog's pending section
names the version it will be released as — `### 1.1.0 (Unreleased)` — so a
version is settled in the commit that writes the section rather than in the
dispatch. `patch`, `minor` and `major` cut that section under the `latest`
dist-tag, and the run is refused unless the bump arrives at the version the
section names. `next` publishes a prerelease of that same version —
`1.1.0-next.0`, then `.1` — under the `next` dist-tag and leaves the section
open. The workflow runs the test matrix, bumps the version, cuts the section
where the release closes it, builds, the library's core compiled from clean
by the runner's stable Rust, which the library's `BENCH.md` names, writes the
benchmark of the build into
the workspace's `BENCH.md`, commits, tags (`lint-v1.1.0`,
`eslint-plugin-v1.1.0`), pushes, publishes to npm, and publishes a GitHub
release carrying that changelog section.

The plugin pins the library exactly, so the two release together: the library
first, then a plugin version whose pin names it.

After the tests, the release runs in three jobs, so that no code a dependency
ships runs where the release's credentials are: one settles the version, one
installs, builds and benchmarks with no credential that can push or publish,
and the last takes that build as files. Of the three, only the second runs a
dependency's code, and only the last holds the credentials, in the `release`
environment.

A release that GitHub finds no runner for before its `release` job is reached,
macOS above all, is re-run once by itself (`rerun.yml`): nothing is published
yet, and the jobs that passed are kept. A second time, **Re-run failed jobs** by
hand. So a release is dispatched again only after its run's latest attempt has
ended: one dispatched as `next` beside it would cut a second prerelease.

A release that stops after its tag exists is finished by **Re-run failed
jobs** on its run, before any further release of the workspace and within 30
days of the run or the build artifact's retention, whichever ends first: the
re-run reuses the run's version and build, makes the same commit, finds it
tagged, pushes nothing, and publishes to npm and to GitHub what is not there
yet. Re-running all jobs does not finish it, since a new build writes another
benchmark than the tag holds. A release that stops before its tag exists is
dispatched again, and cuts the same version. A publish that fails saying the
version is published already, right after npm took it, is re-run once more. A
release that cannot be finished this way — a defect in the workflow's own
steps after the push, or a run past that window — stays as far as it got, its
tag and whatever npm took, and the next version is released.

The commit, the tag and the release are made as a GitHub App, whose client ID
and private key the repository holds as the `APP_CLIENT_ID` variable and the
`APP_PRIVATE_KEY` secret; kept in the `release` environment alone, which only
`main` can deploy to, the key is out of every other job's reach. npm holds no
token: the workflow is each package's
[trusted publisher](https://docs.npmjs.com/trusted-publishers), registered,
with `release` as its environment, in the package's settings on npmjs.com or
by naming it to
`npm trust github @curly-message/lint --file publish.yml --repository curly-message/lint --environment release --allow-publish`,
then the same for `@curly-message/eslint-plugin`.
A trusted publisher can be registered only for a package that exists, so the
first version of each, `1.0.0-next.0`, was published by hand from `main` by a
maintainer of the scope (`npm ci && npm run build && npm publish --workspace lint --access public --tag next`,
then the same for `eslint-plugin`); the workflow refuses to run for a package
the registry does not know.

### The crate

The crate is released by the **Rust publish** workflow
(`.github/workflows/publish-rust.yml`, started by hand with the kind of
release), reading `rust/CHANGELOG.md`'s pending section and the release types
as the workspaces' workflow does. crates.io has no dist-tags: `next`
publishes a prerelease version (`1.1.0-next.0`, then `.1`), which Cargo
resolves only for a requirement that names a prerelease, as npm installs a
`next` version only when asked for it. The workflow runs the test matrix,
bumps `version` in `rust/Cargo.toml`, the crate's entry in `rust/Cargo.lock`
and the version `rust/README.md` installs, builds, writes the benchmark of
the release build into `rust/BENCH.md`, verifies the package (`cargo package`
builds the crate from the files it ships), commits, tags (`rust-v1.1.0`),
pushes, publishes to crates.io and publishes a GitHub release carrying the
changelog section, never marked as the repository's latest, which stays an
npm package's. It runs in the same three jobs, with the same App and the same
`release` environment, and the release job publishes only a crate whose
files hash as the verified one's did. A release of the crate that stops once
its tag exists is finished as a workspace's is, by re-running its failed
jobs, and a version crates.io holds already passes where its files hash as
the build's; one that stops before its tag exists is dispatched again.

crates.io holds no token: the workflow is the crate's
[trusted publisher](https://rust-lang.github.io/rfcs/3691-trusted-publishing-cratesio.html),
registered in the crate's settings on crates.io (repository owner
`curly-message`, repository `lint`, workflow `publish-rust.yml`, environment
`release`), and `rust-lang/crates-io-auth-action` exchanges the job's OIDC
token for a token it revokes when the job ends. A trusted publisher can be
registered only for a crate that exists, so the first version,
`1.0.0-next.0`, was published by hand from `main` by an owner with an API
token (`cd rust && cargo publish --locked -p curly-message-lint`); the
workflow refuses to run for a crate crates.io does not know.

### The Python package

The Python package is released by the **Python publish** workflow
(`.github/workflows/publish-python.yml`, started by hand with the kind of
release), reading `python/CHANGELOG.md`'s pending section and the release
types as the others do. PyPI has no dist-tags: `next` publishes a release
candidate (`1.1.0rc0`, then `rc1`), which pip installs only when asked for a
prerelease. The package carries the crate's command, so the workflow refuses a
release while the crate on `main` is not the crate's newest release of its
kind — the files it ships, and the dependencies and features it builds with on
every target, held to those of the newest `rust-v` tag, a stable one for a
stable release — or while `python/README.md` and the changelog's pending
section do not name that release. It then runs **Python build**
(`.github/workflows/build.yml`), which builds a wheel on each platform with
the stable Rust it names, checks what each holds, runs the crate's tests for
that target and `cli.rs` against the command the wheel installs, builds the
sdist beside the x86-64 glibc wheel, builds the command from it on Rust 1.88,
and, on the x86-64 glibc leg, writes the benchmark of the wheel and the sdist
that leg built, the files published, into `python/BENCH.md`. The release job
takes the nine files whose digests the build recorded, commits the version in
`python/pyproject.toml` and `BENCH.md`, tags (`python-v1.1.0`), pushes,
publishes to PyPI and publishes a GitHub release carrying the changelog
section, never marked as the repository's latest. It runs in the same three
jobs, with the same App and the same `release` environment. A release that
stops once its tag exists is finished by re-running its failed jobs within 30
days of the run or the build artifact's retention, whichever ends first, which
builds nothing again: the files PyPI holds already pass where each is the one
built, and the rest are uploaded. Re-running all jobs does not finish it,
since a new build writes other wheels and another benchmark than the tag and
PyPI hold. One that stops before its tag exists is dispatched again.

PyPI holds no token: the workflow is the project's
[trusted publisher](https://docs.pypi.org/trusted-publishers/) (repository
owner `curly-message`, repository `lint`, workflow `publish-python.yml`,
environment `release`), registered for the project `curly-message-lint` before
its first version, `1.0.0rc0`, which the workflow published.

### The Go module

The go command reads a module from a repository's tree at a tag, and builds
it with no step of the module's own, so the native commands have to be files
of that tree. They are no files of this repository, which holds source: the
module is served from
[`curly-message/lint-go`](https://github.com/curly-message/lint-go), a
repository that only the **Go publish** workflow
(`.github/workflows/publish-go.yml`, started by hand with the kind of release)
writes to. A change to the module is a pull request to `go/` here.

The workflow reads `go/CHANGELOG.md`'s pending section and the release types
as the others do, and keeps the version in `go/package.json`, which nothing
publishes. The go command has no dist-tags: `next` cuts a prerelease
(`v1.1.0-next.0`), which the go command takes when asked for it by its
version, and as `latest` only while the module has no stable version. The module's path names no major version, so the workflow refuses a
version of `2.0.0` or more. As for the Python package, it refuses a release
while the crate on `main` is not the crate's newest release of its kind, or
while `go/README.md` and the changelog's pending section do not name that
release. It then runs **Go build** (`.github/workflows/build-go.yml`), which
runs **Python build** for the command of each platform, built and tested
there, takes six of them out of their wheels (for Linux the ones linked
statically against musl), and packs them with the launcher by `go/pack.sh`:
the go command fetches the module from a git repository of the tree, as the
module proxy fetches it from the mirror, which gives the zip a release
serves and its `h1:` sum. The build lints that tree, writes the benchmark of
that module into `BENCH.md`, and on each platform, with Go 1.24 and with the
newest (on macOS the newest alone), installs the launcher from a proxy of the
packed module, runs its tests from the module cache and holds the installed
command to `cli.rs`.

The release job takes the six commands whose digests the build recorded,
commits the version and `go/BENCH.md` and tags (`go-v1.1.0`) here, and makes
the mirror's commit: `go/` as that tag holds it, but for `BENCH.md`, which
was measured on the module and so is no file of it, with the six commands in
`cmd/curly-lint/bin/`, on top of the mirror's `main`, tagged `v1.1.0`. It
pushes neither unless that commit's tree is the one the build packed, tested
and summed. It pushes this repository first, then the mirror, and then asks
`proxy.golang.org` for the version, with the checksum database on, until it
is served, and fails where the sum is not the build's. It publishes a GitHub
release in both repositories, carrying the changelog section, the module's
sum and the SHA-256 of each command, never marked as this repository's
latest. It runs in the same three jobs, with the same `release` environment,
and the App, installed on the mirror too, is what writes to it: no registry
holds a credential, and nothing is registered anywhere, since the first
fetch of a version through the proxy is what records it.

A release that stops once its tag exists is finished by re-running its
failed jobs while the build's artifact is kept, which builds nothing again:
the job finds each tag holding the tree it would push and pushes what is
missing. Re-running all jobs does not finish it, since a new build measures
another `BENCH.md` than the tag holds, and may write other commands. One that stops before its tag exists is
dispatched again. A version the proxy has served stays served, and its sum
stays in the checksum database for good: a tag of the mirror is never moved
or deleted, and a bad version is retracted by a `retract` line in the
`go.mod` of the next.

### The Composer package

Packagist reads a package from the root of a repository, and its versions
from tags that Composer parses as versions, and Composer installs the files
of such a tag and builds nothing, so the native commands have to be files of
that tree. They are no files of this repository, which holds source: the
package is served from
[`curly-message/lint-php`](https://github.com/curly-message/lint-php), a
repository that only the **PHP publish** workflow
(`.github/workflows/publish-php.yml`, started by hand with the kind of
release) writes to. A change to the package is a pull request to `php/` here.

The workflow reads `php/CHANGELOG.md`'s pending section and the release types
as the others do, and keeps the version in `php/package.json`, which nothing
publishes. Packagist has no dist-tags: `next` cuts a release candidate
(`1.1.0-RC.0`), which Composer installs only where a project asks for that
stability. As for the Go module, the workflow refuses a release while the
crate on `main` is not the crate's newest release of its kind, or while
`php/README.md` and the changelog's pending section do not name that
release. It then runs **PHP build** (`.github/workflows/build-php.yml`),
which runs **Python build** for the command of each platform, built and
tested there, takes five of them out of their wheels (for Linux the ones
linked statically against musl, for Windows the x86-64 one), and packs them
with the launcher by `php/pack.sh`: the archive of the tree's tag, as GitHub
serves the mirror's to Composer, in a Composer repository of that one
version, which Composer installs from. The build lints that tree, writes the
benchmark of that package into `BENCH.md`, and on each platform, with each
PHP from 8.2 to the newest (on macOS and on Windows on ARM the newest
alone), installs the package from that repository, as Composer unpacks it
by default and, but on Windows, as it unpacks it with PHP's own zip, runs
the launcher's tests over each install and, on the oldest PHP and the
newest, holds the installed command to `cli.rs`.

The release job takes the five commands whose digests the build recorded,
commits the version and `php/BENCH.md` and tags (`php-v1.1.0`) here, and
makes the mirror's commit: `php/` as that tag holds it, but for `BENCH.md`,
which was measured on the package and so is no file of it, with the five
commands in `commands/`, on top of the mirror's `main`, tagged `v1.1.0`. It
pushes neither unless that commit's tree is the one the build packed and
tested. It pushes this repository first, then the mirror. No step publishes
to Packagist, which learns of the tag through its GitHub hook: the job asks
`repo.packagist.org` for the version for up to 35 minutes, until it is
served from the commit the mirror's tag names, then downloads the archive
Packagist names for it and holds it to the one the build packed, by its
files and by the mode of each command. It publishes a GitHub release in
both repositories, carrying the changelog section and the SHA-256 of each
command, never marked as this repository's latest. It runs in the same
three jobs, with the same `release` environment, and the App, installed on
the mirror too, is what writes to it: no registry holds a credential.

The first release takes two steps by hand, since Packagist reads a package's
name off the `composer.json` on its repository's default branch, which the
mirror has only once the workflow has pushed it. Before the run, the mirror
exists, empty, with the App installed on it. Once the run has pushed, and
while it waits for Packagist, the mirror's URL is submitted on packagist.org
by an account that maintains a package of the `curly-message` vendor, with
Packagist's GitHub hook. A later release is refused before anything is
tagged or pushed while the package is not on Packagist.

A release that stops once its tag exists, as one whose wait for Packagist
ran out, is finished by re-running its failed jobs while the build's
artifact is kept, which builds nothing again: the job finds each tag holding
the tree it would push, pushes what is missing and asks Packagist once more.
GitHub re-runs a run's jobs for 30 days after the run began. Re-running all
jobs, or a new run, does not finish it: a new build measures another
`BENCH.md` than the tag holds, and a new run cuts the next version. Packagist
locks the commit of a version it has read: a tag of the mirror is never
moved or deleted, and a bad version is followed by the next.

## License

[MIT](./LICENSE)
