# Bloop
Welcome to bloop! A scriptable scratchpad for developers!

## Getting Started
1. ### Installing custom scripts

All custom scripts go to your documents directory, inside a folder called bloop. Check [this](https://docs.rs/dirs-next/2.0.0/dirs_next/fn.document_dir.html) for the exact location your OS.

> Check [boop's repository](https://github.com/IvanMathy/Boop/tree/main/Scripts) for more scripts!

To write your own scripts, you should be able to use the inbuilt "New Boop Script" to be able to get the boilerplate going. An editorObj is passed to the main function, you can use the [several apis](https://github.com/Blakeinstein/Bloop/blob/master/src/web/js/components/editorObj.ts) it provides in your scripts. 

> Read [boop's documentation](https://github.com/IvanMathy/Boop/blob/main/Boop/Documentation/CustomScripts.md) for more info.

2. ### Changing config.

Clicking on the setting cog in the top right corner of the app, should open `config.toml` in your preferred text editor. If not you can find the config file in your config directory. Check [this](https://docs.rs/dirs-next/2.0.0/dirs_next/fn.config_dir.html) for the exact location for your OS.

3. ### Custom themes

Bloop now supports custom themes! To set one up, you want to copy the css file for your theme in a `themes` folder inside your config folder (where config.toml exists). Your config folder would then looks like this
```bash
.config/
    bloop/
        themes/
            themeFile.css
        config.toml
```
to actually get bloop to load your css, you want to set the custom_css property in your config to the name of your theme file.
```toml
[global]
custom_css = "themeFile"
```
> NOTE: The name you set in the config should match the name of your css. I.E. if your theme is called dracula.css, then you would set `custom_css = "dracula"`
> NOTE: Imports are currently not supported, you probably would want to convert url imports to base64. This is planned however, until its implemented in tauri itself

## FAQ
1. I can't resize the window on windows?

This is an issue in the frameless implementation of tauri. It has been fixed, and I am just waiting for a release to merge it with bloop.

2. Editor is not autofocused

This is also an issue in tauri, and has been fixed. Also waiting for a release for this one.

3. I found a problem, or have a suggestion!

Create an [issue](https://github.com/Blakeinstein/Bloop/issues)




