## 1. Back up WordPress files (theme, images)

1. Log in to BlueHost.
2. Go to Advanced > **File Manager**.
3. Right-click `public_html` > click **Compress**.
    1. Compression Type: **Bzip2ed Tar Archive**.
    2. Click **Compress Files**.
5. Wait for the archive file to be created on the server. This can take several minutes.
6. Right-click the .bz2 file > click **Download**.
7. This will save the file to your computer. Save it somewhere safe.
8. Once the file is downloaded, right-click the .bz2 file > click **Delete**.

## 2. Back up WordPress database (posts)

1. Log in to BlueHost.
2. Go to Advanced > **phpMyAdmin**.
3. Click **Export**.
    1. Export method: **Quick**.
    2. Format: **SQL**
    3. Click **Go**.
4. This will save a .sql file to your computer. Save it somewhere safe.