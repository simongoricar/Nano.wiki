####This is a guide on how to host Nano on your computer/server yourself.  
  
##1. Installing Python  
First off, you must have Python 3.5+ installed.  
If you don't have it, download it from the [official Python website](https://www.python.org/)  
Make sure that you install a utility named `pip` too (included in the setup).
  
---  

##2. Installing dependencies  
Next, you must install some dependencies that Nano uses.
* discord.py  
* giphypop  
* requests  
* aiohttp  
* beautifulsoup4  
* [osu_ds](https://github.com/DefaltSimon/osu-ds) (must be installed manually)  
* steamapi
* wikipedia  
* PyYaml  
  
####To install all of them (except osu-ds), run  
`pip install discord.py giphypop requests aiohttp beautifulsoup4 steamapi wikipedia PyYaml`  
  
To install osu-ds, simply download the source code and execute `python setup.py install` in that directory.
  
---

##3. Configuring  
There is some configuring needed for Nano to work.  
  
First off, take a look at `settings.ini`. Inside, set the token to your [bot application token](https://discordapp.com/developers/applications/me). Also, set the `ownerid` to your Discord id.  
Then, take a look at `config.ini` in `plugins` folder. If you want to use tf2 features, get an [api key](http://backpack.tf/developer) and insert it into `backpack.tf` -> `apikey`.  
Do the same for [Steam](https://steamcommunity.com/dev/apikey), [osu!](https://osu.ppy.sh/p/api) and [imgflip.com](https://imgflip.com/) (simply register and put username and password in the config).  
  
--- 
  
##4. Running  
By now Nano should be pretty much set up. To start it, simply run `startbot.bat` or `startbot.sh`, depending on your platform.  
  
#####Have fun ;)

#####For additional support, visit our [Discord server](https://discord.gg/FZJB6UJ)