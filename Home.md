<html><head></head><body><h1>AcceptLanguage Wiki</h1>
<p>Welcome to the <strong>AcceptLanguage</strong> wiki! This gem helps you parse the <code>Accept-Language</code> HTTP header and match user language preferences against your application's available locales.</p>
<h2>What is Accept-Language?</h2>
<p>When a browser sends a request to your server, it includes an <code>Accept-Language</code> header that looks something like this:</p>
<pre><code>Accept-Language: fr-CH, fr;q=0.9, en;q=0.8, de;q=0.7, *;q=0.5
</code></pre>
<p>This header tells your application: <em>"I prefer Swiss French, then French, then English, then German, and I'll accept anything else as a last resort."</em></p>
<p>Parsing this header correctly—respecting quality values, wildcards, and prefix matching rules—is exactly what this gem does.</p>
<h2>Quick Example</h2>
<pre><code class="language-ruby">require "accept_language"

# Parse the header and find the best match
AcceptLanguage.parse("fr-CH, fr;q=0.9, en;q=0.8").match(:en, :fr, :"fr-CH")
# =&gt; :"fr-CH"
</code></pre>
<p>That's it. One line to parse, one method to match.</p>
<h2>Key Features</h2>
<p><strong>Standards-compliant</strong> — Implements RFC 7231 (Accept-Language header) and RFC 4647 (Basic Filtering matching scheme).</p>
<p><strong>Quality values</strong> — Respects user preferences from <code>q=1</code> (most preferred) down to <code>q=0</code> (not acceptable).</p>
<p><strong>Prefix matching</strong> — The range <code>en</code> correctly matches <code>en-US</code>, <code>en-GB</code>, and other regional variants.</p>
<p><strong>Wildcards</strong> — Supports <code>*</code> to match any language not explicitly listed.</p>
<p><strong>Exclusions</strong> — Handles <code>q=0</code> to explicitly reject specific languages.</p>
<p><strong>Thread-safe</strong> — Parser instances are immutable and safe to share across threads.</p>
<h2>Wiki Pages</h2>
<h3>Getting Started</h3>
<ul>
<li>[[Getting Started]] — Install the gem and write your first matching code in 5 minutes.</li>
</ul>
<h3>Core Concepts</h3>
<ul>
<li>[[Understanding Quality Values]] — Learn how <code>q=0.8</code> differs from <code>q=1</code> and why it matters.</li>
<li>[[Basic Filtering Explained]] — Understand how <code>en</code> matches <code>en-GB</code> but not <code>eng</code>.</li>
<li>[[Working with Wildcards]] — Use <code>*</code> to accept any language as a fallback.</li>
<li>[[Excluding Languages]] — Reject specific languages with <code>q=0</code>.</li>
<li>[[BCP 47 Language Tags]] — Scripts, regions, and variants demystified.</li>
</ul>
<h3>Framework Integration</h3>
<ul>
<li>[[Rails Integration Guide]] — Set up automatic locale detection in Ruby on Rails.</li>
<li>[[Rack Integration Guide]] — Build middleware for Sinatra, Hanami, or pure Rack apps.</li>
</ul>
<h3>Practical Usage</h3>
<ul>
<li>[[Real-World Examples]] — Patterns for e-commerce, SaaS, APIs, and more.</li>
</ul>
<h2>Standards Reference</h2>
<p>This library conforms to:</p>

Specification | Description
-- | --
RFC 7231 §5.3.5 | Accept-Language header definition
RFC 7231 §5.3.1 | Quality values syntax
RFC 4647 §3.3.1 | Basic Filtering matching scheme
BCP 47 | Language tag structure


<h2>Additional Resources</h2>
<ul>
<li><a href="https://github.com/cyril/accept_language.rb">GitHub Repository</a></li>
<li><a href="https://rubydoc.info/github/cyril/accept_language.rb/main">API Documentation</a></li>
<li><a href="https://rubygems.org/gems/accept_language">RubyGems Page</a></li>
</ul>
<h2>Contributing</h2>
<p>Found an issue or have a suggestion? Feel free to <a href="https://github.com/cyril/accept_language.rb/issues">open an issue</a> or submit a pull request.</p>
<hr>
<p>Ready to get started? Head over to [[Getting Started]] →</p></body></html># AcceptLanguage Wiki

