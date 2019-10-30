When creating a pull request, please make sure you include a description that describes what you are changing. Before submitting, please use the following checklist:

- [ ] All elements build properly
- [ ] All unit tests pass successfully
- [ ] You've bumped the version accordingly

Chameleon uses [Semantic Versioning](https://semver.org) in order to ensure that changes introduced are backwards compatible and that bug fixes and patches are applied consistently. When bumping the version in a package, please do so manually, and *not* using `lerna`. `lerna` does not support bumping the version in individual packages. As a general rule of thumb, you can use the following to determine how to bump the version:

Introducing a change that breaks an existing API or functionality - Major (1.0.0 => 2.0.0)
Introducing a change or functionality that is backwards compatible - Minor (1.0.0 => 1.1.0)
Editing existing functionality or fixing a bug - Patch (1.0.0 => 1.0.1)