Mount the engine at in `config/routes.rb`.

```ruby
  # config/routes.rb

  Rails.application.routes.draw do
    ...
    mount Alexa::Engine, at: "/alexa"
  end
```

Will add the following route:
```
POST https://<your-domain>/alexa/intent_handlers
```

This has to be provided as the HTTPS endpoint URL for the skill.