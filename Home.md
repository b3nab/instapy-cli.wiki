# Welcome to the instapy-cli wiki!

`instapy-cli` is a client mainly used to upload a photo or a video via terminal, without the requirements of a phone or an emulator, just a simple python packages to emulate the instagram app and do some stuffs.

### Client options
* -u USERNAME
* -p PASSWORD (if not specified it will be prompted a password via an input form)
* -f FILE PATH or LINK URL
* -t TEXT (the caption to use on instagram, only work in posts not in stories)
* -s (nothing to specify, if -s is used then will be published a new STORY)


Here you can see the Changelog, need a new page. It starts from version _0.0.8.3_
## CHANGELOG
**0.0.8.3** 
> From this version you can upload a story to your instagram account via `instapy -s`.


## Use on server: known solvable issues

Many of you are using instapy-cli on a server and the location is not the same of your phone, so when you try to post for the first time with a foreign IP, Instagram raise an error saying something like "checkpoint_required" go to [Errors](https://github.com/b3nab/instapy-cli/wiki/Errors) page and look for the solution!