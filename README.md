# scripts-for-Android
This repository contains my scripts for Android maintenance 


These are the scripts mentioned in my HowTos for Android which, are available here:

http://bnsmb.de/My_HowTos_for_Android.html

Most of the HowTos can also be found on XDA.

The list of my HowTos in the XDA Forums can be found using these searches:

[https://xdaforums.com/f/asus-zenfone-8.12291/?prefix_id=37&starter_id=8498037](https://xdaforums.com/f/asus-zenfone-8.12291/?prefix_id=37&starter_id=8498037)

[https://xdaforums.com/search/71436794/?q=%5BGUIDE%5D&t=post&c[title_only]=1&c[users]=bnsmb&o=relevance](https://xdaforums.com/search/71436794/?q=%5BGUIDE%5D&t=post&c[title_only]=1&c[users]=bnsmb&o=relevance)

A Magisk Module with the scripts is available in my repository with Magisk Modules:

https://github.com/bnsmb/magisk-modules

# Scripts

As of **24.12.2026** this repository contains these scripts:

| Script | OS | needs root access? | Version | Description | Documentation |
|---|---|---|---|---|---|
| `0001logcatboot` | Android (Magisk) | yes | | This script can be used as **service.d** script in [Magisk](https://github.com/topjohnwu/Magisk) to store the logcat messages since the reboot into a file | |
| `add_certificate_to_otacerts.sh` | Android | yes | 28.11.2026 v1.2.0 | Add the certificate from a ZIP file with an OS image to the **otacerts.zip** file in Android | [How to update to a different CustomROM without loosing data](https://bnsmb.de/My_HowTos_for_Android.html#How_to_update_to_a_different_CustomROM_without_loosing_data) |
| `android_explorer.sh` | Android | no | 0.0.4 | This script collects config file and logs from Android for trouble shooting | |
| `change_os_build_date.sh` | Android | yes | 28.11.2026 v1.3.0 | Modify the properties for the build time of the running OS | [How to Install an OS image file with an older timestamp](https://bnsmb.de/My_HowTos_for_Android.html#How_to_Install_an_OS_image_file_with_an_older_timestamp) |
| `create_overlay_mount.sh` | Android | yes | v2.0.0 | Maintain overlay mounts for the read-only filesystems in Android | [How to use overlay mounts in Android to make /system writable](https://bnsmb.de/My_HowTos_for_Android.html#How_to_use_overlay_mounts_in_Android_to_make_system_writable) |
| `enable_wifi.sh` | Android | no | 20.11.2022 | enable WiFi without user interventions | [How to change files in Android XML Binary format](https://bnsmb.de/My_HowTos_for_Android.html#How_to_change_files_in_Android_XML_format) |
| `enable_wireless_adb.sh` | Android | no | 18.11.2026 2.1.0 | Enable adb via WiFi | [How to enable adb via WiFi with a fixed TCP port](https://bnsmb.de/My_HowTos_for_Android.html#How_to_enable_adb_via_WiFi_with_a_fixed_TCP_port) |
| `install_apk.sh` | Android, Linux | no | 02.02.2025 2.2.0 | Install an apk file | [How to install packages (apk files) for Android via script](https://bnsmb.de/My_HowTos_for_Android.html#How_to_install_packages_apk_files_for) |
| `install_mm.sh` | Android, Linux | yes | 18.11.2026 v1.3.0 | Install a Magisk module | [Some hints for creating Magisk Modules](https://bnsmb.de/My_HowTos_for_Android.html#Some_hints_for_creating_Magisk_Modules), [How to install Magisk modules via a script](https://bnsmb.de/My_HowTos_for_Android.html#How_to_install_Magisk_modules_via_a_script) |
| `list_bind_mounts.sh` | Android | yes | 14.07.2025 v1.3.0 | List the active bind mounts | [How to list bind mounts](https://bnsmb.de/My_HowTos_for_Android.html#How_to_list_bind_mounts) |
| `list_logical_device_backends.sh` | Android | yes | 18.11.2026 1.2.0 | List the backends for the configured logical devices | [How to create logical devices using the device mapper from Android](https://bnsmb.de/My_HowTos_for_Android.html#How_to_create_logical_devices_using_the_device_mapper_from_Android) |
| `list_logical_device_usage.sh` | Android | yes | 18.11.2026 1.1.0 | List the logical devices in the super partition | [How to create logical devices using the device mapper from Android](https://bnsmb.de/My_HowTos_for_Android.html#How_to_create_logical_devices_using_the_device_mapper_from_Android) |
| `list_magisk_root_permissions.sh` | Android (Magisk) | yes | | List the packages with enabled root access in Magisk | |
| `list_magisk_settings.sh` | Android (Magisk) | yes | | List the settings in the Magisk database | |
| `lmm` | Android (Magisk) | | 18.11.2026 v4.1.0 | Maintain the installed Magisk Modules | [How to list all installed modules in adb session](https://bnsmb.de/My_HowTos_for_Android.html#How_to_list_all_installed_modules_in_adb_session) |
| `myfile` | Android | no | 05.12.2026 1.0.1 | Wrapper for file | |
| `myldd` | Android | no | 05.12.2026 2.2.2 | Wrapper for ldd | [How to list the libraries needed by a binary](https://bnsmb.de/My_HowTos_for_Android.html#How_to_list_the_libraries_needed_by_a_binary) |
| `rcbm.sh` / `recreate_bind_mounts.sh` | Android (Magisk) | yes | 18.11.2026 1.1.0 | recreate the bind mount for a file provided by a Magisk module | [How to recreate bind mounts for files in Magisk Module](https://bnsmb.de/My_HowTos_for_Android.html#How_to_recreate_bind_mounts_for_files_in_Magisk_Module) |
| `remount_dynamic_partitions.sh` | Android | yes | 16.05.2026 1.2.0 | mount or remount the dynamic partitions in the super partition | [How to create logical devices using the device mapper from Android](https://bnsmb.de/My_HowTos_for_Android.html#How_to_create_logical_devices_using_the_device_mapper_from_Android), [How to access the system partitions while the phone is booted into the LineageOS recovery](https://bnsmb.de/My_HowTos_for_Android.html#How_to_access_the_system_partitions_while_the_phone_is_booted_into_the_LineageOS_recovery) |
| `remove_screenlock.sh` | Android | yes | | remove a screenlock | |
| `rename_apk.sh` | Android, Linux | no | 05.02.2024 1.0.0.0 | rename a apk file (This script requires the binary **aapt**) | [How to get the application name and version from an apk file](https://bnsmb.de/My_HowTos_for_Android.html#How_to_get_the_application_name_and_version_from_an_apk_file) |
| `search_magisk_package.sh` | Android (Magisk) | yes | 06.12.2024 1.0.0 | search the Magisk apk if Magisk is hidden | [How to find a hidden Magisk App](https://bnsmb.de/My_HowTos_for_Android.html#How_to_find_a_hidden_Magisk_App) |
| `sudo` | Android | yes | 21.12.2026 1.1.0 | wrapper for `su -c "..."` | [Using su in Magisk 29.0 or newer](https://bnsmb.de/My_HowTos_for_Android.html#Using_su_in_Magisk_29.0_or_newer), [Using su in Magisk 31.1 or newer](https://bnsmb.de/My_HowTos_for_Android.html#Using_su_in_Magisk_31.1_or_newer) |
| `switch_adb_via_wifi.sh` | Android | no | 05.05.2025 1.0.0 | switch adb via WiFi on or off | [How to enable adb via WiFi with a fixed TCP port](https://bnsmb.de/My_HowTos_for_Android.html#How_to_enable_adb_via_WiFi_with_a_fixed_TCP_port) | 


