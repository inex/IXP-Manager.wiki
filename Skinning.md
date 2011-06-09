IXP Manager supports template skinning allowing users to substitute some of their own templates in place of the default ones used by INEX. This feature was added in [this commit](https://github.com/inex/IXP-Manager/commit/b7a3527150b84362f799eb995f4914059238eec3).

To use skins, proceed as follows:

1. set a skin name in `application/configs/application.ini`:

> ``resources.view.skin      = "skinname"``

2. create a directory with a matching name in `application/views/skins`.


Once the ``application.ini`` skins option is set, then any pages in its skin directory (using the same directory structure as `application/views` - i.e. _controller/action_) will take precedence over the default template files. This means you do not need to recreate / copy all the default files - just replace the ones you want.






