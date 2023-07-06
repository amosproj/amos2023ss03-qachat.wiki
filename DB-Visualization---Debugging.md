**Author:** Felix Nützel

**Date:** 05.07.2023

# DB Visualization Guide

The file `db_info.py` located in QAChat > Common can be used to visualize the contents of the database by executing it in the shell.
The general syntax is: `db_info.py [optional] <index_name> [optional] <condition_string> [optional] <limit>`.

## Get Schema Information
Just running `python db_info.py` will provide you with the schema of the database:

![schema_info](https://github.com/amosproj/amos2023ss03-qachat/assets/84241137/ebd484c0-dbce-4e2b-b4f3-9c41129070fe)

## Get entries of an index
By running `python db_info.py <index_name>` you will get the entries of the specified index (limited to 1000 entries by default). 
 
![embeddings_info](https://github.com/amosproj/amos2023ss03-qachat/assets/84241137/ee18fee2-5b68-45ad-8cf8-bbd377815e5c)

## Filter entries of an index
By running `python db_info.py <index_name> <condition_string>` you can apply filters to the shown entries. The condition string has the structure <_property_index><_operator><_value>. The property index needed to access the correct property can be seen by its position in the table if the index is visualized or by its ordering if the schema is visualized. **Note:** The numbering starts at 0! The possible operators are **And Or Equal NotEqual GreaterThan GreaterThanEqual LessThan LessThanEqual Like**. More information on these operators can be found [here](https://weaviate.io/developers/weaviate/api/graphql/filters#filter-structure).

![embeddings_filter](https://github.com/amosproj/amos2023ss03-qachat/assets/84241137/81b9272a-5b66-491e-ada6-dabe1b209f98)

### Examples
**1Equalconfluence:** This means the second property has to be equal to "confluence" (In case of _Embeddings_ the second one would be _type_)

**2GreaterThan2023-06-05:** The date in the third property has to be greater (later) than June 5th 2023 (In case of _Embeddings_ the third one would be _last_changed_

**3Like'\*test\*':** This will give you the contents of the fourth property that contain "test" in it (In case of _Embeddings_ the fourth one would be _text_)

