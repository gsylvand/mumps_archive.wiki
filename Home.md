Welcome to the mumps_archive wiki!

mumps_archive is a git repository hosting many versions of MUMPS solver. **The source code available here are the exact tar ball of the original project, but the original developers have nothing to do with the current project.**

Information on this solver can be found here : [https://mumps-solver.org/](https://mumps-solver.org/)

It is maintained and developped by [MUMPS Technologies](https://mumps-tech.com/)

To add a new version in this repo, I use the following script:
```
#!/usr/bin/env bash
set -ex
version="5.8.2"

rm -rf *
curl -kL https://mumps-solver.org/MUMPS_${version}.tar.gz | tar -z -x --strip 1
COMMIT_DATE=$(sed -n '2p' VERSION)
git add *
GIT_COMMITTER_DATE="$COMMIT_DATE" git commit --date="$COMMIT_DATE" -m "MUMPS v${version}" --author="The MUMPS Team<contact@mumps-tech.com>"
git tag "${version}"
```
