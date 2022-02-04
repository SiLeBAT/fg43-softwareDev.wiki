This document lists some best practices for maintaining npm-packages.

Tested with npm v8

# Contents

* [DO NOT](#do-not)
* [Manage packages](#manage-packages)
  * [Install packages](#install-packages-from-current-branch)
  * [Update a package](#update-a-package)
  * [Remove a package](#remove-a-package)
  * [Downgrade a package](#downgrade-a-package)
  * [Install a new package](#install-a-new-package)
  * [Update sub-dependencies](#update-sub-dependencies)
* [Solve proplems](#solve-problems)
  * [Conflicting peer dependencies](#conflicting-peer-dependencies)
  * [Fix package-lock](#fix-package-lock)
  * [Recreate package-lock](#recreate-package-lock)
  * [List installed packages and problems](#list-installed-packages-and-show-problems)
  * [Scan for security issues](#scan-for-security-issues)
  * [Restart VSCode](#restart-visual-studio-code)
* [How to decide to add a new library](#how-to-decide-to-add-a-new-library)
  * [Reasons to use a library](#reasons-to-use-a-library)
  * [Reasons to not use a library](#reasons-to-not-use-a-library)
  * [Things you should check](#things-you-should-check-before-adding-a-new-library)
* [Semantic version hints](#semantic-version-hints)


# **DO NOT**

* **Carelessly use `npm update`.** This will update _package-lock.json_ but not _package.json_.
* **Delete _package-lock.json_ and _node\_modules_ and run `npm install`.** This will update _package-lock.json_ but not _package.json_. See also [Recreate _package-lock.json_](#recreate-package-lock).
* **Carelessly add new libraries.** Instead go through [How to decide to use a new library](#how-to-decide-to-use-a-new-library).
* **Update libraries without checking their changelogs.**
* **Rely on a vendor's commitment to not introduce breaking changes.** So always test after an update.

# Manage packages

It is recommend to use the _Visual Studio Code_ plugin **_Version Lens_** to help with keeping track of package versions.

Steps you should follow every time you **change any packages**:

* **Before** changing packages:
  * **Run `npm ci`**
* **During** changing packages:
  * Ensure that **_package.json_ is sync with _package-lock.json_**.
  * Ensure that **_node\_modules_ is sync with _package-lock.json_**.
  * So **only use the recommended workflows** described in this document.
* **After** changing packages:
  * **Consider checking diffs** of _package.json_ and _package-lock.json_ for reasonability.
  * **Consider using `npm list <package>`** to check if the right versions are installed.
  * **Commit _package.json_ AND _package-lock.json_**

## Install packages from current branch

_package-lock.json_ => *_node\_modules_

Reset your local _node\_modules_ to exactly the versions as defined in _package-lock.json_.

* **After each pull ...**
* **... and before changing any packages:**
* **Run `npm ci`.** This will not change _package-lock.json_ nor _package.json_.

## Update a package

_package.json_ => _node\_modules_ => _package-lock.json_

Update _package-lock.json_ and _node\_modules_ to exactly the versions as defined in _package.json_.

* **READ THE CHANGELOG.** The update might introduce breaking changes.

### Update to a latest satisfied version by semantic versioning

* **Run `npm ci`**
* **Set version in _package.json_**
* **Ensure it is the latest satisfied version** by semantic versioning.
  * You can use _Version Lens_ to see that the package is tagged "satisfies latest".
  * Or use `npm outdated <package>` to see if the new version is the same as the "Wanted" version.
* **Save _package.json_**
* **Run `npm install`.** This also updates the dependency tree in _package-lock.json_.
* **Run `npm list <package>`** to check if the right version was installed.

### Update package to a specific version

* **Run `npm ci`**
* **Run `npm install <package>@<version>`.**
* **Restore semantic version hint in _package.json_**

## Remove a package

* **Run `npm ci`**
* **Remove package from _package.json_**
* **Save _package.json_**
* **Run `npm install`.** This also updates the dependency tree in _package-lock.json_.

## Downgrade a package

* **Run `npm ci`**
* **Run `npm install <package>@<version>`.** This will also reset the semantic version hint for the package.
* **Restore semantic version hint in _package.json_**
* **DO NOT**
  * Change version manually in _package.json_.
  * Run `npm install`. This will install the max version allowed by semantic versioning and make _package.json_ out of sync to _package-lock.json_.

## Install a new package

* **Do you really need an additional library?** See: [How to decide to add a new library](#how-to-decide-to-add-a-new-library)
* **Run `npm ci`**
* **Run `npm install <package>@<version> --save-prod|save-dev`**
* **Set semantic version hint in _package.json_.** See: [Semantic version hints](#semantic-version-hints)

## Update sub-dependencies

This should not be necessary when you only use stable libraries and update them regularly.

Update all sub-dependencies:

* **[Recreate the _package-lock.json_](#recreate-package-lock)**

Update all occurrences of a sub-dependency:

* **Run `npm update <sub-package>`**

Update all sub-dependencies of a package:

* **[Remove the package](#remove-a-package)**
* **[Reinstall the package](#install-a-new-package)**, with the same version.
* **Restore the semantic version hint**

# Solve problems

## Conflicting peer dependencies

It might be necessary to install packages with conflicting peer dependencies.

**Use with care**: This will ignore all dependency errors during install.

* **Use `npm install --force`**. 

## Fix package-lock

_package.json_ => _node\_modules_ => *_package-lock.json_

Rewrite _package-lock.json_ to the versions installed in your _node\_modules_.

**Use with care**: Ensure your _node\_modules_ versions are not newer than the versions in _package.json_. It will not be updated accordingly.

* **Try run `npm ci`**
* **Delete _package-lock.json_**
* **Run `npm install`**

## Recreate package-lock

_package.json_ => *_node\_modules_ => *_package-lock.json_

Recreate your dependency tree. This might be useful after a major update to optimize the tree.

**Use with care**: Ensure all package definitions in _package.json_ are up-to-date to the latest version as defined by the semantic version hints. Because this will update all your packages but will not change your _package.json_ accordingly.

* **Delete _package-lock.json_**
* **Delete _node\_modules_**
* **Run `npm install`**

Also useful:

* `npm dedupe` to optimize the package tree.

## List installed packages and show problems

This will list the dependencies as installed in your **_node\_modules_** folder. This will also scan for any problems in the dependency tree.

* Whole tree:  
**Run `npm list --all`**
* Direct dependencies:  
**Run `npm list`**
* Specific package:  
**Run `npm list <package>`**

Also useful:

* `npm list --dev`
* `npm list --prod`
* `npm explain <package>` for detailed information why a package is used.
* `npm outdated` to compare installed versions to newest versions available.

## Scan for security issues

* **Run `npm audit`.**
* **Run `npm explain <package>`** to see which direct dependency is the cause of a security vulnerability.

Also useful:

* `npm audit --production`

## Restart Visual Studio Code

After updating some packages, especially ts-types (@types) packages, it might be necessary to restart VSCode. This is because some language features depend on the installed packages. These are only scanned during the start of VSCode.

# How to decide to add a new library

Each new library will add to the workload of maintaining your packages. It will also introduce a new possible source of bugs and security issues. So make a sound decision if you really need a new library. Overall you should **use as few libraries as possible**.

## Reasons to use a library

* The library is essential for the app. E.g. framework libraries like _Angular_ or _Material-UI_.
* The library adds a feature that is tideous to implement yourself. E.g. security specific features or complex algorithms.
* The library is useful, well supported and established in the community. E.g. tools like _lodash_ or _rxjs_.

## Reasons to not use a library

* You can implement the feature yourself in a reasonable amount of time.
* The library only adds syntactic sugar.
* The library is in a pre-release state, deprecated or not well supported.
* You only want to use a minor feature of an extensive library.

## Things you should check before adding a new library

If one check fails, you should perhaps look for another library.

* Check the home page if the library is not **deprecated**.
* The major **version** should be `>= 1`. The library should have some minor releases and fix releases. Good versions: `3.6.8` or `1.10.2`. Bad versions: `0.1.0` or `2.0.0`.
* The **license** should be apply to your apps license.
* On _npmjs.com_ the **last publish date** should be within one year.
* On _npmjs.com_ the **dependencies** should not be to high.
* On _npmjs.com_ the **dependents** should be high enough.
* The library should be **used by** at least by a 1000 people. (E.g. check the counter on _GitHub_)
* The vendor should maintain a detailed **change log** and at best should also use **semantic versioning**.
* The library should have a clean **release cycle**. (E.g. check the release tags)
* Additionally you can e.g. check the "Insights" on _GitHub_ to check if the **ticket flow** is good.
* It should be clear who the **maintainers** of the library are and if they can be trusted.

# Semantic version hints

Correct semantic version hints are essential for quickly updating your packages.

**Be careful:** Some npm commands will reset the semantic version hints to the default.

Check the package documentation and changelog for a statement that the vendor follows the semantic version policy: <https://semver.org/>.

* **Vendor follows semantic versioning policy:** Use `^1.2.3` (**minor**).
* **Otherwise:** Check present library's releases:
  * **More than one major release:** Use `~2.3.4` (**patch**).
  * **One major release:** Use `1.2.3` (**fixed**).
  * **Pre-release:** Use `0.1.2` (**fixed**).
  * **Only major releases:** Use `3.0.0` (**fixed**).
* **Typescript type packages "@type":** Use: `1.2.3` (**fixed**). Version should be the same as the version of the corresponding javascript package.
