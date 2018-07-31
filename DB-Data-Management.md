1. add_new_keyed_object(table_name, key_field, key_string, json_data)
     * params:
        * table_name < string >
        * key_field < string > : Field in the table to be used as a search field for the object later
        * key_string < string > : key string to be used in the key field
        * json_data < dict > : JSON containing the object data
      * return: `SUCCESS` if operation was successful else it returns an error message
      * example: 

                  table_name = "demo_table"
                  key_field = "field_1"
                  key_string = "mykey"
                  # Note that the key_field is not added in json_data
                  # Key_field and key_string will automatically become part of the object data
                  json_data = { "field_2" : "data", "field_3" : "data" }
                  CHARLOTTE_DB_add_new_keyed_object(table_name, key_field, key_string, json_data)
                  # returns "SUCCESS"

 2.  add_object_noKey(table_name, key_field, key_string, json_data)
     * Note: Hyper-fast but potentially dangerous since the object is not keyed
     * params:
        * table_name < string >
        * key_field < string > : Field in the table to be used as a search field for the object later
        * key_string < string > : key string to be used in the key field
        * json_data < dict > : JSON containing the object data
      * return: `SUCCESS` if operation was successful else it returns an error message
      * example:
                 
                  table_name = "demo_table"
                  key_field = "field_1"
                  key_string = "mykey"
                  # Note that the key_field is not added in json_data
                  # Key_field and key_string will automatically become part of the object data
                  json_data = { "field_2" : "data", "field_3" : "data" }
                  CHARLOTTE_DB_add_object_noKey(table_name, key_field, key_string, json_data)
                  # returns "SUCCESS"
 3. delete_object(table_name,search_field,search_string)
      * params: 
         * table_name < string >
         * search_field < string > : Table field to be searched in the DB
         * search_string < string > : String to be searched for in the specified field of the table
      * return: `SUCCESS` if operation was successful else it returns an error message
 4. add_matrix(table_name, key_field, key_string, matrix_field, matrix)
      * Note : This is being inserted as a keyed object for safety reasons
      * params:
         * table_name < string >
         * key_field < string > : Field in the table in in which key string is going to be inserted for the object 
         * key_string < string > : String to be searched for in the specified field in order to later locate the object currently being inserted in the table
         * matrix_field < string > : Table field in which the input matrix will be located
         * matrix < numpy / list > : Input matrix
      * return: `SUCCESS` if operation was successful else it returns an error message
  5. add_tensor( table_name, key_field, key_string, tensor_field, tensor)
      * Note : This is being inserted as a keyed object for safety reasons
      * params:
         * table_name < string >
         * key_field < string > : Field in the table in in which key string is going to be inserted for the object 
         * key_string < string > : String to be searched for in the specified field in order to later locate the object currently being inserted in the table
         * tensor_field < string > : Table field in which the input tensor will be located
         * matrix < tensor > : Input tensor
      * return: `SUCCESS` if operation was successful else it returns an error message
  6.  update_object(table_name,key_field,key_string,json_data)
      * Note : Only Key : Value pairs used in `json_data` will be the only ones updated in the desired object. Any other fields fields key : value pairs that are currently in the target object to be updated that are leftout of `json_data` will be left as is in the object
      * params:
         * table_name < string >
         * key_field < string > : Key field of object to be updated
         * key_string < string > : search string to be use to locate desired object to be updated
         * json_data < dict > : JSON data to be use to update the desired object (Note : Make sure JSON structure follows that of the object)
      * return: `SUCCESS` if operation was successful else it returns an error message