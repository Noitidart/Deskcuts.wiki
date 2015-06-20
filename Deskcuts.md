This is the Wiki homepage of the planned add-on for Firefox named __*Deskcuts*__. This add-on is needed because there is no easy wizard I found to create a `.desktop` file on Linux or shortcuts to launch applications on OSX systems. On OSX systems it is possible to make aliases but that's it. On Windows it is very easy to create a shortcut, right click the exe and click "Send to Desktop" so I don't plan to support Windows, however if some advantage is there I am open to adding it in.

### Planned Features
#### Linux
* Creation of `.desktop` files using [GitHubGIST :: Noitidart / _ff-addon-snippet-writeDotDesktop.js](https://gist.github.com/Noitidart/fa7f31524a939f1017fd)
  * Can launch shell scripts
* Details on .desktop files: http://www.linux.org/threads/desktop-entry-files-and-xdg-open.6543/

#### <strike>Windows</strike>
* <strike>When creating a shortcut for windows on Win7+ check if the target path has a `System.AppModelUser.ID` and if it does then take that for the shortcut created</strike>
* Actually maybe bring hard link support here
  * http://superuser.com/questions/255731/make-a-hard-link-without-extra-programs-in-windows-7
    * this doen't work with network volumes
    * Hard links only works within the same disk. You can't hard link over the network
    * "Hard links" refer to the same hard-drive location, over a network you are use different hard drives for each machine
#### Mac OSX
* Based on this guide here: [GitHubGIST :: mozillaZine Asa Dotzler Blog - Shortcut to launch a specific profile on Macs](https://gist.github.com/Noitidart/5eab97738f2f98599525)

### Icon Ideas
* https://www.iconfinder.com/icons/284801/eject_external_file_link_icon#size=256

  ![](https://cdn4.iconfinder.com/data/icons/peppyicons-rounded/512/eject-256.png)