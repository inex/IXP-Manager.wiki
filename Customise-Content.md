**NB:** Ensure you read the page on [skinning IXP Manager](Skinning) before proceeding with this page.

In the below, we assume you are in the `application/views` directory and that you have created a skin folder called `_skins/myskin`.

Once you have IXP Manager set up and running, you need to customise various pieces of content to make it suitable for your IXP / to de-INEX-ify it.


## Header, Menus and Footer

If at all possible, try to not change the header and menus. There are already options to give these custom content if necessary and editing them will make upgrading difficult.

The footer can be edited by:

    cp footer-content.phtml _skins/myskin
    vi _skins/myskin

[INEX](https://www.inex.ie/) has invested a lot of time, money and effort over the years to build IXP Manager into the tool it is. Please leave a reference crediting us in the footer.

If you wish to include a documentation menu in your IXP Manager, then:

    cp header-documentation.phtml _skins/myskin/header-documentation.phtml