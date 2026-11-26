## Readme

Add the scripts you want in your .bashrc. Move these files in your home directory. 
I usually hide these files to keep my home directory clean.


```bash
source ~/.git-completion
source ~/.git-prompt
```

Modify your prompt.
We'll use the colorized prompt based on the default Ubuntu prompt configuration + git-prompt function. The displayed branch name string length is also limited.

```bash
if [ -f ~/.git-completion ]; then
  source ~/.git-completion
fi

if [ -f ~/.git-prompt ]; then
  GIT_PS1_SHOWDIRTYSTATE=true # Show unstaged (*) and staged (+) changes next to the branch name
  GIT_PS1_SHOWSTASHSTATE=true # Show if something is stashed ($) next to the branch name
  GIT_PS1_SHOWUNTRACKEDFILES=true # Show if there are untracked files (%) next to the branch name
  GIT_PS1_SHOWUPSTREAM="auto" # Show difference between HEAD and its upstream. A "<" behind, ">" ahead, "<>"  diverged and "=" no difference. 
  GIT_PS1_HIDE_IF_PWD_IGNORED=true # Show nothing is directory is ignore by git

  source ~/.git-prompt
  # <terminal title from \e to \a> \e \w <path> \a \u <user> @ \h  <host> : \w <path> [<git-prompt output>] $
  export PS1='\[\e]0;\w\a\]${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\] $(__git_ps1 "[%s]") \$ '

  # Show part of the working directory path to preserve space in prompt.
  export PROMPT_DIRTRIM=2
fi
```

Alternatively, install ```sudo apt-get install git-core bash-completion``` and use ```source /usr/share/bash-completion/completions/git```


### Git aliases

Copy the `[alias]` entries from [`.gitconfig`](.gitconfig) into `~/.gitconfig`,
or include the file from there. Run `git alias-help` to print this reference
from any directory. Run the other aliases inside a Git repository.

```text
NAME
    git alias-help - show usage for these Git aliases

SYNOPSIS
    git alias-help

DESCRIPTION
    <arg> is required; [arg] is optional.

    git prettylog [log-options]
        Show a commit graph across all refs, with author names and dates.

    git prettylog2 [log-options]
        Show the same graph with one line per commit.

    git log-dir
        Show up to 30 commits affecting the current directory, with path statuses.

    git recent
        List local branches with tip commits from the past week, newest first.
        * marks the current branch; [wt: ...] shows where a branch is checked out.

    git most-changed <since> [count]
        Find hotspots in the current history: show path counts, highest first.

    git most-changed-reverse <since> [count]
        Show the same counts, lowest first. Unchanged paths are not listed.

        Both commands default to 10 rows. Blank log lines can count as a row.

    git grep-history <regex>
        Show commits and patches with added or removed lines matching the regex.

    git stashgrep [grep-options] <pattern>
        Search patches without applying stashes. Matches show the stash ID;
        untracked files are excluded by default.

    git gadd <fragment>...
        Stage changed or untracked (not ignored) files whose path contains each
        fragment. Case-insensitive, literal match; works from any subdirectory.
        Reports fragments that match nothing.

EXAMPLES
    git most-changed "30 days ago" 5
    git recent
        * Fri 2026-01-02 (3 days ago    ) feature/demo                 Update defaults [wt: /work/demo]
```

### Examples

#### `most-changed` / `most-changed-reverse`

`<since>` is any date Git understands (`"2 weeks ago"`, `"2025-06-01"`,`yesterday`). Quote it when it contains spaces.

```bash
# Top 5 files touched in the last 30 days
git most-changed "30 days ago" 5
#   14 src/app/config.py
#   11 README.md
#    9 src/app/routes.py
#    6 tests/test_routes.py
#    4 docs/setup.md

# Since a fixed date, default 10 rows
git most-changed "2025-06-01"

# Least-touched files that still changed this year
git most-changed-reverse "2026-01-01" 5
```


#### `grep-history <regex>`

Uses `git log -G`: finds commits whose diff adds or removes a line matching the regex (POSIX extended; quote it so the shell leaves it alone).   
The alias only takes the regex, so pipe the output to `grep` or `less` to narrow results.

```bash
# Who touched a setting, and when
git grep-history 'MAX_RETRIES'

# Regex: assignments to a timeout variable, any value
git grep-history 'timeout[A-Za-z_]*\s*=\s*[0-9]+'

# Either of two names
git grep-history 'old_name|new_name'

# Show only the commit headers
git grep-history 'api_key' | grep '^commit'
```

#### `stashgrep [grep-options] <pattern>`

Options go to `grep`, so `-i` (ignore case), `-E` (extended regex), `-w` (whole word) and `-n` work.  
Result lines are prefixed with the stash ID.

```bash
git stashgrep TODO
# stash@{0}:+    # TODO: handle empty input

git stashgrep -i 'debug'
git stashgrep -E 'print\(|console\.log'
# stash@{2}:+    console.log(state)
```

The prefix tells you which stash to inspect or restore:`git stash show -p 'stash@{2}'` or `git stash apply 'stash@{2}'`.

#### `gadd <fragment>...`

Stages changed (modified, deleted) or untracked files, skipping ignored ones, whose full path contains the fragment.  
Matching is literal and case-insensitive (no glob or regex), so spaces, brackets and `*` in names are fine; quote fragments containing spaces.  
It works from any subdirectory, and you can pass several fragments.

```bash
git gadd readme                  # README.md
git gadd src/utils               # every changed file under any src/utils path
git gadd 'my dir' .py            # two fragments, one containing a space
git gadd zzz                     # gadd: no changed path matches 'zzz'
git status --short               # check what got staged
```

The path is matched against the whole repository-relative path, so a short fragment like `test` can match more than you expect; check with `git status`.
