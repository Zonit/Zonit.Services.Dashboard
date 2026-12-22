# Zonit.Dashboard 11.0.0-preview.3

Built against **Zonit.Extensions 11.0.0-preview.4**. Use this version with Zonit.Extensions preview.3 or later:
earlier Dashboard previews bring in `Zonit.Extensions.Website.MudBlazor`, the old name of
`Zonit.Extensions.MudBlazor`, and an application then gets both.

- No change to the Dashboard's own API.
- The AI assistant guides are installed again: the .NET 11 SDK had replaced the file that installs them in preview.1.
  A parallel build that holds one of them open no longer fails.
- Raise Zonit.Extensions and Zonit.Dashboard together. The steps for Zonit.Extensions are in
  `.zonit/extensions/core/upgrading.md`.
