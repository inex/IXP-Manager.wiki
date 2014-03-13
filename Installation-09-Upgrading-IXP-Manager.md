The upgrade process for IXP Manager is currently a manual task. Especially database schema updates.

The [release notes](https://github.com/inex/IXP-Manager/releases) for each version may contain specific upgrade instructions including schema changes. The general process is:

1\. Identify which version of IXP Manager you are running (it's in the footer of all web pages and it can be found in `library/IXP/Version.php`.

2\. Enable [maintenance mode](Maintenance-Mode).

3\. Using Git, checkout the next version up from yours. All versions are tagged `vx.y.z`. How you do this will depend on whether you have forked our repository (3a) or cloned ours directly (3b). Carry out either 3a or 3b and **then continue from step 4**.

3a. Checking out the next version from a forked repository:

        # move to the directory where you have installed IXP Manager
        cd /path/to/ixp
        # assuming you're following out instructions, you have production branch which should
        # should be your live branch. I.e., the following should have no effect
        git checkout production
        # fetch any new objects from INEX's canonical repository (does not affect any files!)
        git fetch inex
        # now, you can merge in the changes from the next version - let's assume our current version 
        # is v3.4.7. The next version is v3.4.8
        git merge v3.4.8
        # and update your production branch on GitHub 
        git push origin production

3b. Checking out the next version from INEX's canonical repository:

        # move to the directory where you have installed IXP Manager
        cd /path/to/ixp
        # fetch any new objects (does not affect any files!)
        git fetch 
        # now, you can switch to the next version - let's assume our current version 
        # is v3.4.7. The next version is v3.4.8
        git checkout v3.4.8

4\. Ensure your foreign references to submodules are in sync via: 

        git submodule init
        git submodule update

5\. Complete any tasks identified by the changelog (the `CHANGELOG.md` file in the root directory) for your new version such as:

   * `application.ini` changes;
   * database schema updates;
   * review any changed view files against those that you may have skinned;
   * running additional scripts or tasks specified.

6\. Restart Memcached. **Do not forget / skip this step!** 

7\. Restart php5-fpm (if you use php as fpm module)

8\. Repeat steps (2), (3), (4) and (5) until you've reached the latest version.

9\. Disable [maintenance mode](Maintenance-Mode).

## Correcting Database Issues / Verifying Your Schema

Because of the manual process of database updates, it is possible your database schema may fall out of sync. 

If you are having issues, **first and foremost, restart Memcached**. Doctrine2 caches entities and schema information in Memcached so, after an upgrade, you must restart Memcached.

You can verify and update your schema using the `bin/doctrine2-cli.php` script. The first action should be validation - here is a working example with no database issues:

    $ ./doctrine2-cli.php orm:validate-schema
    [Mapping]  OK - The mapping files are correct.
    [Database] OK - The database schema is in sync with the mapping files.

If there are issues, you can use the following to show what SQL commands are required to bring your schema into line:

    $ ./doctrine2-cli.php orm:schema-tool:update --dump-sql

And you can let Doctrine make the changes for you via:

    $ ./doctrine2-cli.php orm:schema-tool:update --force

### Updating Entities, Proxies and Repositories

Doctrine2 maintains the entities, proxies and repository classes. Ideally you should never need to do the following on a production installation - as we maintain these files with Git - but if you're developing / testing IXP Manager, you may need to.

The process for updating these files with schema changes / updates is:

    /etc/init.d/memcached restart    # (or as appropriate for your system)
    ./doctrine2-cli.php orm:generate-entities ../application/
    ./doctrine2-cli.php orm:generate-proxies
    ./doctrine2-cli.php orm:generate-repositories ../application/