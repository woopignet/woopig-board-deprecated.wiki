**WHM URL:**
https://104.238.126.227:2087/

Login as **root**

Find **Terminal **in the left menu

```sudo service mysql stop

check myisamchk -r -f -o /var/lib/mysql/[database-name]/[table-name]```