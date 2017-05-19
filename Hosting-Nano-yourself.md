# This is a guide on how to host Nano on your computer/server yourself.  
  
## 1. Installing Python  
First off, you must have Python 3.5+ installed.  
If you don't have it, download it from the [official Python website](https://www.python.org/)  
Make sure that you install a utility named `pip` too (included in the setup).
  
---  

## 2. Installing dependencies  
Next, you must install some dependencies that Nano uses.
* discord.py  
* giphypop  
* requests  
* aiohttp  
* beautifulsoup4  
* [osu_ds](https://github.com/DefaltSimon/osu-ds) (must be installed manually)  
* [steamapi](https://github.com/smiley/steamapi) (this too)
* wikipedia  
* PyYaml  
* redis  
* psutil  
  
#### To install them, execute this in your console:  
`pip install discord.py giphypop requests aiohttp beautifulsoup4 wikipedia PyYaml redis psutil`  
  
To install *osu-ds* and *steamapi*, do one of two things:
1. Download the source code and execute `python setup.py install` in that directory.  
2. **Simpler:**  
Execute `pip install git+https://github.com/DefaltSimon/osu-ds` and `pip install git+https://github.com/smiley/steamapi`.
  
---

## 3. Redis Database
Versions from 3.4+ require a database to manage server data: **[Redis](https://redis.io)**.  
First, you must download the binaries for your platform. If you're on Windows, look into releases [here](https://github.com/MSOpenTech/redis/releases). If you're on Linux, simply visit the official download page [here](https://redis.io/download).  
After you have downloaded the binaries, put them somewhere convenient. For your [redis.conf](https://redis.io/topics/config) file, you can use the [template](https://github.com/DefaltSimon/Nano/blob/master/redis.conf) provided in the main directory (make sure to adapt the `dir` to the absolute dir where Nano's data folder is).   
When everything is ready, you must do one last thing: in `settings.ini`, make sure that `setup` is set to *manual* and host, port and password to your preferred and correct values.  
**FYI:** Before you start the bot, Redis must be running for Nano to work.

---

## 3. Configuring  
There is some configuring needed for Nano to work.  
  
First off, take a look at `settings.ini`. Inside, set the token to your [bot application token](https://discordapp.com/developers/applications/me). Also, set the `ownerid` to your Discord id.  
Then, take a look at `config.ini` in `plugins` folder. If you want to use tf2 features, get an [api key](http://backpack.tf/developer) and insert it into `backpack.tf` -> `apikey`.  
Do the same for [Steam](https://steamcommunity.com/dev/apikey), [osu!](https://osu.ppy.sh/p/api) and [imgflip.com](https://imgflip.com/) (simply register and put username and password in the config).  
  
--- 
  
## 4. Running  
By now Nano should be pretty much set up. To start it, simply run `startbot.bat` or `startbot.sh`, depending on your platform.  
  
### Have fun ;)

### For additional support, visit our [Discord server](https://discord.gg/FZJB6UJ)