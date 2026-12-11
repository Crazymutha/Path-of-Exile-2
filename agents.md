# Repository guidance

- Keep changes focused on Path of Exile 2 item filters and their documentation.
- Preserve existing filter behavior unless a requested update or confirmed game change requires otherwise.
- Use exact item class and base type names supported by the current game. Check the in-game parser or authoritative references when uncertain.
- Keep filter syntax and indentation consistent with the surrounding rules. Do not silently add class names that may not exist.
- Update `README.md` when installation or repository usage changes.
- Keep `.gitignore`'s allowlist intact: track `.filter` files, `README.md`, `agents.md`, and `.gitignore`; leave other local game files and folders untracked.
- Avoid editing game configuration, save data, screenshots, or other local files unless specifically requested.
