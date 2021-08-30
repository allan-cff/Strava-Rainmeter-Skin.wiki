# Setup.py file

### 1-Make sure to have python and the python requests library installed 

Open CMD and type : 

`python` to know the installed version

`python -m pip install requests` to install the requests library

### 2-Launch Setup.py

Open CMD and type : 

`cd path_to_rainmeter_folder/Skins/Strava skin/`

`python setup.py`

Enter client Id from your strava api page

Enter client secret from your strava api page

# Get your strava api code

Copy/paste this link in your web browser : (same as the link given by the programm)

`http://www.strava.com/oauth/authorize?client_id=[WRITE_YOUR_CLIENT_ID_HERE]&response_type=code&redirect_uri=http://localhost/exchange_token&approval_prompt=force&scope=activity:read_all`

You'll acess an authorization page. Click _view data about your private activities_ **and** _Authorize_

Your browser will open an error page

Look at the url and search for your code `...code=[WHAT_WE_ARE_SEARCHING_FOR]&scope=...`

Copy/Paste this code to CMD and let the programm do the job

Once you get the success message, you can close CMD and reload your Rainmeter Skin
