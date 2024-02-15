!IMPORTANT! Please read: https://nvie.com/posts/a-successful-git-branching-model/ - especially the section 'Release branches' and 'Hotfix branches', as this workflow is based on the information provided in the article.

This is an examplary workflow for the mibi-portal.

The steps in this workflow have to be applied to each of the following repositories (they are referred as `REPO` from now on):
* `mibi-portal-client`
* `mibi-portal-server`
* `master-data`
* `environmental-configs`
* `pipelines`

# Release

# Release candidate preparation for each `REPO`

1. Decide a commit on `develop` is a release candidate.
2. Based on the current version number & feature set, determine the new version number (see Semantic Versioning: https://semver.org/). The ZenHub Release Report can aid in identifying features currently found in the `REPO` snapshot.
3. Create a release branch from `develop` where `${version_number}` is the actual new version number e.g. 1.2):

````
    >git checkout -b release-${version_number} develop
    >git push --set-upstream origin release-${version_number}
````

4. On the `release` branch, update the version using `npm version` with the `--no-git-tag-version` flag set (see https://docs.npmjs.com/cli/version - exact command depends on release type (i.e. patch, minor or major)

`````
>npm --no-git-tag-version version [major|minor|patch]
`````

5. Commit the version bump:

````
  >git add .
  >git commit -a -m "Bumped version number to v${version_number}"
  >git push
`````

6. In ZenHub -> Reports -> Release Reports: rename the `REPO`-snapshot releases to `REPO`-rc-${version-number}.  Create new `REPO`-snapshot releases.
7. Deploy release branch on the nolar host using the parameterized `mibi-portal` jenkins job (change the default branches to the appropriate versions)

# Release candidate testing
1. Do regression tests & fix bugs
2. DO NOT add new features
3. Update the FAQ, if necessary

# Release candidate deployment for each `REPO`

1. When the state of the release candidate is ready to become a real release (bugs fixed & testing gave the OK), merge into master (ADV Portal) or masteravv (AVV Portal):
````
  >git checkout master OR masteravv
  >git pull
  >git merge --no-ff release-${version_number}
  >git push
  >git tag -a v${version_number}
  >git push origin v${version_number}
````
2. Build & deploy release branch on PROD server using the parameterized `mibi-portal` jenkins job. (see [Deployment](https://github.com/SiLeBAT/mibi-portal-resources/wiki/Deployment-of-Mibi-Portal))

# Release candidate post-deployment for each `REPO`

1. Merge release branch back into develop, fix merge conflicts if necessary:

````
  >git checkout develop
  >git merge --no-ff release-${version_number}
  >git push
````

2. Delete the release branch (optional):

````
  >git branch -d release-${version_number}
````

3. In ZenHub -> Reports -> Release Reports: rename the `REPO`-rc-${version-number} releases to `REPO`-${version-number}. 

4. Update the Release configuration table in the 'Release configuration' wiki.

5. In the Parse Dashboard of the new production download all class schemas and save them in the master-data repo under src/parse/schema/release-${version_number}

# Hotfix

# Hotfix branch preparation for each `REPO`

1. Decide the hotfix features to implement, usually a critical bug fix or library updates.
2. Based on the current version number, determine the new version number (see Semantic Versioning: https://semver.org/).
3. Create a hotfix branch from `master` (ADV Portal) or `masteravv` (AVV Portal) where `${version_number}` is the actual new version number e.g. 1.2.0):

````
    >git checkout -b hotfix-${version_number} master OR masteravv
````

4. Implement hotfix features in one or more separate commits.

````
    >git add .
    >git commit
    >git push --set-upstream origin hotfix-${version_number}
````

5. On the `hotfix` branch, update the version using `npm version` with the `--no-git-tag-version` flag set (see https://docs.npmjs.com/cli/version - exact command depends on hotfix type (i.e. patch or minor)

````
>npm --no-git-tag-version version [major|minor|patch]
````

5. Commit the version bump:

````
  >git add .
  >git commit -a -m "Bumped version number to v${version_number}"
  >git push
`````

6. In ZenHub -> Reports -> Release Reports: rename the `REPO`-snapshot releases to `REPO`-rc-${version-number}.  Create new `REPO`-snapshot releases.
7. Deploy hotfix branch on the nolar host using the parameterized `mibi-portal` jenkins job (change the default branches to the appropriate versions)

# Hotfix candidate testing

1. Do regression tests & fix bugs
2. DO NOT add new features
3. Update the FAQ, if necessary

# Hotfix candidate deployment for each `REPO`

1. When the state of the hotfix candidate is ready to become a real hotfix (bugs fixed & testing gave the OK), merge into master (ADV Portal) or masteravv (AVV Portal):

````
  >git checkout master OR masteravv
  >git pull
  >git merge --no-ff hotfix-${version_number}
  >git push
  >git tag -a v${version_number}
  >git push origin v${version_number}
````

2. Build & deploy hotfix branch on PROD server using the parameterized `mibi-portal` jenkins job. (see [Deployment](https://github.com/SiLeBAT/mibi-portal-resources/wiki/Deployment-of-Mibi-Portal))

# Hotfix candidate post-deployment for each `REPO`

1. Merge hotfix branch back into develop, fix merge conflicts if necessary:

````
  >git checkout develop
  >git merge --no-ff hotfix-${version_number}
  >git push
````

2. Delete the hotfix branch (optional):

````
  >git branch -d hotfix-${version_number}
````

3. In ZenHub -> Reports -> Release Reports: rename the `REPO`-rc-${version-number} releases to `REPO`-${version-number}. 

4. Update the Release configuration table in the 'Release configuration' wiki.

5. In the Parse Dashboard of the new production download all class schemas and save them in the master-data repo under src/parse/schema/release-${version_number}
