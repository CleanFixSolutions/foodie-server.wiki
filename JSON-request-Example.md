# JSON request Example

## User

### **POST** - Register user

`http://localhost:8080/api/auth/register`

```
{
    "username": "test_user_1",
    "password":"password"
}
```

### **POST** - Login

`http://localhost:8080/api/auth/login`

```
{
    "username": "test_user_1",
    "password":"password"
}
```

### **PUT** - Update user

`http://localhost:8080/api/my`

you need to send **at least one** of these fields:

```
{
    "username": "test_user_1",
    "password":"password"
}
```

### **DELETE** - Delete user

`http://localhost:8080/api/my`


## Recipe

`http://localhost:8080/api/recipe`

### **POST** - Create Receipt

Note: need to provide *Authorization* header


```
{
    "recipe_blocks":[
        {
            "block_type":"TEXT",
            "content":"This amazing pasta..."
        },
                {
            "block_type":"TEXT",
            "content":"Block 2"
        }
    ]
}
```

### **GET** - Get All Recipes

Note: need to provide *Authorization* header
