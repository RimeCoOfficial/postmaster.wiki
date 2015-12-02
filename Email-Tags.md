## 
Simple text substitution for pseudo-variables contained within your HTML files. It can parse simple variables or variable tag pairs.

Pseudo-variable names are enclosed in braces, like this:

```html
<html>
        <head>
                <title>{blog_title}</title>
        </head>
        <body>
                <h3>{blog_heading}</h3>

        {blog_entries}
                <h5>{title}</h5>
                <p>{body}</p>
        {/blog_entries}

        </body>
</html>
```

## System Vars
Vars | Description | Example
--- | --- | ---
`_subject` | |
`_to_email` | | |
`_to_name` | | |
`_reply_to_email` | | |
`_reply_to_name` | | |
`_tumblr_post_link` | | |
`_unsubscribe_link` | Unsubscribe link | |
`_web_version_link` | Web version link | |
`_current_day` | A full textual representation of the day of the week | *Sunday* through *Saturday* |
`_current_day_number` | Numeric representation of the day of the week | *1* (for Monday) through *7* (for Sunday) |
`_current_date` | Day of the month | *1* to *31* |
`_current_month` | Full textual representation of the month | *January* through *December* |
`_current_month_number` | Numerical representation of the month | *1* through *12* |
`_current_year` | Full numeric representation of the year, 4 digits |  *1999* or *2003* |
