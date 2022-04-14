# Update google photo in database

If you want to keep photos of users in the database, you can implement a special function.

1. Update the Users class

Add a line:

`"photoUpdate" => 'UPDATE base_utilizadores SET photo = :photo WHERE id = :id AND (photo <> :photo)'`

in `public $instrucaoSQL = array` 