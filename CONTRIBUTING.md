# Contribution Guidelines

Please ensure your pull request adheres to the following guidelines:

- Search previous suggestions before making a new one, as yours may be a duplicate.
- Suggested packages should be tested and documented.
- Make an individual pull request for each suggestion.
- Use the following format: `[package](link) - Description.`
- New categories, or improvements to the existing categorization are welcome.
- Keep descriptions short and simple, but descriptive.
- Don't mention `PowerShell` in the description as it's implied.
- Start the description with a capital and end with a full stop/period.
- Check your spelling and grammar.
- Make sure your text editor is set to remove trailing whitespace.
- The pull request should have a useful title and include a link to the package and why it should be included.

Thank you for your suggestions!

## Offline duplicate check

The pull-request check compares the README against the contribution's base. It
flags increases in repeated primary HTTP(S) links in list bullets and accepts
unchanged legacy duplicates. It does not fetch URLs or guarantee reachability,
and ignores secondary links, reference links and fenced examples. To run it
locally after fetching your base branch:

```sh
baseline="$(mktemp)"
trap 'rm -f "$baseline"' EXIT
git show origin/master:README.md > "$baseline"
python3 scripts/list_lint.py "$baseline" README.md
```
