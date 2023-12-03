# JSON request Example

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
