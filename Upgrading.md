Version 3.0 replaces the two-step interface of 2.x with a single method, and changes what the gem answers in a few corner cases. This page lists what to change and what to check. The [changelog](https://github.com/cyril/accept_language.rb/blob/main/CHANGELOG.md) has the complete list.

## Requirements

Ruby 3.3 or later is required. Ruby 3.2 has reached its end of life and is not supported anymore.

```ruby
gem "accept_language", "~> 3.0"
```

## The new interface

Replace `parse` followed by `match` with `negotiate`, and pass the available languages as an Array instead of a list of arguments:

```ruby
# 2.x
AcceptLanguage.parse(header).match(*I18n.available_locales)

# 3.0
AcceptLanguage.negotiate(header, I18n.available_locales)
```

To find the calls to change, search your code for `AcceptLanguage.parse`.

What is gone:

- `AcceptLanguage.parse` and `Parser#match`;
- `Parser#languages_range`, which exposed the parsed header;
- `AcceptLanguage::Parser`, `AcceptLanguage::Matcher` and their constants, which are now private.

What is new:

- the available languages can be Strings as well as Symbols, and the result is the element you passed;
- passing something other than an Array raises `TypeError`.

If you parsed a header once and matched it several times, call `negotiate` once per list of languages. Parsing is cheap, and there is no longer an object to keep.

## Results that change

Negotiation gives the same result as before for the headers browsers send. It differs for some headers written by hand or by unusual clients:

| Header | Available | 2.x | 3.0 |
|---|---|---|---|
| `en-US, en;q=0` | `en-US en-GB` | `nil` | `:"en-US"` |
| `en;q=0.9, en-US;q=0.5` | `en-US en-GB` | `:"en-US"` | `:"en-GB"` |
| `en;q=0, fr, en` | `en fr` | `:en` | `:fr` |
| `*;q=0, *` | `fr` | `:fr` | `nil` |
| `en;q=, fr;q=0.5` | `en fr` | `:en` | `:fr` |
| `en;q=0.8;q=0.1, fr;q=0.5` | `en fr` | `:en` | `:fr` |
| `e n, fr;q=0.5` | `en fr` | `:en` | `:fr` |
| `fr;q=0.5,<TAB>en` | `en fr` | `:fr` | `:en` |
| `en;q=1., fr;q=0.5` | `en fr` | `:fr` | `:en` |

The reasons, in the same order:

1. **The longest range decides.** `en-US` has a range of its own, so the exclusion of `en` no longer applies to it.
2. **Same rule.** `en-US` keeps its own, lower weight, and is no longer lifted by `en`.
3. **An exclusion wins over a repetition.** A range listed twice keeps its `q=0`. The last occurrence used to win.
4. **Same rule,** for the wildcard.
5. **An empty weight is invalid.** `en;q=` used to be read as `en` with the weight 1.
6. **So is a double weight.** The first one used to be taken.
7. **Whitespace is strict.** Spaces and tabs are accepted around `,` and `;` only. `e n` used to be read as `en`.
8. **A tab is whitespace.** The element next to a tab used to be ignored.
9. **A trailing dot is valid.** `q=1.` and `q=0.` are allowed by the grammar and used to be rejected.

[How Negotiation Works](How-Negotiation-Works) explains the rules behind the new results.

## New limits

A header longer than 4096 bytes is now treated as absent, and only the first 50 elements of a header are considered. No browser comes near these limits. See [Security and Robustness](Security-and-Robustness#the-work-is-bounded).

## Non-ASCII and malformed text

A header that is not valid in its encoding used to raise `ArgumentError`. It is now read as bytes, and nothing is raised. Characters outside ASCII are no longer folded to ASCII letters. See [Security and Robustness](Security-and-Robustness).

## A quick check after upgrading

Run your test suite, then try a few headers by hand. If your application has tests that assert a precise result for an unusual header, compare them with the table above.

```ruby
AcceptLanguage.negotiate("fr-CH, fr;q=0.9, en;q=0.8", %i[en fr])
# => :fr

AcceptLanguage.negotiate("*, en;q=0", %i[en fr])
# => :fr

AcceptLanguage.negotiate(nil, %i[en fr])
# => nil
```
