Session related information is encapsulate in `Alexa::Session` class.

An instance of this class is returned with `Alexa::Request#session`.
The same instance is also available in the intent handlers as `session` private method.

Session variables can be read or set in the intent handlers:

```ruby
session.merge!(my_var: value)

# Accesssing session variable
session[:my_var]
```

Learn more about `Alexa::Session` by reading its [documentation](http://www.rubydoc.info/gems/alexa-rails/Alexa/Session)