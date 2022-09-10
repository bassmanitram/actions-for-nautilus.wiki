# An advanced example
Another missing feature from at least POP OS is the old feature of being able to execute the `meld` comparison tool on a multi-select, or being able to save off a single selection and compare to it later.

A4N to the rescue again! And this _really_ shows off the "no script required" features of the extension.

Copy this into your `~/.local/share/actions-for-nautilus/config.json` file, after the last entry in the top-level `actions` array:

```
, {
        "type": "menu",
        "label": "Compare...",
        "actions": [{
            "type": "command",
            "label": "Compare later...",
            "command_line": "echo -n %f > /tmp/${USER}-a4n-compare-later.txt",
            "use_shell": true,
            "max_items": 1,
            "filetypes": ["standard"]
        }, {
            "type": "command",
            "label": "Compare",
            "command_line": "meld %F",
            "min_items": 2,
            "max_items": 2,
            "filetypes": ["standard"]
        }, {
            "type": "command",
            "label": "Compare to previous",
            "command_line": "if [ -e /tmp/${USER}-a4n-compare-later.txt ]; then meld %f \"$(cat /tmp/${USER}-a4n-compare-later.txt)\"; else zenity --title \"Cannot compare\" --error --text \"No previously saved selection\"; fi ",
            "use_shell": true,
            "max_items": 1,
            "filetypes": ["standard"]
        }]
    }

```

You may need to make your config file look a little more friendly before doing that - I suggest [JSON Lint](https://jsonlint.com/) to help you with that.

_Note_ obviously you must install the `meld` comparison tool for this to work - but, of course, you can adapt it to your preferred UI comparison tool - e.g. `xxdiff`.

