Similar to userstyles.org (USO), you can define some optional advanced options for user selection.

# Summary

Advanced options are stored in the style's `advanced` key, divided into four types: text, color, dropdown, image. CSS with optional options will be stored in the style's `advanced.css`.

In order to minimize the workload of the developer, as same as USO, CSS uses `/*[[name]]*/` to represent the corresponding advanced options. The name only supports English letters, numbers, underscores, and "-" symbols.

# USER.CSS representation

Each advanced option starts with `@advanced`, followed by type, name, and display name. If the type is Text or Color, the next is default value. Otherwise is the options.

Dropdown type of each option are the name, display name, code, code to `<<<EOT` at the beginning, to `EOT;` end.

Each option for the Image type is the name, the display name, the address, the address begins with double quotation marks, and the double quotation marks ends.

The empty characters (such as spaces, tabs, newlines) before `<<<EOT` and after `EOT;` will be ignored.

For example:

```
@advanced text a_text "A Text" "SomeWords"
@advanced color a_color "A Color" #ffffff;
@advanced dropdown browser "Your browser" <<<EOF
	fx "Firefox" <<<EOT
color: red; EOT;
	cr "Chrome" <<<EOT
color: green; EOT;
EOF;
@advanced image background "Page background" <<<EOF
	bg_1 "Background 1" "http://example.com/example.jpg"
	bg_2 "Background 2" "http://example.com/photo.php?id=_A_IMAGE_ID_"
EOF;
```

# Type description

## Text

Text is plain text

## Color

Color is a Hex form of color, such as `#000000`

## Dropdown

Dropdown is a drop-down list that allows you to apply different code to a style when it is different

## Image

Image for the picture, the style of the author can enter some of the pre-defined picture address (support data uri form), and the user can also choose pictures or fill in the picture address

# Example

Type is `color`, name is `a_color`, display name is "link color"

```css
a {
	color: /*[[a_color]]*/;
}
```