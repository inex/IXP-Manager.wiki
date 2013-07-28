The upgrade process for IXP Manager is currently a manual task. Especially database schema updates.

The [CHANGELOG](https://github.com/inex/IXP-Manager/blob/master/CHANGELOG.md) contains all the information you need. The general process is:

1. Identify which version of IXP Manager you are running (it's in the footer of all web pages and it can be found in `library/IXP/Version.php`.
2. Using Git, checkout the next version up from yours. All versions are tagged `vx.y.z`.
3. Complete any tasks identified by the changelog for the next version such as:
   * `application.ini` changes;
   * database schema updates.
4. Repeat steps (2) and (3) until you've reached the latest version.

