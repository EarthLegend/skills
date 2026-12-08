---
name: show-imagery
description: Show Legend Geo imagery (chips, a change's before and after, a delivered image) in an artifact or report page. Use before writing any page that should display Geo imagery.
---

# Showing Geo imagery in an artifact

An artifact can't load outside images, so a tiler URL in `<img src>` shows nothing. Have the
page fetch chips from Geo itself, with the viewer's own Geo connection:

- Declare the Geo connector in the artifact's `mcp` capability, listing the tools the page
  calls: `imagery_view` (an observation's chip, or a delivered image),
  `imagery_compare` (a change's two chips), `imagery_get` (the newest
  observation at a point).
- In the page, `const mcp = await claude.use("mcp")`, then
  `mcp.callTool(geo, "imagery_view", {node})` with an observation's `node` id, or
  `{item}` with a delivery's `stac_item`, where `geo` is the Geo connector's display name.
  Each `image` block in the result's `content` draws as
  `data:${block.mimeType};base64,${block.data}`. `imagery_compare` takes `{change}`, a
  change's id, and returns before, then after. `structuredContent` has the image's
  `collection`, `observed` date and `bounds`.
- The viewer allows Geo for the page once, on its first call. For a viewer without Geo,
  `claude.use("mcp")` resolves `null` or the call rejects with `server_not_connected`: put
  this where the image would be: "To see this image, you need
  [Legend Geo](https://geo.legend.earth/mcp/docs) installed. To install it, find Legend Geo in
  Claude's directory, or add a custom connector in Claude's settings with the URL
  `https://geo.legend.earth/mcp`."
