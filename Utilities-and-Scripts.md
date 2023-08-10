This is a place to store utility scripts that we may use from time to time.

They were useful when they were created, but as time moves on they may now not be so useful.

## Documentation Version Select dropdown patching

With Micronaut 4.0.0 we had a bug in micronaut-build that caused the versions select dropdown to only contain `LATEST` and `SNAPSHOT`.

[This was fixed in version 6.5.5 of the build plugins](https://github.com/micronaut-projects/micronaut-build/pull/599).

To patch the documentation (once the project has been updated to use 6.5.5 and the snapshot docs have been published), I wrote a script:

```bash
#!/usr/bin/env bash

# The project in micronaut-projects of interest
PROJECT=$1

# If we haven't specified a project, then stop here
if [ -z "$PROJECT" ]; then
    echo "No project name supplied"
    exit 1
fi

CLONE_LOCATION="/tmp/$PROJECT-docs"

# If the directory already exists then stop
if [ -d "$CLONE_LOCATION" ]; then
  echo "$CLONE_LOCATION already exists.  Stopping due to an abundance of caution."
  exit 2
fi

# The regex to spot the line with the version select on it
PATTERN="<select style='max-width:"

# The html with the correct options in it
CORRECT="snapshot/guide/index.html"

# Clone the repo into /tmp and cd to it
cd /tmp
git clone https://github.com/micronaut-projects/$PROJECT.git --branch gh-pages --single-branch $CLONE_LOCATION --depth 1
cd $CLONE_LOCATION

# Grab the line as it should be from the correct path
FIXED=$(grep "$PATTERN" "$CORRECT")

# Remove the "selected" from the snapshot option
FIXED=$(echo "$FIXED" | sed "s/ selected='selected'/ /")

PATCHED=""
for directory in */ ; do
  FOUND=$(grep "$PATTERN" "${directory}guide/index.html")
  VERSION_COUNT=$(echo "$FOUND" | tr " " "\n" | grep -c "</option>")
  if [[ $VERSION_COUNT -gt 2 ]]; then
    echo "[✅ SKIP] $directory with $VERSION_COUNT version options"
  else
    TRIMMED_DIRECTORY="${directory%?}"
    if [ "$TRIMMED_DIRECTORY" = "latest" ]; then
      TRIMMED_DIRECTORY="LATEST"
    elif [ "$TRIMMED_DIRECTORY" = "snapshot" ]; then
      TRIMMED_DIRECTORY="SNAPSHOT"
    fi
    SELECTED_FIXED=$(echo "$FIXED" | sed "s#>${TRIMMED_DIRECTORY}</option># selected='selected'>${TRIMMED_DIRECTORY}</option>#")
    echo "[❗ PATCH] $directory with $VERSION_COUNT options"
    sed -i '' "s#.*$PATTERN.*#$SELECTED_FIXED#" "${directory}guide/index.html"
    PATCHED="$PATCHED
- $TRIMMED_DIRECTORY"
  fi
done

# Check out a branch and commit the changes
git co -b fix-doc-versions
git commit -a -m "Fix version select options in gh-pages

For versions:
$(printf '%s' "$PATCHED")"

# Push the branch, and inform the user how to raise the PR
git push -u origin fix-doc-versions

echo "Open

    https://github.com/micronaut-projects/$PROJECT/compare/gh-pages...fix-doc-versions?expand=1

to raise PR for $PROJECT"
```

This has only been tested on OS X, but running it (here for Micronaut-crac) it will:

1. Check out gh-pages into `/tmp/micronaut-crac-docs`
2. Find the correct versions from the snapshot/guide/index.html
3. Search for versions containing only SNAPSHOT and LATEST
4. Patch them with the one from snapshot
5. Create a branch `fix-doc-versions` and push to the repo
6. Print out a URL to visit to raise a PR

This is the expected output:

```
./docs.sh micronaut-crac
Cloning into '/tmp/micronaut-crac-docs'...
remote: Enumerating objects: 1578, done.
remote: Counting objects: 100% (1578/1578), done.
remote: Compressing objects: 100% (528/528), done.
remote: Total 1578 (delta 1215), reused 1280 (delta 998), pack-reused 0
Receiving objects: 100% (1578/1578), 1.18 MiB | 7.04 MiB/s, done.
Resolving deltas: 100% (1215/1215), done.
[✅ SKIP] 1.0.0/ with 13 version options
[✅ SKIP] 1.0.1/ with 13 version options
[✅ SKIP] 1.0.x/ with 3 version options
[✅ SKIP] 1.1.0/ with 13 version options
[✅ SKIP] 1.1.1/ with 13 version options
[✅ SKIP] 1.1.2/ with 13 version options
[✅ SKIP] 1.1.x/ with 8 version options
[✅ SKIP] 1.2.0/ with 13 version options
[✅ SKIP] 1.2.1/ with 13 version options
[✅ SKIP] 1.2.2/ with 13 version options
[✅ SKIP] 1.2.3/ with 13 version options
[✅ SKIP] 1.2.x/ with 12 version options
[✅ SKIP] 2.0.0-M1/ with 10 version options
[❗ PATCH] 2.0.0-M2/ with 2 options
[❗ PATCH] 2.0.0-M3/ with 2 options
[❗ PATCH] 2.0.0-M4/ with 2 options
[❗ PATCH] 2.0.0-M5/ with 2 options
[❗ PATCH] 2.0.0-M6/ with 2 options
[❗ PATCH] 2.0.0-M7/ with 2 options
[✅ SKIP] 2.0.0/ with 13 version options
[✅ SKIP] 2.0.1/ with 13 version options
[❗ PATCH] 2.0.2/ with 2 options
[✅ SKIP] 2.0.3/ with 22 version options
[✅ SKIP] 2.0.x/ with 22 version options
[✅ SKIP] latest/ with 22 version options
[✅ SKIP] snapshot/ with 22 version options
Switched to a new branch 'fix-doc-versions'
[fix-doc-versions bed71a1] Fix version select options in gh-pages
 7 files changed, 7 insertions(+), 7 deletions(-)
Enumerating objects: 39, done.
Counting objects: 100% (39/39), done.
Delta compression using up to 10 threads
Compressing objects: 100% (23/23), done.
Writing objects: 100% (23/23), 4.12 KiB | 4.12 MiB/s, done.
Total 23 (delta 22), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (22/22), completed with 16 local objects.
remote:
remote: Create a pull request for 'fix-doc-versions' on GitHub by visiting:
remote:      https://github.com/micronaut-projects/micronaut-crac/pull/new/fix-doc-versions
remote:
remote: GitHub found 1 vulnerability on micronaut-projects/micronaut-crac's default branch (1 high). To find out more, visit:
remote:      https://github.com/micronaut-projects/micronaut-crac/security/dependabot/1
remote:
To https://github.com/micronaut-projects/micronaut-crac.git
 * [new branch]      fix-doc-versions -> fix-doc-versions
branch 'fix-doc-versions' set up to track 'origin/fix-doc-versions'.
Open

    https://github.com/micronaut-projects/micronaut-crac/compare/gh-pages...fix-doc-versions?expand=1

to raise PR for micronaut-crac
```