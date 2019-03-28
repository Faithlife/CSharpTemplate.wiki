# Faithlife.Build C# Template Project

Follow these steps to create a new project/repo based on the `faithlife-build` template. It is assumed that the project name has one or more periods, e.g., `Faithlife.Xyz`, and the repo name does not, e.g., `FaithlifeXyz`. In the instructions below, replace these terms with your project's/repo's name as appropriate.

## Clone the template

```
# clone the template repo
git clone https://github.com/Faithlife/CSharpTemplate.git FaithlifeXyz -b faithlife-build

# remove the template repository as the origin (a new origin will be added later)
cd FaithlifeXyz
git remote rm origin
git checkout -b master
git branch -D faithlife-build
```

## Modify the code

```
# install findreplacecode if necessary
dotnet tool install Faithlife.FindReplaceCode.Tool --global

findreplacecode . ProjectName Faithlife.Xyz RepoName FaithlifeXyz
git add -A
git commit -m "Globally replace template placeholder strings."
```

## Create a repository

1. Create a new repository at https://github.com/Faithlife. (Don't initialize with a README.)
2. In Settings > Collaborators & Teams:
   1. Add team **Coders** with **Admin** permission.
   2. Add collaborator **faithlifebuildbot** with **Write** permission.

## Push the code

```
# add the origin; the exact URL to use is at the GitHub repo main page
git remote add origin https://github.com/Faithlife/[RepoName].git
git push -u origin master
```

## Set up CI build

1. Go to https://ci.appveyor.com/projects.
2. Make sure **Faithlife** is the account at the top-left.
3. Click **New Project**.
4. Find FaithlifeXyz in the list and click the **Add** button that appears on the far right on hover.
5. Click **New Build** to confirm that the build works.

## Change GitHub settings

1. In Settings > Options:
   1. Disable **Wiki** and **Projects**.
   2. Set **GitHub Pages** to `master branch /docs folder`.
2. In Settings > Branches:
   1. Click **Add rule**.
   2. Type `master` as the branch name pattern and click **Create**.
3. On the main repository page, click Edit:
   1. Provide a reasonable description.
   2. Use `https://faithlife.github.io/FaithlifeXyz/` as the website.

## NuGet Package Description

Open `Faithlife.Xyz.csproj` and change `<Description>` to something more reasonable.
