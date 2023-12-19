# Application Workflow

## Workflow 1:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/visio_img1.PNG)

The above diagram shows the intended workflow of UNISWAP's sign-in to create a trade message. When signing into UNISWAP, our application can check the user's sign-in information with the Google Firebase Backend. Based on the current users in the Real-Time Database, Firebase will either provide an error message or allow the user to proceed to the Home Screen. The user will be able to see other public trades from users, and at any time, the user can create a message conversation with the selected user.

### Backend Visualization 
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/visio_img2.PNG)

Above is a more detailed diagram of how Google Firebase is able to verify a user's credentials when signing in.

## Workflow 2:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/visio_img3.PNG)

Once a trade message is created between two users, either user can decline the trade at any time. A conversation is created between the two interested users if the selected user agrees to the trade. During their conversation, a user can make a Finalization Request, which can be declined, and a new Finalization Request can be made based on improved request criteria. Once both users agree on the Finalization Request, the trade is completed.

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