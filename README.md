# Dependabot: grouped update fails when a submodule can't be cloned

The `missing` submodule points to a repository that doesn't exist (in the real case,
a private repository Dependabot has no access to). Dependabot's
`git clone --recurse-submodules` fails on it and the job carries on with the partial
clone, in which the other submodule (`ok`) was cloned but never checked out.
`git status` therefore reports `ok` as modified, which `Workspace::Git#store_change` treats
as a change to commit; `git add` can't stage submodule content, so `git commit` exits 1
and the grouped update aborts with `unknown_error`.

To reproduce: push to a public GitHub repository and enable Dependabot version updates;
the `actions` group (actions/checkout, actions/cache) fails.
