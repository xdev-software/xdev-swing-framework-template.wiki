If you want to use this template do the following:

## Initialize Git
⚠️ Do not use the "Create a new repository"-Button of the GitHub UI. It will create a new repo with a unrelated history which will cause merge problems when syncing/updating with upstream.
1. Clone the template repository locally into a new (temporary) folder
2. Create a new (empty - with no content) GitHub repository
3. Change the origin of the cloned repo so that points to the newly created empty GitHub repo ([this](https://stackoverflow.com/questions/2432764/how-do-i-change-the-uri-url-for-a-remote-git-repository) might be helpful)
4. The newly created GitHub repo should now contain the contents of this template, you can remove the temporary fodler now

## Fill in the template
* Replace ``xdev-swing-framework-template`` with the repository name
* Check the Markdown files
* If there is an important note for the users, add it to the Readme. Examples when to do so (e.g. for Database Adapters):
  * If the adapter is only for read from the DB, but not write into it.
  * If the adapter jdbc-driver does not exist on maven and therefore, users have to manually download the jdbc-driver from somewhere else.

## Repository Settings
Some settings may require a public repository

### General
* Disable wikis (they are not used by us because the lack versioning and accessibility)
* Disable discussions (issues are sufficient)
* Disable projects (we have a "super"-project that already takes care of that - we don't need a separate project per repo)
* Enable "Automatically delete head branches" (so that there are no "dead"-PR branches)
* Enable "Limit how many branches and tags can be updated in a single push" (Up to 5)

### Collaborators and teams
* Add the ``XDEV Swing Framework``-Team with role ``Maintain``

### Branches
* Default branch: ``develop``
* Create and enable branch protection for
  * ``develop`` (Development-Branch)
  * ``master`` ("Current Release"-Branch)

### Actions - General
* Workflow permissions: "Read repository contents permission"
* Enable "Allow GitHub Actions to create and approve pull requests"

### Pages
* Source: ``Deploy from a branch``
* Branch: ``gh-pages`` Folder: ``/`` ``(root)``

### Code security and analysis
* Enable "Private vulnerability reporting"
* Enable "Dependabot alerts"
* Enable "Dependabot security updates"
* Enable "Secret scanning"

### Secrets and variables - Actions
#### Organization Secrets
<i>These need to be added by an organization administrator</i>
* Required for releasing to Maven Central
  * ``MAVEN_CENTRAL_TOKEN``
  * ``MAVEN_CENTRAL_USERNAME``
  * ``MAVEN_GPG_PASSPHRASE``
  * ``MAVEN_GPG_PRIVATE_KEY``
* Required for updates from the template
  * ``UPDATE_FROM_TEMPLATE_PAT`` - The PAT belongs to https://github.com/xdev-gh-bot

## Repository Details
Change the Repository Details/About
* Add a description
* Add a link (website) to the javadoc
* Add some Topics/Labels, e.g. ``xdev``, ``framework``, ``xapi``, ...
* Disable ``Packages`` (since we deploy directly to Maven Central)


## Keeping up to date with the template
Once in a week a GitHub action is executed that tries to sync the changes from the template.

If changes are found a PR is created.

Check the PR changes from time to time and merge them into the develop.