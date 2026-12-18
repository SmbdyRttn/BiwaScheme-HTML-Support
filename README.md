# BiwaScheme HTML Support

Adds TextMate syntax highlighting to inline BiwaScheme in HTML. Requires the
Scheme extension by Alexis Jeandeau (`jeandeaual.scheme`).

BiwaScheme JavaScript interop identifiers beginning with `js-` receive a
`support.function.interop.biwascheme` TextMate scope. Highlighting applies
to inline BiwaScheme blocks and standalone Scheme files recognized by Jean's
extension, including `.scm` and `.ss`. Constructor identifiers ending in `%`, such as `event-source%`, receive
the `entity.name.type.class.biwascheme` scope. This complements
BiwaScheme Interop 0.8.3-interop.2. Theme settings determine the colors.

Example:

```html
<script type="text/biwascheme">
  (define document (js-eval "document"))
  (js-invoke document get-element-by-id "chat")
</script>
```

Works with both `text.html.basic` and `text.html.derivative` root grammar
scopes. The grammar recognizes quoted, single-line opening script tags with
the MIME type `text/biwascheme`. This extension contributes tokenization
only and does not run code, change the underlying Scheme extension, or
provide an embedded-language server. It uses the installed Scheme grammar.

Install the VSIX from the VS Code Extensions view (Install from VSIX),
then reload the window. Disable competing Scheme grammar extensions if installed. Check Developer: Inspect Editor Tokens and Scopes
on a Scheme keyword in the script: it should include
`meta.embedded.block.scheme` and a Scheme-specific token scope such as
`keyword.control.scheme`.
