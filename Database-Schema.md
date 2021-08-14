user
-username
-password
-password digest
-session token
-dietary considerations (vegan, etc)

ingredients 
-name
-type (meat, dairy, gluten, etc)
-image
-nutrition 
-users? (boolean set to T or F) 

recipes
-name
-array of ingredients
-directions.id  foreign key
-users? (boolean set to T or F) 

directions
-id
-steps
-ingredients
-equipment
-prep time



