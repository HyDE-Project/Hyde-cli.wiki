```
Usage: Hyprdots [Function] [options]

  [man]                * Show Manual
  [version]            * Hyprdots Version
  [update]             * Pull Updates From Hyprdots Repository
  [upgrade]            * Upgrades from the repository
  [restore]            * Restore Hyprdots configs
                          [defaults]       Restore to Default Dots of Hyprdots
                          [Clone]          Restores Dots from a Clone Repository
                          [BackUp]         Restores Dots to a previous state.
                          [config]         Use the control list to Manage Dots : '~/.config/hyprdots-ctl/manage_cfg.lst'
                          [link]           Links a Clone Directory. Useful if you want to change your CloneDir
  [backup]             * Handles Your Back ups.
                          [all]            Backs up the current configuration.
                          [revert]         Revert to a Previous Backup run by 'Hyprdots backup all'.
                          [list]           List the backup
                          [clean]          Clear some Storage by Deleting old backups. 
  [sync]               * Apply your Prefered Configuration defined at ~/.config/hyprdots-ctl/hyprdots.conf
                          [waybar_ctl]     Restore User waybar control file
                          [theme_patch]    Restore Patched custom themes
                          [Code]           Restore $USER Vscode config file
                          [kitty]          Restore $USER kitty.conf file
                          [kdeglobals]    
  [theme]              * Theme Related Actions
                          [set]            Set Theme
                          [next]           Next Theme
                          [prev]           Previous Theme
                          [select]         Theme Selector
                          [patch]          Patch A Theme from different repository.
  [wallpaper]          * Wallpaper related Actions
                          [set]            Set /Path/to/Wallpapers as new Wallpaper Directory
                          [next]           Next Wallppaer
                          [prev]           Previous Wallpaper
                          [select]         Wallpaper Selector
                          [path]           Current Theme will follow /path/to/wallpaper/* as its wallpaper directory 
                          [variety]        EXPERIMENTAL! Use variety package to manage wallpapers.
  [sddm]               * Sddm Things
                          [set]            Set active Wallpaper to Sddm Lockscreen
  [wallbash]           * Toggle to use wallpaper color as theme color.
                          [toggle]         Toggle Wall bash On/Off
                          [term]           Toogle Terminal colors into some presets 
                          [kitty]          Toogle wallbash for 'kitty'
                          [waybar]         Toogle wallbash for 'waybar'
                          [spotify]        Toogle wallbash for 'spotify'
  [waybar]             * Waybar related Things
                          [control]        Edit waybar Control File.
  [code]               * Modify Vscode Extensionscode
                          [select]         Selector for default Theme presets
  [cache]              * Cache
                          [reload]         Reload Wallpaper Cache.
                          [rebuild]        Force rebuild cache
  [power]              * Power Options
                          [reset]          Reset Changes.
                          [save]           Save Power by disabling features
                          [unset]          Unset specific changes
                          [game]           Toggle Game mode
  [show]               * Some Hypr GUI you might want to use.
                          [monitors]       Manages Monitors using nwg-displays
                          [binds]          Show Keybindings Hints
                          [emoji]          Show Emojis
                          [pastebin]       Show pastebin 
                          [screencap]      Experimental! Rofi will conflict. Will use yad in the future
  [run]                * Executables
                          [events]         Watches hyprland events and executes actions
                          [screencap]      Screenshot and Screenrecord Tool
  [inject]             * Some of Scripts you might want to use.
                          [chaotic]        install Chaotic AUR 
  [reload]             * Just Reload
```