Welcome to the **AcceptLanguage** wiki! This gem helps you parse the `Accept-Language` HTTP header and match user language preferences against your application's available locales.

## What is Accept-Language?

When a browser sends a request to your server, it includes an `Accept-Language` header that looks something like this:

```
Accept-Language: fr-CH, fr;q=0.9, en;q=0.8, de;q=0.7, *;q=0.5
```

This header tells your application: *"I prefer Swiss French, then French, then English, then German, and I'll accept anything else as a last resort."*

Parsing this header correctly—respecting quality values, wildcards, and prefix matching rules—is exactly what this gem does.

## Quick Example

```ruby
require "accept_language"

# Parse the header and find the best match
AcceptLanguage.parse("fr-CH, fr;q=0.9, en;q=0.8").match(:en, :fr, :"fr-CH")
# => :"fr-CH"
```

That's it. One line to parse, one method to match.

## Key Features

**Standards-compliant** — Implements RFC 7231 (Accept-Language header) and RFC 4647 (Basic Filtering matching scheme).

**Quality values** — Respects user preferences from `q=1` (most preferred) down to `q=0` (not acceptable).

**Prefix matching** — The range `en` correctly matches `en-US`, `en-GB`, and other regional variants.

**Wildcards** — Supports `*` to match any language not explicitly listed.

**Exclusions** — Handles `q=0` to explicitly reject specific languages.

**Thread-safe** — Parser instances are immutable and safe to share across threads.

## Wiki Pages

### Getting Started

- [[Getting Started]] — Install the gem and write your first matching code in 5 minutes.

### Core Concepts

- [[Understanding Quality Values]] — Learn how `q=0.8` differs from `q=1` and why it matters.
- [[Basic Filtering Explained]] — Understand how `en` matches `en-GB` but not `eng`.
- [[Working with Wildcards]] — Use `*` to accept any language as a fallback.
- [[Excluding Languages]] — Reject specific languages with `q=0`.
- [[BCP 47 Language Tags]] — Scripts, regions, and variants demystified.

### Framework Integration

- [[Rails Integration Guide]] — Set up automatic locale detection in Ruby on Rails.
- [[Rack Integration Guide]] — Build middleware for Sinatra, Hanami, or pure Rack apps.

### Practical Usage

- [[Real-World Examples]] — Patterns for e-commerce, SaaS, APIs, and more.

## Standards Reference

This library conforms to:

| Specification | Description |
|---------------|-------------|
| [[RFC 7231 §5.3.5](https://www.rfc-editor.org/rfc/rfc7231#section-5.3.5)](https://www.rfc-editor.org/rfc/rfc7231#section-5.3.5) | Accept-Language header definition |
| [[RFC 7231 §5.3.1](https://www.rfc-editor.org/rfc/rfc7231#section-5.3.1)](https://www.rfc-editor.org/rfc/rfc7231#section-5.3.1) | Quality values syntax |
| [[RFC 4647 §3.3.1](https://www.rfc-editor.org/rfc/rfc4647#section-3.3.1)](https://www.rfc-editor.org/rfc/rfc4647#section-3.3.1) | Basic Filtering matching scheme |
| [[BCP 47](https://www.rfc-editor.org/info/bcp47)](https://www.rfc-editor.org/info/bcp47) | Language tag structure |

## Additional Resources

- [[GitHub Repository](https://github.com/cyril/accept_language.rb)](https://github.com/cyril/accept_language.rb)
- [[API Documentation](https://rubydoc.info/github/cyril/accept_language.rb/main)](https://rubydoc.info/github/cyril/accept_language.rb/main)
- [[RubyGems Page](https://rubygems.org/gems/accept_language)](https://rubygems.org/gems/accept_language)

## Contributing

Found an issue or have a suggestion? Feel free to [[open an issue](https://github.com/cyril/accept_language.rb/issues)](https://github.com/cyril/accept_language.rb/issues) or submit a pull request.

---

Ready to get started? Head over to [[Getting Started]] →