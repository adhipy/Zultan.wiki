_[@apinprastya](https://github.com/apinprastya) is original creator of this page (https://github.com/apinprastya/sultan/wiki/Release-Numbering)_

>Using the old versioning number v1.0.0 is good because it is use the major, minor thingy, but it has bad side which we don't know when those version was release.

>Based on that, the Sultan using the year and month release like Ubuntu did. So it can be easily detect when the release was out from the over.

>The format will be : [year].[month].[anothernumber]

>[anothernumber] will be an incremental number, and there is no meaning of it.
___
Zultan on the other hand, will use [Semantic Versioning](https://semver.org/). The date of release will be included as build metadata. 

So the first release of Zultan should have version number 1.0.0+23.05.18 , where major version "1" mean structure of database compatible with original [Sultan POS](https://github.com/apinprastya/sultan) and build metadata +23.05.18 mean date of build and release. As long Zultan maintain database structure compatibility with Sultan POS then major version will be "1", and version 2.0.0 mean database need migration from original Sultan POS database.

This way user have option to use newer Zultan with new feature, or stable Zultan with bug fixes. 