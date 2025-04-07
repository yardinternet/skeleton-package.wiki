Complete all the steps below when creating a new package (from this package) in the Yardinternet organization:

- [ ] Settings -> General -> Pull Requests -> uncheck Allow merge commits
- [ ] Settings -> General -> Pull Requests -> Automatically delete head branches 
- [ ] Settings -> Collaborators and teams -> Manage access -> add WordPress team with Role: admin
- [ ] Settings -> Rules -> Rulesets -> Import branch protection rules from [skeleton package](https://github.com/yardinternet/skeleton-package/settings/rules)
- [ ] Settings -> Advanced Security -> Code Security -> Enable Dependency graph (if not enabled)
- [ ] Settings -> Advanced Security -> Code Security -> Dependabot -> Enable Dependabot security updates
- [ ] In the [organization Settings](https://github.com/organizations/yardinternet/settings/security_analysis) -> Advanced Security -> Global settings -> Grant Dependabot access to private repositories -> add your package repository to the list
  