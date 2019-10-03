# Installation with git
**You need at least php7.2 and composer**
1. Go to the directory you want EvoSC to be installed.
2. Execute `git clone https://github.com/EvoTM/EvoSC.git`
3. Go to the directory with `cd EvoSC`
4. Execute `composer install`
5. Run EvoSC with `php esc run`
6. Follow the setup guide

| ⚠ If the cache and log folder are not created automatically, you need to create them and restart the controller. |
| --- |
###### Updating a github installation
1. Go to the EvoSC directory you want to update and run `git pull`. 

### Music server installation
Download the [music-server](https://github.com/EvoTM/EvoSC/raw/master/core/Modules/music-client/music-server.zip) and extract it to your webserver with the ogg-files. Copy the `music.config.json` from the music-client-module directory to your config directory and set `url` to the URL of your webserver.

# InstaInstallation with Archive
An ready to deploy zip-archive will be made avilable on release of version 1.0. If you do not know how to use composer and git, please wait for the official release. We do not have the time or ressources to help you set up an unfinished software.