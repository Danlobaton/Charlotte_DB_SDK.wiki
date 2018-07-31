You can easily setup Charlotte_DB, create a table, add objects, get an object, and delete an object in only 10 lines of code!

                  from charlotte_db import *
                  
                 
                  #Instatiate a Charlotte_DB object
                  db = CHARLOTTE_DB(IP_ADDRESS, TOKEN)
                  
                  #Define table fields and table name
                  fields = ['field 1','field 2', 'field_3']
                  table_name = 'demo_table'
                  #Create a table and print the status message of the operation
                  print(db.create_table(table_name, fields))
                  
                  #Dictionary to be added to the demo_table
                  data = {'field_2','red','field_3':'white'}
                  #Add data as a keyed object for safety to Charlotte_DB 
                  #and print the status message of the operation
                  print(db.add_new_keyed_object(table_name,'field_1','Green',data))
                  #Get that same object from Charlotte_DB
                  object = db.get_object(table_name,'field_1','Green'))
                  print(object)
                  #Delete that same object and print the status of the operation
                  print(db.delete_object(table_name,'field_1','Green'))

Charlotte_DB is pretty easy and straight forward to use. But if you have any questions or concerns, dont be afraid to reach out and ask! or even better, contribute and submit a pull request

                  