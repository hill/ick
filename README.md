# /ick

A [Claude Code](https://claude.ai/code) skill for when the AI gives you the ick.

This is for when Claude writes something and it's technically correct but stylistically *wrong*.
Over-commented code. Corporate filler phrases. An unnecessary factory pattern.
You can't always articulate *why* it's bad, you just know it is.

`/ick` is a low-friction way to give that feedback. Paste the offending snippet, call `/ick`, and Claude will:

1. **Diagnose** what specifically triggered the ick
2. **Fix** the output with the ick removed
3. **Save** the preference to memory so it never happens again

## Install

```bash
claude plugins:add hill/ick
```

## Usage

```
/ick [paste the offending snippet]
```

Or just call `/ick` with no arguments and it'll look at its most recent output.

### Examples

```
> /ick
> // Increment the counter by one
> count += 1;
```

```
> /ick Great question! I'd be happy to help you with that.
```

```
> /ick class DatabaseConnectionFactoryProvider
```

```
> /ick
```
(looks at last output, identifies the most likely ick, fixes it)

## What counts as an ick?

Anything that makes you mass cringe. Common triggers:

- **The Enterprise Architect**: factory patterns, dependency injection, 47 abstraction layers for a script
- **The Over-Commenter**: `// This function adds two numbers` above `fn add(a, b)`
- **The Hedge Lord**: "It depends", "you might consider", "there are trade-offs"
- **The Sycophant**: "Great question!", "Absolutely!", "I'd be happy to help!"
- **The Emoji Ambassador**: rocket ships and sparkles in a database migration
- **The Unnecessary Abstraction**: `createUserServiceFactory()` when `createUser()` would do
- **The Safety Theatre**: try/catch around code that cannot throw

## Why this exists

Giving negative feedback to an LLM is weirdly hard. You have to explain what's wrong, why it's wrong, and what you'd prefer instead. That's more effort than just feeling "ugh, no."

`/ick` turns a vibe into a durable preference. Over time, Claude learns your taste and stops producing things that trigger it.

## License

MIT
