1. create_table(table_name, array_of_fields)
    * params:
       * table_name < string >
       * array_of_fields < list of strings > : Specifies the fields of the table
    * return: `SUCCESS` if operation was successful else it returns an error message 
 2. delete_table(table_name)
    * params:
       * table_name < string >
    * return: `SUCCESS` if operation was successful else it returns an error message
 3. reinit()
    * Note: Reinitializes and backups database
    * params: None
    * return: `SUCCESS` if operation was successful else it returns an error message
 4 rename_table(table_name, new_name)
    * params:
       * table_name < string > : Current table name
       * new_name < string > : New table name to be set
    * return: `SUCCESS` if operation was successful else it returns an error message
 5. add_new_field(table_name,field_name)
    * params:
       * table_name < string >
       * new_name < string > : New field to be added to the specified table
    * return: `SUCCESS` if operation was successful else it returns an error message