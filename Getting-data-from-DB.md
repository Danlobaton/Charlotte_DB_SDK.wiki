1. get_table_names()
   * params: None
   * return: A list of strings with all table names
2. get_table_fields(table_name)
   * params: 
      * table_name < string >
   * return: A list of strings with table fields
3. get_all_objects_json(table_name)
   * params: 
      * table_name < string >
   * returns: A list of python dicts. Each dict represents an object currently in the DB
4. get_object(table_name,search_field,search_string)
   * params: 
      * table_name < string >
      * search_field < tring  : Table field to be searched in the DB
      * search_string < string > : String to be searched for in the specified field of the table
   * return: JSON in form of a < dict >
5. search_partial_matches(table_name, field_name, search_string)
   * Note: Searches for partials matches with the seach string in the specified field and returns all objects that are a match
   * params: 
      * table_name < string >
      * search_field < string > : Table field to be searched in the DB
      * search_string < string > : String to be searched for in the specified field of the table
6. get_status()
    * params: None
    * return: Current DB status
7. get_object_count(table_name)
    * params:
       * table_name < string > : 
    * return: Get the number of objects in the specified table
8. get_tensor(table_name, search_field, search_string, tensor_field)
    * params: 
      * table_name < string >
      * search_field < string > : Table field to be searched in the DB
      * search_string < string > : String to be searched for in the specified field in order to locate the desired object
      * tensor_field < string > : Table field in which the tensor is located
    * return: A TensorFlow tensor < tensor >
9. get_matrix(table_name, search_field, search_string, matrix_field)
    * params: 
      * table_name < string >
      * search_field < string > : Table field to be searched in the DB
      * search_string < string > : String to be searched for in the specified field in order to locate the desired object
      * matrix_field < string > : Table field in which the matrix is located
    * return: A numpy matrix / list matrix (depends on what was originally inserted into the table)