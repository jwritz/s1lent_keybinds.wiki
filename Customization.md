## How to add keybinds/commands
See `config.lua` for examples

## How to open keybinds/commands menu
Use command `/keybinds` or `/commands` to open the keybinds/commands menu

## Color Customization (Advanced)

1. Git clone the [GitHub Repo](https://github.com/jwritz/s1lent_keybinds)
2. Modify the css file to the desired colors
    * File location: `src_html/src/css/index.css`
    * Available colors and shades: See [Tailwind CSS Documentation](https://tailwindcss.com/docs/background-color#app)

3. Build for production in `src_html` using `npm run build` (See README in src_html)
4. Move `src_html/dist/index.html` to the `s1lent_keybinds/client` directory