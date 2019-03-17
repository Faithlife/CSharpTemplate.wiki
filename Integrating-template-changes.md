# Integrating the latest template changes

Because all repos are cloned from this one, they share a common history and `git merge` can be used to integrate new changes to the template.

## Add the remote

In the `FaithlifeXyz` working copy, execute these commands to add the template origin:

```
git remote add template https://github.com/Faithlife/CSharpTemplate.git
```

## Merge in latest changes

```
git fetch template
git merge --no-commit template/template
```

Resolve any merge conflicts, run the test suite, etc. If everything passes, commit the changes:

```
git commit -m "Merge updated template from CSharpTemplate."
```
