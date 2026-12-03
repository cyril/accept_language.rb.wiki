The `Accept-Language` header is written by the client. Anyone can send anything in it: megabytes of commas, bytes that are not text, characters chosen to look like others. This page lists what the gem guarantees when that happens, and what remains your responsibility.

## What the gem guarantees

### No header makes it fail

`AcceptLanguage.negotiate` returns a result for every header value, whatever its content. A malformed element is ignored and the valid ones are still used. The header is handled as a sequence of bytes and is never decoded as text, so bytes that are not valid UTF-8 are just another malformed element:

```ruby
AcceptLanguage.negotiate("fr, \xFF, en;q=0.5", %i[en fr])
# => :fr
```

This holds whatever the encoding of the String, valid or not. Rack hands over binary Strings, and they are read as they are.

Exceptions are reserved for your own mistakes, such as a list of languages of the wrong type. See [Getting Started](Getting-Started#when-the-arguments-are-wrong).

### The work is bounded

- A header longer than **4096 bytes** is treated as absent.
- Only the first **50 elements** of a header are considered.

Within those limits the time spent grows in proportion to the size of the header and to the number of languages you support, never faster. A browser typically sends a handful of ranges in well under 200 bytes, so no legitimate visitor comes near either limit.

These limits are independent of your web server. Most servers also cap the size of headers, but that cap is configurable and often generous. The gem does not rely on it.

### The result is one of your languages

The return value is an element of the list you passed, or `nil`. It is never built from the header. A client cannot make the gem return a string of its choosing, so the result is safe to use as a locale name, in a path or in a response header.

### No Symbol is created from the header

The gem never turns a part of the header into a Symbol. Ranges stay Strings, and the Symbols it returns are the ones you passed.

Be equally careful around the call: compare a `locale` parameter or cookie as a String against your available locales rather than calling `to_sym` on it, as shown in the [Integration Guide](Integration-Guide#letting-visitors-choose).

### Only ASCII is ever lowercased

Language tags are ASCII, and matching ignores the case of ASCII letters only. Unicode case rules are deliberately not used: under them, some characters outside ASCII become ASCII letters. U+212A KELVIN SIGN, which looks like `K`, lowercases to `k`. Here it is simply an invalid character, and the element that contains it is ignored.

In addition, case conversion is applied only to ranges that have already been validated, that is to ASCII letters, digits and hyphens, never to the raw header.

### No state, no dependencies

The gem keeps nothing between two calls and shares nothing between requests. It depends on nothing but the standard library, so installing it adds no third-party code to your application.

## What remains your responsibility

**Validate explicit choices.** A `?locale=` parameter, a cookie or a session value comes from the client just like the header. Accept it only if it is one of your languages.

**Treat the raw header as personal data.** The list of languages someone reads, in order, is distinctive enough to help track them across sites, and HTTP itself warns user agents about it. Store or log the negotiated language, which is one of a handful of values, and not the header.

**Tell caches.** If the same URL is served in several languages depending on the header, send `Vary: Accept-Language`, or a shared cache will serve one visitor's language to another. See the [Integration Guide](Integration-Guide#telling-caches-and-clients).

**Keep the runtime up to date.** The gem requires Ruby 3.3 or later.
Ruby 3.2 reached its end of life in April 2026 and no longer receives security fixes, including the [fixes of November 2026](https://www.ruby-lang.org/en/news/2026/11/18/multiple-vulnerabilities-in-regexp-and-string/) to the regular expression engine and to string case conversion. Use Ruby 3.3.14, 3.4.13, 4.0.10 or later.

## How this is checked

- The behavior is defined by a [specification](https://github.com/cyril/accept_language.rb/blob/main/SPECIFICATION.md), not by the code.
- A file of [test vectors](https://github.com/cyril/accept_language.rb/blob/main/spec/vectors.tsv) is shared, byte for byte, with the [Elixir implementation](https://github.com/cyril/accept_language.ex): both must give the same answers.
- The test suite feeds random bytes to the gem and checks that nothing is raised, and exercises both limits at their exact boundary.
- The test suite must cover 100% of the lines and of the branches, and continuous integration runs it on every supported version of Ruby, together with RuboCop.
