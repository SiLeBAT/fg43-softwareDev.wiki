This document suggests a maintenance cycle for updating npm dependencies. By implementing this cycle you keep your app stable for future releases.

Tested with npm v8

# Contents

* [Prerequisites](#prerequisites)
* [Preparation](#preparation)
* [Maintenance cycle](#maintenance-cycle)
  * [Minor updates](#minor-updates)
  * [Major update](#major-update)
* [Release cycle](#release-cycle)

# Prerequisites

* Make yourself comfortable with **[How to manage npm packages](How-to-manage-npm-packages)** guide.
* **For VSCode install *Version Lens* extension.** This makes updating your packages a lot easier.
* **Create a _package.html_** for each repository ([Template](https://github.com/SiLeBAT/fg43-softwareDev/tree/master/npm-package-maintenance-cycle/package.html)). This is your package maintenance sheet. It shows you how stable your app is and which packages need maintenance.
* **Set app name and date in _package.html_.**
* **Make yourself comfortable with the maintenance sheet.** It is a simple html file with two tables for prod and dev dependencies. Each row in a table represents one package. Only your direct dependencies, as listed in the _package.json_, are represented here. This sheet should be modified every time you update, remove or add a package to your app. The rows are color coded to keep an overview of your apps stability. The sheet will be mainly used as an overview of what to do next to keep your app stable.

# Preparation

_Estimated workload: A day_

To implement the maintenance workflow to an existing project the following steps should be applied.

* **Pull** the latest version of your project to your local machine.
* **Run `npm ci`.** This will reset your local dependencies to the ones specified in _package-lock.json_.
* **Check warnings in `npm ci` log.** These gives you a list of problematic packages.
* **Run `npm outdated`.** This gives you a list of packages that should be updated.
* **Remove unused packages.** You can search for each package name in your code to see if it is imported anywhere. Peer dependencies can also be safely removed from your _package.json_.
  * **Remove package from _package.json_** and save.
  * **Run `npm install`**
* **Update version numbers in _package.json_**
  * **Run `npm list`**. This will list the installed packages and their versions.
  * **Adapt the versions in your _package.json_** to the ones listed in the step above.
* **Add each package to _package.html_** with all information required (see descriptions in _package.html_).
* **Set semantic version hints in _package.json_** as defined in _package.html_. See also: *[How to manage npm packages](How-to-manage-npm-packages#semantic-version-hints)* wiki.
* **Run `npm install` and check if _package-lock.json_ stays unchanged.**
* You might to want to recreate your package tree now:
  * **Delete _package-lock.json_**
  * **Delete _node_modules_ folder**
  * **Run `npm install`**
* **Commit**

# Maintenance cycle

_Estimated workload: Half a day_

This should be done at the last day of each sprint. You should spent at least half of that day.

## Minor updates

This is for keeping your package's minor or patch versions up to date.

* **Run `npm ci`**
* **Open _package.json_** in _VSCode_ with _Version Lens_ activated.
* **For each package:**
  * **Update minor/patch version:** If the _Version Lens_ info above a package shows "satisfies" with a small arrow up or shows "satisfies latest", update to the recommended version (by clicking).
  * **Checking the changelog** of a package with a minor update might be useful.
* **Save _package.json_**
* **Run `npm install`.** This will install the new versions and update the _package-lock.json_ accordingly.
* **Update _package.html_** if necessary:
  * Check the log of **`npm ci`**
  * Check the log of **`npm outdated`**
  * Check the log of **`npm audit`**
  * **Update date** in the header of _package.html_
* **Commit _package.json_, _package-lock.json_ and _package.html_.** The commit message should state: "Updated dependencies" with no ticket reference or comment.

If the update breaks the app you will see it during your daily development work. So no explicit testing is necessary. So we rely on the vendors and our carefully set semantic version hints that updating will not introduce a breaking change or bug.

## Major update

Update at least **one unstable package** at max **one major version** beginning with the most critical one. The changes should be referenced in a ticket with no estimation points. The ticket can be written beforehand or during the update.

Note: The following steps are also applicable if you update a package outside this cycle, e.g. through a normal ticket.

* **Run `npm ci`**
* **Either:**
  * **Manually update version number in _package.json_**
  * **Ensure new version satisfies latest one allowed by semantic versioning**
  * **Run `npm install`**
* **Or:**
  * **Run `npm install <package>@<version>`**
  * **Restore semantic versioning hint** in _package.json_
* **Check carefully the changelog** for breaking changes.
* **Adapt code** to fix any breaking changes.
* **Test** by running all applicable tests and manually testing the app.
* **Update _package.html_**. Your picked package might still be unstable. That is not a problem as long as it is documented.
* **Commit.** The commit message should state: "Updated foo to vX.Y.Z". Comment on any relevant code changes.

If there is enough time multiple packages can be updated. But keep to one commit per package and major version.

If an update takes more time than planed: Interrupt the process and create a separate ticket to be groomed and integrated into the normal ticket flow.

# Release cycle

If you keep to the maintenance cycle, no special actions are to be taken before a release.

**DO NOT update all of the libraries to the newest version before a release.** There is a high possible that these would introduce new bugs.
Also try to handle any major updates some weeks before the release, so that you have time to track any bugs introduced by these updates.
