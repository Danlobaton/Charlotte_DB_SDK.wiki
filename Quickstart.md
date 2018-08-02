You can easily setup Charlotte_DB, create a table, add objects, get an object, and delete an object in only 10 lines of code!

                  from charlotte_db import *
                  
                 
                  #Instatiate a Charlotte_DB object
                  TOKEN = 'your-token'
                  IP_ADDRESS = 'http://www.charlottedb.online/'
                  db = CHARLOTTE_DB(IP_ADDRESS, TOKEN)
                  
The `IP_ADDRESS` is the IP address of the server where Charlotte_DB is currently installed. If your project requires its own dedicated server for Charlotte_DB, the team would be happy to assist.

The `TOKEN` is the access key provided by someone from Charlotte.AI that allows a system to access Charlotte_DB

                  #Define table fields and table name
                  fields = ['field 1','field 2', 'field_3']
                  table_name = 'demo_table'

                  #The create_table function will create a table in Charlotte_DB
                  #and assign the server status message to the variable 'table_creation_status'
                  table_creation_status = db.create_table(table_name, fields))
                  
                  #Create dictionary object called 'data'
                  data = {'field_2','red','field_3':'white'}
                  #Add data as a keyed object to 'demo_table' that was just created in Charlotte_DB 
                  #and store the database server response in the 'db_response' variable
                  db_response = db.add_new_keyed_object(table_name,'field_1','Green',data)
                  
                  #Retrieve that same object from Charlotte_DB 
                  #and store it in the 'retrieved_object' variable
                  retrieved_object = db.get_object(table_name,'field_1','Green'))
                  print(retrieved_object)

                  #Delete the object that we previously added from Charlotte_DB
                  #and store the status message of the deletion operation in a variable
                  object_deletion_status = db.delete_object(table_name,'field_1','Green'))

Charlotte_DB is pretty easy and straightforward to use. But if you have any questions or concerns, don't be afraid to reach out and ask! or even better, contribute by submitting a pull request!

                  