Device address permission consent card can be included in the response of an intent in two ways

## 1. Add address permission consent card to intent's response.

Set the intent to add permission consent card to the intent's response.

```ruby
module Alexa
  module IntentHandlers
    class MyIntent < Alexa::IntentHandlers::Base
      def handle
        if location.nil?
          show_device_address_permission_consent_card!
        end
        
        return response
      end
    end
  end
end
```
This will just append the permission consent card and ignore the intent's actual card response.
The speech from the intent handler's `SSML` file will be taken. 

## 2. Device address permission consent card with its own `SSML`.

From within the intent handler, return the permission consent response.

```ruby
module Alexa
  module IntentHandlers
    class MyIntent < Alexa::IntentHandlers::Base
      def handle
        return device_address_permission_consent_response
      end
    end
  end
end
```
This automatically returns the card for permissions' consent in your response but not the speech.
Add speech to the response by adding the speech file (`permission_consents/device_address.ssml.erb`) under the intent handler's directory for the intent from which the response is returned. 
```erb
# app/views/alexa/de/intent_handlers/my_intent/permission_consents/device_address.ssml.erb
<speak>
  Please give permissions to get your device address.
</speak>
```
```
