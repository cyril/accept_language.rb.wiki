## Why do I get `nil`?

Because none of your languages is acceptable to the visitor. That happens when:

- the request has no `Accept-Language` header, or an empty one;
- the header only names languages you do not support, and has no wildcard;
- the header excludes your languages with `q=0`;
- nothing valid is left in the header once the malformed elements are ignored, or the header is longer than 4096 bytes.

In all these cases the answer is the same: serve your default language.

## There is no header. Why not return my first language?

A request without the header states no preference. Which language to serve is then your decision, not the visitor's, and the gem leaves it to you. `nil` tells you that you are choosing; one extra `||` makes the choice:

```ruby
AcceptLanguage.negotiate(header, %i[en fr]) || :en
```

## Should I answer `406 Not Acceptable` when nothing matches?

HTTP allows it, and almost nobody does it, for a good reason: a page in a language the visitor did not ask for is more useful than an error. Serve your default language.

## A visitor sends `en-US` and I support `en`. Why is there no match?

```ruby
AcceptLanguage.negotiate("en-US", %i[en fr])
# => nil

AcceptLanguage.negotiate("en-US, en;q=0.9", %i[en fr])
# => :en
```

A range matches the tags it equals or prefixes, never a shorter one. `en-US` means "American English", and plain `en` is not known to be American. In practice browsers send both the regional range and the generic one, as in the second call, so this comes up mostly with headers written by hand. When it does, the result is `nil` and your default language applies.

## Why did a visitor asking for `zh-TW` get Simplified Chinese?

Probably because you offer `zh-Hans` and `zh-Hant`. Neither is prefixed by `zh-TW`, so the generic `zh` that follows it in the header decides, and it matches both equally: the first one in your list wins. See [Language Tags](Language-Tags#naming-the-languages-you-support) for ways to name Chinese translations.

## Why is my `pt_BR` locale never chosen?

`pt_BR`, with an underscore, is not a language tag, and no range matches it except `*`. Convert the underscore to a hyphen before negotiating. [Language Tags](Language-Tags#tags-are-not-validated) shows how.

## Does the order of my list of languages matter?

Only as a last resort. The visitor's weights come first, then the order of the header. Your order decides only between languages the header treats as equal:

```ruby
AcceptLanguage.negotiate("en", %i[en-GB en-US])
# => :"en-GB"  ("en" covers both: your first one)

AcceptLanguage.negotiate("fr, en", %i[en fr])
# => :fr  (the header decides: your order is not consulted)
```

Put first the language you would rather serve when the visitor has no opinion.

## Does the order of the header matter?

The weights matter first. Among ranges of equal weight, the one that comes first wins. Most headers give each range a different weight, so the order rarely decides anything, but a header such as `fr, en` does rely on it.

## Why is `en; q=0.8` accepted and `en;q = 0.8` ignored?

HTTP allows spaces and tabs around the comma and the semicolon, not inside the weight. The gem accepts whitespace exactly where the grammar does. An element with whitespace elsewhere is malformed, and is ignored like any other malformed element.

```ruby
AcceptLanguage.negotiate("en; q=0.8, fr;q=0.5", %i[en fr])
# => :en

AcceptLanguage.negotiate("en;q = 0.8, fr;q=0.5", %i[en fr])
# => :fr
```

## The header arrives on several lines. Is that handled?

A client may split the header into several `Accept-Language` lines. Rack servers such as Puma join them with commas, so `env["HTTP_ACCEPT_LANGUAGE"]` already holds the whole list.

## Can I get the parsed header, or the list of all matches?

No. The gem exposes one function, which answers one question: which of my languages should I serve? The parser and the matcher are internal, and may change without notice. If you need the full list of preferences, for instance to offer a language menu sorted for the visitor, call the function repeatedly, removing the winner each time.

## Is it fast enough to call on every request?

Yes. Negotiating a typical browser header takes microseconds, which is negligible next to rendering a page. There is nothing to cache and nothing to configure.

## Do the Ruby and Elixir versions behave the same?

Yes, by construction: they follow the same specification and pass the same test vectors. They differ only where the languages do: the Elixir version takes atoms or strings and reports wrong argument types with `ArgumentError` and `FunctionClauseError`.

## How can I try a header quickly?

In `irb -r accept_language`:

```ruby
AcceptLanguage.negotiate("fr-CH, fr;q=0.9, en;q=0.8", %w[en fr])
```

To see the header your own browser sends, open its developer tools and look at the request headers of any page.
