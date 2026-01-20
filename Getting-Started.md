= Getting Started =

This guide will help you install AcceptLanguage and write your first language matching code in under 5 minutes.

== Installation ==

Add the gem to your <code>Gemfile</code>:

```ruby
gem "accept_language"
```

Then run:

```bash
bundle install
```

Or install it directly:

```bash
gem install accept_language
```

== Your First Match ==

The library has a simple two-step workflow: '''parse''' the header, then '''match''' against your available languages.

```ruby
require "accept_language"

# Step 1: Parse the Accept-Language header
parser = AcceptLanguage.parse("fr-CH, fr;q=0.9, en;q=0.8, de;q=0.7")

# Step 2: Match against your available languages
parser.match(:en, :fr, :de)
# => :fr
```

In this example, the user prefers Swiss French (<code>fr-CH</code>), but since your app doesn't support it, the gem returns <code>:fr</code> (French) as the next best match.

== One-Liner Syntax ==

You can chain the methods for a more concise syntax:

```ruby
AcceptLanguage.parse("fr-CH, fr;q=0.9, en;q=0.8").match(:en, :fr, :"fr-CH")
# => :"fr-CH"
```

== Understanding the Result ==

The <code>match</code> method returns:

* A '''Symbol''' — the best matching language from your available options
* '''nil''' — if no acceptable match is found

```ruby
# Match found
AcceptLanguage.parse("ja, en;q=0.8").match(:en, :fr)
# => :en

# No match found
AcceptLanguage.parse("ja, zh").match(:en, :fr)
# => nil
```

== Handling Missing Headers ==

When the <code>Accept-Language</code> header is absent or empty, the parser returns <code>nil</code> for any match:

```ruby
AcceptLanguage.parse(nil).match(:en, :fr)
# => nil

AcceptLanguage.parse("").match(:en, :fr)
# => nil
```

This makes it easy to fall back to a default locale:

```ruby
header = nil  # or request.env["HTTP_ACCEPT_LANGUAGE"]
locale = AcceptLanguage.parse(header).match(:en, :fr, :de) || :en

locale
# => :en (your default)
```

== Quick Reference ==

{| class="wikitable"
! Code
! Result
! Why
|-
| <code>AcceptLanguage.parse("en, fr;q=0.8").match(:en, :fr)</code>
| <code>:en</code>
| English has higher quality (1.0 vs 0.8)
|-
| <code>AcceptLanguage.parse("en").match(:"en-US", :"en-GB")</code>
| <code>:"en-US"</code>
| Prefix matching: <code>en</code> matches <code>en-US</code>
|-
| <code>AcceptLanguage.parse("de, *;q=0.5").match(:ja)</code>
| <code>:ja</code>
| Wildcard <code>*</code> matches any language
|-
| <code>AcceptLanguage.parse("*, en;q=0").match(:en, :fr)</code>
| <code>:fr</code>
| English is excluded (<code>q=0</code>)
|-
| <code>AcceptLanguage.parse("ja").match(:en, :fr)</code>
| <code>nil</code>
| No match available
|}

== What's Next? ==

Now that you have the basics, explore the core concepts:

* [[Understanding Quality Values]] — Learn how quality values affect language selection
* [[Basic Filtering Explained]] — Understand prefix matching rules
* [[Working with Wildcards]] — Accept any language as a fallback
* [[Excluding Languages]] — Explicitly reject specific languages

Or jump directly to framework integration:

* [[Rails Integration Guide]] — Set up automatic locale detection in Rails
* [[Rack Integration Guide]] — Build middleware for Sinatra, Hanami, or pure Rack
