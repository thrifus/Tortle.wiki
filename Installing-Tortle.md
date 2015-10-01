Installing Tortle is super easy, just use one of the two methods currently provided and you're ready to Tortle!

### Method 1 - Installing with Homebrew Tap
__Step 1:__
Fetch the tap

    brew tap thrifus/Tortle
__Step 2:__
Install Tortle

    brew install Tortle

<br>

### Method 2 - Installing with `cURL`
__Step 1:__
Fetch the file and place it in `/usr/bin/tortle`

    sudo curl https://raw.githubusercontent.com/thrifus/Tortle/master/tortle -o /usr/bin/tortle
__Step 2:__
Make `/usr/bin/tortle` executable

    sudo chmod +x /usr/bin/tortle