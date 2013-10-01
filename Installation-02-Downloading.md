When downloading and installing IXP Manager, you should fork and clone directly from Github.

In this documentation, we will assume you choose to fork and clone from Github.

## Forking and / or Cloning from Github

**Should I [fork](https://help.github.com/articles/fork-a-repo)?** You don't have to fork INEX's canonical IXP Manager repository if you don't want to. However, if you plan to contribute code back / develop new features then you should fork it (at least for your own development platform) as we will only accept contributions via [pull requests](https://help.github.com/articles/using-pull-requests).

If you plan to fork or open issues / tickets / feature requests and have not already done so, create an account for yourself [GitHub](https://github.com/). If you're forking, also consider setting your IXP up as [an organisation](https://github.com/blog/674-introducing-organizations) and fork it to that rather than your personal account.

To fork IXP Manager, browse to [INEX's IXP Manager repository](https://github.com/inex/IXP-Manager) and click **Fork** on the top right ([direct link](https://github.com/inex/IXP-Manager/fork)).

Once forked, your clone URL will be something like one of the following (Git protocol and HTTPS):

    git@github.com:{$HANDLE}/IXP-Manager.git
    https://github.com/{$HANDLE}/IXP-Manager.git

where ``{$HANDLE}`` is your username / organisation username.

If you're not forking, just clone from INEX's canonical repository directly - the clone URLs are:

    https://github.com/inex/IXP-Manager.git
    git@github.com:inex/IXP-Manager.git


Now, log into the server where you wish to install IXP Manager.

Move to the directory where you wish to store the source. Note that it **should not** be checked out into any web exposed directory (e.g. do not checkout to `/var/www`). In my case, I'm going to use `/usr/local/ixp` so I:

    cd /usr/local
    git clone {$CLONE_URL_FROM_ABOVE} ixp


As it stands, there is only one branch of interest: **master** - this reflects tagged stable releases with features added on a continuous basis via the [GitHub Flow model](http://www.barryodonovan.com/index.php/2012/07/03/two-git-branching-models).

If you have forked, you should try to avoid using your own **master** branch and keep that for pulling conflict free updates from INEX's canonical repository. Instead, create a new branch now for your own IXP:

    cd /usr/local/ixp
    git checkout -b production
    git push origin production

You can now develop / edit your production branch and push changes back to your own fork on GitHub.

If you have forked, add a remote for the INEX canonical repository as well:

    git remote add inex https://github.com/inex/IXP-Manager.git

Regularly *pulling* from our master will keep you up to date. Any other branches on our repository are typically feature branches representing work in progress. See the [upgrading instructions](Installation-09-Upgrading-IXP-Manager) for more information on this.


## Committing Code Back to INEX

We are open sourcing **IXP Manager** in the hopes that the wider community will help the project grow. If you have bug fixes, new features, etc, please merge those changes into your **master** branch and then open a pull request with INEX's repository.

If you want to discuss new features in advance, please contact us on [the mailing list](https://www.inex.ie/mailman/listinfo/ixpmanager).

## Install Third Party Libraries

IXP Manager requires a number of third party libraries as outlined in the [requirements page](https://github.com/inex/IXP-Manager/wiki/Installation---Requirements).

Some of the required libraries (especially Zend, Smarty and Doctrine) are often available as packages with Linux / BSD distributions. While you are free to use these packaged versions and link to them from the `library/` directory, this is not recommended as these may (and often are) updated out of step with IXP Manager - so, for maximum stability you are strongly advised to use out methods below.

All of the libraries bar one are included as git submodules and can be installed by executing the following commands:

    cd /usr/local/ixp
    git submodule init
    git submodule update

This will download and install all the required libraries under `library/`.

Doctrine ORM 2.3 is installed using PHP PEAR:
    
    pear channel-discover pear.symfony.com
    pear channel-discover pear.doctrine-project.org
    pear install doctrine/DoctrineORM

I've found a quirk here which requires a symbolic link to be added. Find the Doctrine directory where the above was installed:

* for Ubuntu: `/usr/share/php/Doctrine`
* for FreeBSD: `/usr/local/share/pear/Doctrine`

and then (using Ubuntu as an example):

    cd /usr/share/php/Doctrine
    ln -s ../Symfony


## Next Step

Continue your installation with [Creating a Database](Installation-03-Database-Creation).