### Run theme locally
The basic process of setting up local development is roughly the same in every theme:

 1. Open a command prompt on the theme folder. (unpacked zip folder/themes/theme folder)
 2. Run `cd exampleSite/`on command line to navigate the exampleSite folder.
 3. Then run `hugo server --themesDir ../..` to serve this theme on your localhost.
 4. Open your browser to your local server's address. (i.e. open Chrome to `localhost:1313`)
 5. Edit source files and preview changes instantly with live reload.

 
> Now that you've got your theme running and understand the compiling process, let's discuss the proper ways to edit and customize your theme. You can directly customize your template from the source file. For a better experience, open the whole theme folder with a text-editor or IDE (i.e. [Visual Studio Code](https://code.visualstudio.com/)).

### Site configuration

You will see a `config.toml` file in the `exampleSite` folder. Which gives you the ability to configure your site, such as `changing logo`, `changing primary-color` or `customize navigation`.

### Navigation

Navigation is a loop item, so you can add more menu items by copying its loop, or you can remove it also.

Navigation loop starts with `[[menu.main]]` heading.

 * `name` is for the navigation item name.
 * `URL` is for the page URL, just give the page name here, it will automatically add the base URL from your site. like if you want to give the about page URL here, just type `URL = about`.
 * `weight` is for your navigation sorting, the smaller number weight will show first.
 * For `dropdown menu` you need to add another attribute called `hasChildren = true` and remove `URL`. then give 1 tab space for understanding Hugo that is a children menu item. Then copy and paste this `[[menu.main]]` again, then give the `parent =` attribute here. parent name should be the dropdown item name, then give the page `name` and `URL`.

```toml
# regular menu
[[menu.main]]
weight = 1
url = "/"
name = "Home"

# dropdown menu
[[menu.main]]
weight = 5
url = "#"
name = "Pages"
hasChildren = true

  [[menu.main]]
  parent = "Pages"
  weight = 1
  url = "author/"
  name = "Author"
```

### Colors and Font

When someone buys a theme, they usually change the theme default colors, someone also changes the fonts.

You will see a `config.toml` file in the `exampleSite` folder. Which gives you the ability to configure your site, such as `changing primary-color` or `font-family`.

```toml
[params.variables]
font_primary = "Mulish"
dark = "#152035"
gray = "#747577"
light = "#FAFAFA"
color_primary = "#01AD9F"
```

### Plugins

We used many third-party plugins to build a theme, such as `bootstrap`, `jQuery`, `icon pack` etc. For maintain plugins easily, we build a custom loop, so the user can easily understand which plugins we used, or add more plugins in this loop.

##### CSS plugins loop item
```toml
# css plugins
[[params.plugins.css]]
link = "plugins/bootstrap/bootstrap.min.css"
```

##### JS plugins loop item
```toml
# js plugins
[[params.plugins.js]]
link = "plugins/bootstrap/bootstrap.min.js"
```