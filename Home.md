<!-- markdownlint-disable MD001 -->
<!-- markdownlint-disable MD041 -->

_always under construction_ :construction:

This page is intended to outline some supplemental information related to the TrueNAS Core Community Plugin

---


:information_source: **A simple console menu is provided to help with *basic tasks***

- This can be used to upgrade zwavejs2mqtt at any time, without running a Plugin UPDATE

[console_menu]: https://raw.githubusercontent.com/wiki/tprelog/iocage-zwavejs2mqtt/img/v1_zj2m_console_menu.png
[[[img/v1_zj2m_console_menu.png]]][console_menu]

### Config Directory

`zwavejs2mqtt_store_dir` - The absolute path to the directory where all files will be stored. The default is `/usr/local/etc/zwavejs2mqtt` - After installing the plugin, this directory will be empty! If you plan to use an external dataset (strongly encouraged) I suggest you add your mount point _before_ configuring your Z-Wave device for the first time. By adding your mount point _first_, files will be stored externally from the start, avoiding the need to copy any pre-existing configuration from inside the jail!

### App Directory

`zwavejs2mqtt_app_dir` - The absolute path to the directory where zwavejs2mqtt is installed. The default is `/usr/local/share/zwavejs2mqtt` - This directory is completely removed during an upgrade. _Do not put `zwavejs2mqtt_store_dir` inside of `zwavejs2mqtt_app_dir` or it will be deleted._

