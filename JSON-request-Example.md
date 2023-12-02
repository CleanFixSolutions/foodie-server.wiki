# JSON request Example

## Recipe

`http://localhost:8080/api/recipe`

### **POST** - Create Receipt

Note: need to provide *Authorization* header


```
{
    "recipeBlockDtoList":[
        {
            "blockType":"TEXTA",
            "content":"This amazing pasta..."
        },
                {
            "blockType":"TEXT",
            "content":"Block 2"
        }
    ]
}
```

### **GET** - Get All Receipts

Note: need to provide *Authorization* header
