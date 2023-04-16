# How to Install StatusBot


### Linux :

1. **Install NodeJS 18 >=**

Exemple : 

For debian : `sudo apt install nodejs`  
For fedora : `sudo dnf install nodejs`  

2. **Clone the repo with Git** 

Please be sure you have installed Git if not just do 

Debian : `sudo apt install git`   
Fedora : `sudo dnf install git`   

So for clone StatusBot's repo :

In terminal run : `git clone https://github.com/MAG3845/statusbot.git`

In terminal run : `ls`

You will see : `./statusbot`

In terminal : `cd /statusbot`

3. **Install packages**

In terminal run : `npm init`

4. **Modify .env**

In terminal run : `ls`

If you don't have a .env continue if not just skip the next step 

In terminal run : `nano .env`

Enter in the new file :    
`token_telegram = `   
`url_uptime = `   
`owner_id = `  
`file_log =log.txt`   

And complete it with the your information    

If you don't know what to complete :   
  
`token_telegram =` With the token who give @BotFather    

`url_uptime = ` With the url of your UptimeKuma who give you when you have created a new Push Panel    

`owner_id = ` With your Telegram ID

`file_log =log.txt` Let this like that   


After that exit the file

5. **Modify the code**

Open your favorite code editor and Open `main.js`    

Modify the function HttpCustomPing :

Replace all exemple.com 1.exemple.com 2.exemple by your web sites ! 


6. **Run**

In terminal : `node main.js`


Now your StatusBot is working now ! You can change all command if you want !


