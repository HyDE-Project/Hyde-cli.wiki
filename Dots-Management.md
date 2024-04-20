
---

## Hyde-cli Usage Wiki

**Version**: v0.5.2-27

---

### Functions and Options:

- **[man]**
  - 💡 This function allows you to access the usage page for Hyde-cli.
  - ⌨️ `Hyde man`

- **[version]**
  - 💡 Use this option to display the current versionF of Hyde-cli installed on your system.
  - ⌨️ `Hyde version`

- **[systeminfo]**
  - 💡 Get an overview of the system information, such as hardware specifications and operating system details.
  - ⌨️ `Hyde systeminfo`

- **[branch]**
  - 💡 Set your preferred Hyde branch for development or experimentation purposes.
  - ⌨️ `Hyde branch`

- **[update]**
  - 💡 Keep your Hyde installation up-to-date by pulling the latest updates from the Hyde repository.
  - ⌨️ `Hyde update`

- **[upgrade]**
  - 💡 Upgrade dots from the repository to ensure you have the latest configurations.
  - ⌨️ `Hyde upgrade`

- **[restore]**
  - 💡 Restore previous configurations or settings.
    - [Config]: Restore Dots from the default '/home/user/GitHub/HyDE/Configs'.
    - [Clone]: Restore Dots from a Clone Repository.
    - [BackUp]: Restore Dots from a previous Backup. (Note: Files might not be complete)
    - [Link]: Link a Clone Directory. Useful for changing your CloneDir.
  - ⌨️ `Hyde restore [Config/Clone/BackUp/Link]`

- **[backup]**
  - 💡 Manage backups of your current configuration.
    - [all]: Backup the current configuration.
    - [revert]: Revert to a Previous Backup.
    - [list]: List available backups.
    - [clean]: Clear storage by deleting old backups.
  - ⌨️ `Hyde backup [all/revert/list/clean]`

- **[cache]**
  - 💡 Manage Hyde's Cache to ensure smooth functioning.
    - [reload]: Reload Wallpaper Cache.
    - [rebuild]: Force rebuild cache.
  - ⌨️ `Hyde cache [reload/rebuild]`

- **[theme]**
  - 💡 Customize themes for your environment.
    - [set]: Set Theme.
    - [next]: Next Theme.
    - [prev]: Previous Theme.
    - [select]: Theme Selector.
    - [patch]: Patch A Theme from different repository.
  - ⌨️ `Hyde theme [set/next/prev/select/patch]`

---
