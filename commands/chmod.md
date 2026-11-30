# chmod Command

The `chmod` utility changes the access permissions of files and directories.

The examples below use an empty file named `report.txt`. Create it first with:

    touch report.txt

## 1. Set Permissions with Octal Notation

Give the owner read and write access, the group read access, and everyone else no access.

Command:

    chmod 640 report.txt
    stat -c "%A %a %n" report.txt

Expected output:

    -rw-r----- 640 report.txt

## 2. Add Execute Permission for the Owner

Use symbolic notation to add one permission without changing the others.

Command:

    chmod u+x report.txt
    stat -c "%A %a %n" report.txt

Expected output:

    -rwxr----- 740 report.txt

## 3. Remove Read Permission from the Group

Remove the group's read permission while preserving the owner's permissions.

Command:

    chmod g-r report.txt
    stat -c "%A %a %n" report.txt

Expected output:

    -rwx------ 700 report.txt

## 4. Copy the Owner's Permissions to the Group

The `g=u` expression makes the group permissions match the owner's permissions.

Command:

    chmod g=u report.txt
    stat -c "%A %a %n" report.txt

Expected output:

    -rwxrwx--- 770 report.txt

## 5. Give Everyone Read-Only Access

Use octal notation to replace all existing permissions at once.

Command:

    chmod 444 report.txt
    stat -c "%A %a %n" report.txt

Expected output:

    -r--r--r-- 444 report.txt

## 6. Change Permissions Recursively

Apply permissions to a directory and everything below it with `-R`.

Command:

    mkdir -p archive/2025
    touch archive/notes.txt archive/2025/report.txt
    chmod -R 700 archive
    find archive -printf "%m %p\n" | sort

Expected output:

    700 archive
    700 archive/2025
    700 archive/2025/report.txt
    700 archive/notes.txt

Be careful with recursive permission changes: every file and directory below the target is affected.
