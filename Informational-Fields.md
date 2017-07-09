## Informational Fields

The informational fields in a `template.json` consist of the following:

- `name` - The name for your template. This will show up when you run `neoman list`.
- `description` - A description for your template. Shows in `neoman info [template_id]`.
- `author` - The template's author. Shows in `neoman info [template_id]`.
- `url` - A URL or home for the template. Ideally, a place where a user could read more about it.
- `classifications` - Keywords that apply to the template. Purely informational for now; may have future uses.
- `tags` - Dictionary of key-value pairs that specify template attributes. Example: "'language': 'HTML'". Purely informational for now; may have future uses.

Functionality surrounding some of these still needs to be built out. URL, classifications, and tags are unused by Neoman, at this time. Use for your own information, for now.