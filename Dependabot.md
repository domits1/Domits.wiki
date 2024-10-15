## Dependabot

Dependabot shows older versions of npm packages that are vulnerable.\
When an version is to old Dependabot will suggest an change to an version where the npm package vulnerability is patched.

### Dependabot-config

```
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
    target-branch: "Acceptance"
```

Version = This shows the version of the Dependabot.\
npm = package system set to npm packages.\
interval = interval of the dependabot scan for alerts.\
target-branch = branch where changes are merged to.