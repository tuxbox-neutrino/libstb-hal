libstb-hal
==========

The headers in `libcoolstream/hd1/` and `libcoolstream/hd2/` are
libcoolstream's, not GPL; see [libcoolstream/README.md](libcoolstream/README.md).

Branches
--------

Development happens on the branch `master`.

The branches were rearranged in December 2026. Until then development
happened on `mpx`, and the name `master` belonged to an older branch
whose last commit is from 2017. Since then:

- `master` continues `mpx`. No history was rewritten: `master` starts
  at the last commit of `mpx`.
- `mpx` is frozen: it gets no new commits. It stays only so that older
  build recipes (the files that tell an image build which source to
  fetch) that still name it keep working.
- `archive/master` is the old `master`. It still contains the backends
  for azbox, spark and tripledragon and is kept for reference only.

### Moving a clone made before the change

The steps below move a clone to the current `master`. A clone made
before the change needs them once; in a clone that already follows the
current `master` they do no harm. Run them in a shell inside the clone.

First check whether the clone has a local branch `master`:

    git branch --list master

If this prints nothing, which is the usual case, go on with the command
below. If it prints a line, read "A local `master` from before the
change" at the end of this section first.

Then move the clone to `master`. This is one command: it downloads the
current state, changes the checked-out branch, and stops at the first
step that fails.

    git fetch origin && \
        git -c checkout.defaultRemote=origin checkout master && \
        git merge --ff-only origin/master

The command assumes that the remote `origin` is this repository; `git
remote -v` shows its address. If the remote has another name in your
clone, use that name in place of `origin` everywhere.

If the command stops:

- Git does not know `master`: the clone was made with `--single-branch`
  or `--depth`. Run `git remote set-branches --add origin master`, then
  the command again.
- Git names files that are in the way: these are uncommitted changes.
  Git never overwrites them; it carries them over where it can. Commit
  them on the branch you are on, then run the command again.
- The last step fails because git cannot fast-forward: your local
  `master` is not the published one. Do not go on here; read "A local
  `master` from before the change" below.

If your clone has a local branch `mpx`, commits of your own stay on it;
`git log --oneline origin/mpx..mpx` lists them. If there are any, run
`git cherry-pick origin/mpx..mpx` on `master` afterwards to bring them
over. If that reports a conflict, either resolve it as git describes
and go on with `git cherry-pick --continue`, or undo it with
`git cherry-pick --abort`. Your commits stay on `mpx` in both cases.
Other branches of your own that start from `mpx` need no change: the
history of `mpx` is part of `master`.

To check the result, run `git status -sb`. Its first line reads
`## master...origin/master`. A note in square brackets after it means
that your `master` differs from the published one; that is expected
only after you brought commits of your own over.

### A local `master` from before the change

If `git branch --list master` prints a line, find out which branch
your `master` is:

    git branch --list master --contains origin/mpx

If this prints nothing, it is the old `master`. Give it the name that
branch has now, then run the command of the previous section:

    git fetch origin && git branch -m master archive/master && \
        git branch -u origin/archive/master archive/master

Commits of your own on it stay on it under the new name.

If the check prints a line, your `master` already is the current one
and needs no new name. Should the command of the previous section still
stop at its last step, your `master` has commits of your own; bring it
up to date the way you usually do, for example with `git pull --rebase`.

If git reports an error instead, the clone does not know `mpx`: it was
made with `--single-branch` or `--depth` and follows `master` only.
`git log -1 --format=%cs master` then tells the two apart. A date in
2017 or earlier means that its `master` is the old one. Rename it with

    git branch -m master archive/master && \
        git branch --unset-upstream archive/master

and run the command of the previous section. A later date means that
its `master` is the current one and needs no new name.
