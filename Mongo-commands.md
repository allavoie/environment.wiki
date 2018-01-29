````sh
>show dbs	// Print a list of all databases on the server.
>use <db>	// Switch current database to <db> . The mongo shell variable db is set to the current database.
>show collections
>db.<collection>.help()	// Show help on collection methods. 
                        // The <collection> can be the name of an existing collection or a non-existing collection.
>db.<collection>.find({ "field": "value" });
>db.<collection>.update( 
   { "keyfield1": "value", "keyfield2" : { "$gte" : 34 } }, 
   { $addToSet: 
      { 
         "myarrary": { $each: [ "newitem" ] } 
      } 
   }
);
>db.<collection>.insert({});
>db.getCollection('mycollection').find({date: { $gt: 1483250000 }}).count()
>db.getCollection('mycollection').remove({updatedAt:{$gte: ISODate("2016-10-03T00:00:00.000Z") }});
>db.getCollection('mycollection').aggregate([
  {
    $match:{
      updatedAt:{
        $gte:ISODate("2016-10-03T00:00:00.000Z")
      }
    }
  },{
    $count:"mine"
  }
])

````

where conditions can be
````
$gte, $lte, ...
````


