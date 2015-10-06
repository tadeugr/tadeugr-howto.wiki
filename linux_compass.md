Linux - How to install and use compass
-----------

Install compass
-----------

```
$ gem install compass
```

Compass watch
-----------

```
$ cd PATH_TO_config.rb_FOLDER
$ compass watch
```

Sample of config.rb file (Magento)
-----------

```
# note: this should never truly be refernced since we are using relative assets
http_path = "/skin/frontend/tm_themes/theme000/scss"
add_import_path "../../../rwd/default/scss"
css_dir = "../css"
sass_dir = "/"
images_dir = "../images"
javascripts_dir = "../js"
relative_assets = true

line_comments = false
relative_assets = false
disable_warnings = true


output_style = :compressed
environment = :development

# output_style = :nested
# environment = :production

#sourcemap = true
```