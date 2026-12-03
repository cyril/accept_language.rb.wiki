The call itself is one line. This page is about what surrounds it in a web application: where the header comes from, what takes priority over it, and what to tell caches.

## Rack

A middleware reads the header, negotiates, and leaves the locale in the environment for the application:

```ruby
# config.ru
class Locale
  def initialize(app, available:, default:)
    @app = app
    @available = available
    @default = default
  end

  def call(env)
    env["rack.locale"] = AcceptLanguage.negotiate(env["HTTP_ACCEPT_LANGUAGE"], @available) || @default
    @app.call(env)
  end
end

use Locale, available: %i[en fr de], default: :en
```

`env["HTTP_ACCEPT_LANGUAGE"]` is `nil` when the request has no such header, which `negotiate` accepts. When a client sends the header on several lines, Rack servers such as Puma join them with commas before your code sees them.

## Rails

In a controller, negotiate once per request and run the action in that locale:

```ruby
# app/controllers/application_controller.rb
class ApplicationController < ActionController::Base
  around_action :switch_locale

  private

  def switch_locale(&action)
    I18n.with_locale(negotiated_locale || I18n.default_locale, &action)
  end

  def negotiated_locale
    AcceptLanguage.negotiate(request.headers["Accept-Language"], I18n.available_locales)
  end
end
```

`I18n.with_locale` restores the previous locale when the action ends, so one request never leaks its locale into the next one served by the same thread.

## Sinatra

```ruby
before do
  header = request.env["HTTP_ACCEPT_LANGUAGE"]

  I18n.locale = AcceptLanguage.negotiate(header, I18n.available_locales) || I18n.default_locale
end
```

## Letting visitors choose

The header is a good first guess, not a decision. A visitor may be using someone else's computer, or may simply prefer to read your site in another language. Give them a way to choose, and let that choice win. A common order of priority is:

1. an explicit choice, such as `?locale=fr`, remembered in the session;
2. the `Accept-Language` header;
3. your default language.

```ruby
def switch_locale(&action)
  session[:locale] = params[:locale] if known_locale(params[:locale])
  locale = known_locale(session[:locale]) || negotiated_locale || I18n.default_locale

  I18n.with_locale(locale, &action)
end

# A choice counts only while it is one of the available locales.
def known_locale(value)
  I18n.available_locales.find { |locale| locale.to_s == value }
end
```

The explicit choice comes from the visitor too, so it is checked against the available locales before it is used. Comparing strings, as `known_locale` does, never turns what the visitor sent into a Symbol.

## Telling caches and clients

Two response headers describe what you did.

`Content-Language` states the language of the response. `Vary: Accept-Language` tells caches that the same URL can produce different responses depending on that request header. Without it, a shared cache may serve the French page to the next visitor, whatever their language. Send `Vary` only where the response really depends on the header: a page whose language is in its URL (`/fr/pricing`) does not need it.

In the Rack middleware:

```ruby
def call(env)
  locale = AcceptLanguage.negotiate(env["HTTP_ACCEPT_LANGUAGE"], @available) || @default
  env["rack.locale"] = locale

  status, headers, body = @app.call(env)
  headers["content-language"] ||= locale.to_s
  headers["vary"] = [headers["vary"], "accept-language"].compact.join(", ")

  [status, headers, body]
end
```

The header names are written in lower case, as Rack 3 requires.

In a Rails controller, set them in `switch_locale`, before the action runs:

```ruby
response.headers["Content-Language"] = locale.to_s
response.headers["Vary"] = [response.headers["Vary"], "Accept-Language"].compact.join(", ")
```

## When nothing matches

When the result is `nil`, HTTP lets a server either ignore the header or answer `406 Not Acceptable`. Serve your default language. A page in a language the visitor did not ask for is far more useful than an error page, and it still lets them find the language switcher.

## Testing

Test the wiring, not the negotiation rules: the gem has its own tests for those. Two cases are usually enough, a header that matches and one that does not.

These Rails tests read the `Content-Language` header set in the previous section. They assume that `en` and `fr` are among your available locales, and that `en` is the default:

```ruby
class LocaleTest < ActionDispatch::IntegrationTest
  test "negotiates the locale from the header" do
    get root_path, headers: { "Accept-Language" => "fr-CH, fr;q=0.9, en;q=0.8" }

    assert_equal "fr", response.headers["Content-Language"]
  end

  test "falls back to the default locale" do
    get root_path, headers: { "Accept-Language" => "ja" }

    assert_equal "en", response.headers["Content-Language"]
  end
end
```

To try a header by hand:

```sh
curl -s -D - -o /dev/null -H "Accept-Language: fr-CH, fr;q=0.9" http://localhost:3000/
```
