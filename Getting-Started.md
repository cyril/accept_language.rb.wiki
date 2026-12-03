This page takes you from installation to a working call in a few minutes.

## Installation

Add the gem to your `Gemfile`, then run `bundle install`:

```ruby
gem "accept_language", "~> 3.0"
```

Ruby 3.3 or later is required. The gem has no dependencies of its own.

## Your first negotiation

`AcceptLanguage.negotiate` takes two arguments: the value of the `Accept-Language` header, and the list of languages your application supports. It returns the supported language the visitor prefers.

```ruby
AcceptLanguage.negotiate("fr-CH, fr;q=0.9, en;q=0.8", %i[en fr de])
# => :fr

AcceptLanguage.negotiate("fr-CH, fr;q=0.9, en;q=0.8", %i[en fr fr-CH])
# => :"fr-CH"

AcceptLanguage.negotiate("ja, zh;q=0.9", %i[en fr de])
# => nil
```

In the first call the visitor asks for Swiss French first. The application does not have it, so plain French, the next preference, wins. In the second call it does. In the third, nothing the visitor accepts is available, and the result is `nil`.

## The result is always one of your languages

The result is one element of the list you passed, exactly as you wrote it, or `nil`. It is never a piece of the header. Whatever a client sends, you can use the result as a locale, in a file name or in a URL without checking it again.

Matching ignores case, and the result keeps your spelling:

```ruby
AcceptLanguage.negotiate("EN-gb", %i[en-GB fr])
# => :"en-GB"
```

## Falling back to a default language

A `nil` result means "none of your languages is acceptable to this visitor". The usual answer is to serve your default language:

```ruby
locale = AcceptLanguage.negotiate(header, %i[en fr de]) || :en
```

A request may carry no `Accept-Language` header at all. Pass `nil` in that case: the visitor has stated no preference, the result is `nil`, and the same fallback applies.

```ruby
AcceptLanguage.negotiate(nil, %i[en fr de])
# => nil
```

## Where the header comes from

With Rack, the header is in the environment, and is `nil` when the request has none:

```ruby
header = env["HTTP_ACCEPT_LANGUAGE"]
```

In Rails, `request.headers["Accept-Language"]` reads the same value. The [Integration Guide](Integration-Guide) has a complete middleware and a Rails controller.

## Symbols or Strings

The languages you support can be Symbols, Strings, or a mix of both. Symbols are convenient with `I18n.available_locales`; Strings avoid a conversion when your locales come from a configuration file or a database:

```ruby
AcceptLanguage.negotiate("da, en-GB;q=0.8, en;q=0.7", %w[en da])
# => "da"

AcceptLanguage.negotiate("da, en-GB;q=0.8, en;q=0.7", %i[en da])
# => :da
```

## When the arguments are wrong

Arguments of the wrong type are programming mistakes, and are reported at once, on every call, even when the header is absent. A typo in your list of languages therefore shows up on the first request, not on the first request that happens to carry a header.

| Mistake | Exception |
|---|---|
| The header is neither a String nor `nil` | `TypeError` |
| A language is neither a Symbol nor a String | `TypeError` |
| The languages are not an Array | `TypeError` |

A malformed *header* is never an error: it comes from the client, and the parts of it that make no sense are simply ignored.

## Quick reference

```ruby
AcceptLanguage.negotiate("en, fr;q=0.8", %i[fr en])
# => :en  (the highest weight wins)

AcceptLanguage.negotiate("en", %i[en-US en-GB])
# => :"en-US"  ("en" covers every English, the first one you list wins)

AcceptLanguage.negotiate("en-US", %i[en])
# => nil  (a specific range does not cover a general tag)

AcceptLanguage.negotiate("de, *;q=0.5", %i[ja])
# => :ja  (the wildcard covers everything else)

AcceptLanguage.negotiate("*, en;q=0", %i[en fr])
# => :fr  (English is excluded)

AcceptLanguage.negotiate("en-US, en;q=0", %i[en-GB en-US])
# => :"en-US"  (American English, and no other English)
```

## Where to go next

- [How Negotiation Works](How-Negotiation-Works) explains each of these results.
- [Language Tags](Language-Tags) helps you name the languages you support.
- [Integration Guide](Integration-Guide) wires the call into a web application.
