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

    git gadd <name-fragment>
        Stage matching paths at the repository root, including changes inside
        matching directories.

EXAMPLES
    git most-changed "30 days ago" 5
    git recent
        * Fri 2026-01-02 (3 days ago    ) feature/demo                 Update defaults [wt: /work/demo]
```
