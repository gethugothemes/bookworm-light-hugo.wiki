### Site configuration

You will see a `config.toml` file in the `exampleSite` folder. Which gives you the ability to configure your site, such as changing `logo`, `primary-color`, or `customize navigation`.

### Default configuration

##### Changing site title
```toml
title = "Bookworm - Personal Blog Template"
```

##### Changing logo and logo-height
```toml
logo = "images/logo.png"
logo_height = "35px"
```

##### Changing Favicon
```toml
favicon = "images/favicon.png"
```

##### Enable/Disable Preloader
```toml
# Preloader
[params.preloader]
enable = false  #you can enable/disable by set the enable value to true/false
preloader = "" # use jpg, png, svg or gif format.
```

##### Enable/Disable Search option
```toml
# Search
search = true  #you can enable/disable by set the search value to true/false
```

##### Changing Contact form action
```toml
# Contact form action
contact_form_action = "#"  #contact form works with https://formspree.io
```

##### Changing Copyright
```toml
# Copyright
copyright = "Designed & Developed By [Gethugothemes](https://gethugothemes.com/)"
```

##### Enable/Disable Instagram feed
```toml
# Instagram feed
[params.instafeed]
enable = false  #you can enable/disable by set the enable value to true/false
instagram_user = "bookworm"
access_token = "IGQVJYeUk4YWNIY1h4OWZANeS1wRHZARdjJ5QmdueXN2RFR6NF9iYUtfcGp1..........."
```

##### Enable/Disable E-mail Subscription
```toml
# Subscription
[params.subscription]
enable = true  #you can enable/disable by set the enable value to true/false
# mailchimp subsciption
mailchimp_form_action = "https://gmail.us4.list-manage.com/subscribe/post?u=463ee87cad&amp;id=a0a2c6d074"  #replace this url with yours
mailchimp_form_name = "b_463ee871f45d2d93748e77cad_a0a2c6d074"  #replace this code with yours
title = "Subscribe for our monthly newsletter."
input_placeholder = "Enter your email"
```

##### Changing Social Icons
You will find all icon class name here [Line-Awesome](https://icons8.com/line-awesome/)
```toml
# Social Icons
[[params.social]]
url = "https://www.facebook.com/"
icon = "lab la-facebook-f"

[[params.social]]
url = "https://www.twitter.com/"
icon = "lab la-twitter"
```

### Navigation

Navigation is a loop item, so you can add more menu items by copying its loop, or you can remove it also.

Navigation loop starts with `[[menu.main]]` heading.

 * `name` is for the navigation item name.
 * `URL` is for the page URL, just give the page name here, it will automatically add the base URL from your site. like if you want to give the about page URL here, just type `URL = about`.
 * `weight` is for your navigation sorting, the smaller number weight will show first.
 * For `dropdown menu` you need to add another attribute called `hasChildren = true` and remove `URL`. then give 1 tab space for understanding Hugo that is a children's menu item. Then copy and paste this `[[menu.main]]` again, then give the `parent =` attribute here. parent name should be the dropdown item name, then give the page `name` and `URL`.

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

We used many third-party plugins to build a theme, such as `bootstrap`, `jQuery`, `icon pack` etc. To maintain plugins easily, we build a custom loop, so the user can easily understand which plugins we used, or add more plugins in this loop.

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

---

### Quick Links
-   **[Installation](./installation)**
-   **[Configuration](./configuration)**
-   **[Maintain Pages](./Maintain-Pages)**