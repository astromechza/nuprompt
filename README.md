# nuprompt

My new bash prompt. Replacing <https://github.com/astromechza/prompt>.

```shell
# Install from crates.io (requires Rust 1.100+)
cargo install nuprompt

# Or install the latest main branch
cargo install --git https://github.com/astromechza/nuprompt

# Or download a prebuilt binary (Apple Silicon macOS only, see below)

# The following is added to the bash rc or profile:
eval $(nuprompt bash)

# This expands into PS0 and PROMPT_COMMAND. PS0 captures the previous command start time, while PROMPT_COMMAND generates a
# PS1 line with the exit code, duration, user, cwd, and git information. The username is resolved once per shell and
# cached in NUPROMPT_USER (as <uid>:<name>, ignored if the uid doesn't match) because the lookup is slow on macOS.

export NUPROMPT_USER='501:ben';
PS0='$(nuprompt ps0 $$)';
PROMPT_COMMAND='eval $(nuprompt ps1 $$ $?)';
```

The git section shows the branch (or `HEAD` when detached, `NO HEAD` before the first commit) followed by `:` and any of
`s` (staged changes), `d` (dirty worktree), `u` (untracked files), and `?` (the scan hit its time budget, so flags not
shown are unknown rather than clean).

![img.png](img.png)

### Prebuilt binary (Apple Silicon macOS)

Each GitHub release carries a `nuprompt-<version>-aarch64-apple-darwin.tar.gz` plus a `.sha256` checksum. Download them
with either `gh` (latest release, add a tag such as `0.6.0` to pin a version) or `curl`:

```shell
gh release download --repo astromechza/nuprompt --pattern '*-aarch64-apple-darwin.tar.gz*'

# or
VERSION=0.6.0; ASSET="nuprompt-${VERSION}-aarch64-apple-darwin.tar.gz"
curl -fsSLO "https://github.com/astromechza/nuprompt/releases/download/${VERSION}/${ASSET}" \
     -O "https://github.com/astromechza/nuprompt/releases/download/${VERSION}/${ASSET}.sha256"
```

Then verify, unpack, and put it on your `PATH`:

```shell
shasum -a 256 -c nuprompt-*-aarch64-apple-darwin.tar.gz.sha256
tar -xzf nuprompt-*-aarch64-apple-darwin.tar.gz
mkdir -p ~/.local/bin && mv nuprompt ~/.local/bin/
```

The binary is not signed with an Apple Developer ID, so macOS Gatekeeper will refuse to run it if it was downloaded
through a browser. `gh` and `curl` don't mark files as quarantined, so the commands above avoid that. If you did use a
browser, clear the flag with `xattr -d com.apple.quarantine ~/.local/bin/nuprompt`. The checksum only guards against
a corrupted download, not a tampered release.

- `$NUPROMPT_RUST_LOG=debug` will display debug logging information on stderr
- `$NUPROMPT_GIT_TIMEOUT_MS=200` caps how long the git status scan may take (default 200, `0` for no limit). The scan costs roughly 1ms per 1000 tracked files, so this only matters in very large repos
- `$NUPROMPT_NO_GIT=true` will disable git status detection which may increase performance if you're operating in a large git repo (empty, `0`, and `false` leave it enabled)
- `$NO_COLOR=true` will disable coloured output (this happens automatically if stdin is not a terminal)

## FAQ

### Why write a binary? why not use the `PS1` formatting characters and pure bash?

Because I want to.

### Why only an Apple Silicon binary?

I'm the only intended audience and that's what I run. Each version is also published to
[crates.io](https://crates.io/crates/nuprompt), so `cargo install nuprompt` works everywhere else.

### Why do you use bash and not another shell?

Tried ZSH in the past. Got too distracted customising it. Wanted something standard that was more likely to be installed everywhere.

## Background

I'll be using the following bash things:

- `PROMPT_COMMAND` - a command to run before displaying the prompt via `PS1`. The output of this command goes to stdout just before displaying `PS1`.
- `PS1` - is the prompt variable to _render_ (not just print) on the left on a new prompt line. This can contain special variables and colour codes.
- `PS0` - an expression to evaluate just before executing the command captured by the prompt. Any output goes to stdout just before executing the command.

So what can I do with these to make it as easy to understand and install as possible?

Let's start with what I want to represent in my prompt:

1. The current working directory with $HOME replaced by ~
2. The git status if we're in a git directory
3. The exit code of the previous command (if not 0)
4. The current username or id
5. The execution time of the previous command

Firstly, lets assume that `PS1` is set by `PROMPT_COMMAND` in some way. Either, by having a bash function to capture the output, or by outputting some `eval`-able expression that sets it. So this can capture (3) and calculate (1), (2), and (4).

Then, we need to capture the time of the previous command. We can do this by using `PS0` to store the start time of a command in a temporary file associated with the shell process id (under `$XDG_RUNTIME_DIR` when set, otherwise the system temp dir). The bash special parameter `${$}` can be used to capture the PID and then write this to a temporary file. Then in our main prompt, we'll try to read this file and use the contents to calculate an elapsed time.

This leaves us with the form of `PROMPT_COMMAND='eval $(nuprompt ps1 ${$} ${?})` (with `${?}` capturing the previous exit code, and `${$}` capturing the shell process id). One thing I did in the previous version of my prompt was to insert a newline if the prompt wasn't at the left hand margin. This could happen if the previous command output _didn't_ have a newline itself, however, after using this for some time I found that it wasn't clever enough and would frequently break commands if I typed them too fast.
