# Application Workflow

![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/visio_img1.PNG)

![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/visio_img2.PNG)

![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/visio_img3.PNG)

# Database Schema Representation

```{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "Users": {
      "type": "object",
      "patternProperties": {
        "^[a-zA-Z0-9]{28}$": {
          "type": "object",
          "properties": {
            "conversations": {
              "type": "object",
              "patternProperties": {
                "^[a-zA-Z0-9]{56}$": {
                  "type": "object",
                  "properties": {
                    "offer_details": { "type": "string" },
                    "post_details": { "type": "string" }
                  },
                  "required": ["offer_details", "post_details"]
                }
              }
            },
            "date_joined": { "type": "string", "format": "date-time" },
            "email": { "type": "string", "format": "email" },
            "name": { "type": "string" },
            "user_agreement": { "type": "boolean" },
            "user_pfp": { "type": "string", "format": "uri" },
            "user_settings": {
              "type": "object",
              "properties": {
                "dark_mode": { "type": "boolean" },
                "private_profile": { "type": "boolean" }
              },
              "required": ["dark_mode", "private_profile"]
            },
            "username": { "type": "string" },
            "user_posts": {
              "type": "object",
              "patternProperties": {
                "^[a-zA-Z0-9]{15}$": {
                  "type": "object",
                  "properties": {
                    "item_description": { "type": "string" },
                    "item_image": { "type": "array", "items": { "type": "string", "format": "uri" } },
                    "item_offer_count": { "type": "integer" },
                    "item_post_date": { "type": "string", "format": "date-time" },
                    "item_title": { "type": "string" },
                    "success": { "type": "boolean" }
                  },
                  "required": ["item_description", "item_image", "item_offer_count", "item_post_date", "item_title", "success"]
                }
              }
            }
          },
          "required": ["conversations", "date_joined", "email", "name", "user_agreement", "user_pfp", "user_settings", "username"]
        }
      }
    }
  },
  "required": ["Users"]
}
```

<Description outline>