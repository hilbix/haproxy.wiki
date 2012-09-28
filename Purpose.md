For HaProxy there are stable mirrors on GitHub.  And there are dev mirrors on GitHub.
But apparently there is no mirror tracking both, the stable and the dev branch, within one single repo, such that you can easily diff, see the commit graph, etc. (This here can be compared to re-inventing wheels, this time an improved variant with only a single corner.)

## How to use

To download the `packed-refs` and see all branches at my side, you can do

```bash
git clone --mirror https://github.com/hilbix/haproxy.git
```

I am not sure what happens with this all if you fork this on GitHub.

## Branches

Only the master branches are copied here:

- "master" tracks the master of stable
- "dev" tracks the master of the development

If you think the other branches are of interest, leave me a note, but I have no good idea yet on how to automate pushing arbitrary branches.

```bash
$ git branch -avv
  dev                             1dc00ef [upstream/master] BUG/MINOR: to_log erased with unique-id-format
* master                          c754a45 [stable/master] [RELEASE] Released version 1.4.22
  remotes/stable/master           c754a45 [RELEASE] Released version 1.4.22
  remotes/upstream/1.3            6eb3cb9 [MINOR] stats: add a new node-name setting
  remotes/upstream/horms-rebased7 12ed6f9 Teach socket_cache about wildcard addresses
  remotes/upstream/master         1dc00ef BUG/MINOR: to_log erased with unique-id-format
```
(origin pointing to GitHub removed for clarity)

## Sources

```bash
$ git remote -v
stable    http://git.1wt.eu/git/haproxy-1.4.git (fetch)
upstream  http://git.1wt.eu/git/haproxy.git (fetch)
```
(origin pointing to GitHub and unneccessary push targets removed for clarity)

## Tags

There are a zillion of tags copied from the sources, for reference purpose.

## Automatic updates

One of my hosts essentially runs following each day now via CRON:
```bash
git remote update --prune
git push --mirror origin
```

Note that I cannot use `--mirror` on the sources, as two repos shall be combined.
