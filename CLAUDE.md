# Working on the builds repository

This repository holds Project Leviathan's public releases and the launcher's README. The game is made
with AI help and says so openly; commits here have a clear owner.

- Commit as the developer, with Claude as co-author:
  `git -c user.name=Trenkost -c user.email=199012377+Trenkost@users.noreply.github.com commit`,
  ending the message with `Co-Authored-By: Claude <noreply@anthropic.com>`.
- Never delete a release: later manifests point at files in earlier ones.
