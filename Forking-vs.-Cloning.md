First, you need to understand what forking and cloning mean:

* *Forking* means creating your own copy of INEX's repository. GitHub have an excellent explanation which you should [read here](https://help.github.com/articles/fork-a-repo). You then *clone* form your own forked repository.
* *Cloning* is like an SVN checkout (yes, it's a lot more than that, but that analogy is sufficient here for now). You can either clone from INEX's canonical repository or you can clone from your own forked repository.

**On this page, when we say *forking* we mean *forking and cloning from your own repository* and when we say *cloning* we mean *cloning from INEX's canonical repository*.**

So, which should you do?

* If you plan to just use INEX's official upstream IXP Manager without diverging from INEX's version, just clone from INEX directly. 
* If you plan to develop your own features (whether or not they are accepted into the canonical repository) then fork your own version.
* If you plan to develop your own features and work with INEX to get them into the canonical repository, then clone from INEX for your live production version and fork for your development version.
* If you plan to [skin](Skinning) IXP Manager for your local version and want to keep these skinned pages in a GitHub repository, then fork and clone from your fork.

*Look, I'm not a developer and I just want to get the bloody think working and keep it updated with minimal fuss. What should I do?* Easy, don't fork and clone from INEX directly.

If you're still unsure. ask the [the mailing list](https://www.inex.ie/mailman/listinfo/ixpmanager).


If you plan to fork or open issues / tickets / feature requests and have not already done so, create an account for yourself [GitHub](https://github.com/). If you're forking, also consider setting your IXP up as [an organisation](https://github.com/blog/674-introducing-organizations) and fork it to that rather than your personal account.

To fork IXP Manager, browse to [INEX's IXP Manager repository](https://github.com/inex/IXP-Manager) and click **Fork** on the top right ([direct link](https://github.com/inex/IXP-Manager/fork)).

Once forked, your `$CLONE_URL` will be something like one of the following (Git protocol and HTTPS):

    git@github.com:{$HANDLE}/IXP-Manager.git
    https://github.com/{$HANDLE}/IXP-Manager.git

where ``{$HANDLE}`` is your username / organisation username.

If you're not forking, just clone from INEX's canonical repository directly using the folling `$CLONE_URL`:

    https://github.com/inex/IXP-Manager.git

## Committing Code Back to INEX

We are open sourcing **IXP Manager** in the hopes that the wider community will help the project grow. If you have bug fixes, new features, etc, please merge those changes into your **master** branch and then open a pull request with INEX's repository.

If you want to discuss new features in advance, please contact us on [the mailing list](https://www.inex.ie/mailman/listinfo/ixpmanager).
