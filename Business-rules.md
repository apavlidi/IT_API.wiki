# MongoDB

* Searching to Schemas : 
`Foo.find({}).select().sort().exec(callback)` instead of `Foo.find({},opts,callback)`
* Schemas`s attributes name with references must begin with '_' to illustrate its a reference