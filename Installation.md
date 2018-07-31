# Before you begin
Make sure to get a custom SDK key from the Charlotte AI team and the IP address of Charlotte_DB

# Installation
The Python Charlotte_DB SDK can be easily installed using `pip install charlotte-db`

You can also easily download the SDK directly from the GitHub repo and then simply manually import the pacakage into your project

#Setup
Import the SDK into your Python project and then create a Charlotte_DB object using your API key and the Charlotte _DB IP address as parameters.
### Instantiation
1. CHARLOTTE_DB(DB_IP_ADDRESS, API_KEY)
     
                  db = CHARLOTTE_DB('12.345.678:5000','sometoken')

You're done! Charlotte_DB was made with ease of use in mind so the installation and setup process does not involve anything else