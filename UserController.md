## User Service

**prefix :** ``` /users ```

| Label  |  Value  |
|--------|---------|
| Method |   GET   |
| Route  |    /    |
| Input  |    -    |
| Output |``` [{ id : Long, password : String, firstname : String, lastname : String, image : String, created_at : String, updated_at : String }] ```|

**prefix :** ``` /user/signin ```

| Label  |  Value  |
|--------|---------|
| Method |   POST   |
| Route  |    /    |
| Input  |    Body : ``` { id : String, password : String} ```    |
| Output |    ``` Boolean ```    |