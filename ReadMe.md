* <a href='#requirements'>Requirements</a>
* <a href='#how-to-run'>How to run</a>
* <a href='#update-jeveassets-to-a-new-version'>Update jEveAssets to a new version</a>
* <a href='#sort-columns'>Sort columns</a>
* <a href='#portable'>Portable</a>
* <a href='#settings-location'>Settings location</a>
* <a href='#jeveassets-will-not-run'>jEveAssets will not run</a>
* <a href='#file-lock'>File Lock</a>
* <a href='#character-api-key'>Character API Key</a>
* <a href='#corporation-api-key'>Corporation API Key</a>
* <a href='#api-key-troubleshooting'>API Key Troubleshooting</a>
* <a href='#bugs'>Bugs</a>
* <a href='#asking-for-help'>Asking for help</a>

# Requirements

* Java Runtime Environment (Get it free at: <a href='http://java.com/'>java.com</a>)<br>
* An active Eve-Online account (to have any use of the program)<br>

  

# How to run

###  Windows

Double click on jeveassets.jar<br>

### Linux

in terminal run:  
`java -jar /path/to/jEveAssets/jeveassets.jar`  
where "path/to" is the path on your computer to the jeveassets directory  

or

cd to jEveAssets directory and run:  
`java -jar jeveassets.jar`

# Update jEveAssets to a new version

Simply overwrite all the old files with the new ones. Your settings and assets will stay untouched.

# Sort columns

You need to double click to sort a new column. A single click will sub-sort the column.

# Portable

Add the command line argument: -portable  
`java -jar jeveassets.jar -portable`

# Settings location

Replace <b>USERNAME</b> with your username  

### Windows
**XP:** C:\Documents and Settings\\**USERNAME**\\.jeveassets\  
**Vista and later**: C:\Users\\**USERNAME**\\.jeveassets\  

### Linux
/home/**USERNAME**/.jeveassets/  

### Mac
~/Library/Preferences/JEveAssets<br>

# jEveAssets will not run

### Solutions 1
Re-download jEveAssets (jEveAsset can get corrupted doing download)  
 1. Download <a href='http://eve.nikr.net/jeveasset'>jEveAssets</a>
 1. Unzip
 1. Double click on jeveasset.jar

### Solutions 2
Re-install java (old versions of java are bad)  
 1. Uninstall all versions of java (<a href='http://www.java.com/en/download/uninstall.jsp'>help</a>)
 1. Download the latest version of <a href='http://www.java.com/en/download/index.jsp'>java</a>
 1. Install java (<a href='http://www.java.com/en/download/help/windows_manual_download.xml'>help</a>)

# File Lock
File locks are necessary to prevent file corruption.  
If jEveAssets is forcefully terminated while reading/writing a file, the file will never be unlocked.  
This prevent jEveAssets from accessing the file.  
 1. Close all instances of jEveAssets (You can restart your computer to be 100% sure all instances of jEveAssets is closed)  
 1. Run a single instance of jEveAssets (This will delete all existing file locks)  

# Character API Key
**Note:** step 1 and 2 can be skipped if you run jEveAssets for the first time.  
 1. Go to `Options` > `Accounts...`
 1. Click `Add`
 1. Click on the `New API Key` link
 1. Enter a name for the API Key
 1. Click `Submit` on the webpage
 1. Copy and Paste the Key ID and Verification Code in to jEveAssets
 1. Click `Next` and wait...
  * If you get an error see: <a href='#api-key-troubleshooting'>API Key Troubleshooting</a>
 1. Click `OK`

To have full use of jEveAssets you need:
 * `WalletTransactions`
 * `WalletJournal`
 * `MarketOrders`
 * `AccountBalance`
 * `Locations`
 * `Contracts`
 * `AssetList`
 * `IndustryJobs`  

It will work with just the just one of the above. but, with limited functionality.

# Corporation API Key
You need to create a Customizable API key for the corporation  
 1. Go to <a href='http://community.eveonline.com/support/api-key/update'>http://community.eveonline.com/support/api-key/update</a>
 1. Select a Character that is CEO (Will have "Corp" after the name)
 1. in `Type` select `Corporation`
 1. Now select:
  * `WalletTransactions`
  * `WalletJournal`
  * `MarketOrders`
  * `AccountBalance`
  * `Locations`
  * `Contracts`
  * `AssetList`
  * `IndustryJobs`  
 1. Create the API Key by pressing `Submit`
 1. Enter the API Key in jEveAssets (Just like a Character API Key)
 1. Update everything in jEveAssets, to get the corporation stuff

# API Key Troubleshooting
Solutions to common errors while importing API Keys

### API Proxy
Invalid API Proxy.
 1. In the menu select: `Options` > `Options...`
 1. Select `Proxy`
 1. Uncheck `Enable API Proxy` or make sure `API Proxy Address` is set correct.<br>

### Proxy Server
If you're behind a proxy server, you need to enable it in jEveAssets.
 1. In the menu select: `Options` > `Options...`
 1. Select `Proxy`
 1. Select your `Proxy Type`
  * `Direct` = No proxy server
  * `HTTP` = Http proxy server
  * `SOCKS` = Socks proxy server
 1. Enter your `Proxy Address` and `Proxy Port`

### Firewall blocks Java
 1. Disable your firewall (at your own risk...)
 1. Import API Keys in jEveAssets<br>
 1. Enable your firewall  
If you succeed, you need to add a firewall exception for Java (Please contact your firewall provider, for additional help)

### API is down
 1. <a href='http://eve-offline.net/'>Check if the API is down</a>
 1. Wait until it's back up...

### API is unstable
Try a couple of times (Press `Previous` to retry...)  

### API Error
This is a CCP API Error.
Feel free to <a href='#asking-for-help'>ask for help</a> (please include the error code)  

### I give up...
No problem! if you have tried everything above, please send a <a href='#bugs'>bug report</a>

# Bugs

Please send an email to niklaskr@gmail.com and include the following:  
 1. The jeveassets.log in the <a href='#settings-location'>settings location</a>
 1. Instructions on how to reproduce the bug

# Asking for help
If nothing of the above solve your problem.  
 1. Make a post in the <a href='https://forums.eveonline.com/t/jeveassets-4-1-2-2017-06-07/13255'>forum thread</a>
 1. Please include the following information: Operation System and Java version (if you know)

I'll do my best to help you.