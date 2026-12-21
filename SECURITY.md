# Security policy

## Supported versions

Each library has its own version, and all libraries are before version 1.0.
Only the latest minor version of each library gets security fixes. A fix comes
in a new patch release of that minor version.

| Library | Gets security fixes | No security fixes |
| --- | --- | --- |
| [Rakit UI](https://github.com/rakithq/rakit-ui/releases) | 0.2.x | 0.1.x |
| [Rakit Audio](https://github.com/rakithq/rakit-audio/releases) | 0.1.x | none |

When a new minor version is released, the minor version before it gets no more
fixes. Before 1.0, a new minor version can break the API, so read the
`CHANGELOG.md` of the library before you update.

## Report a vulnerability

Do not open a public issue, pull request or discussion for a security
problem.

1. Go to the **Security** tab of the repository.
2. Click **Report a vulnerability** and fill in the form.

If you cannot use the form, send an email to takumu.dev@gmail.com.

Please give:

- The library and the version or commit.
- The platform and the compiler.
- The steps to cause the problem, or a small program that shows it.
- What an attacker can do with it.

You get an answer in 7 days. When the fix is ready, we publish a security
advisory and give credit to you, if you agree.
