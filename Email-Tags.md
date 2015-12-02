## Pseudo-variable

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

## Variable Pairs
The above example code allows simple variables to be replaced. What if you would like an entire block of variables to be repeated, with each iteration containing new values?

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
In the above code you’ll notice a pair of variables: {blog_entries} data... {/blog_entries}. In a case like this, the entire chunk of data between these pairs would be repeated multiple times, corresponding to the number of rows in the “blog_entries” element of the parameters array.

Parsing variable pairs is done using the identical code shown above to parse single variables, except, you will add a multi-dimensional array corresponding to your variable pair data. Consider this example

```php
$data = array(
        'blog_title'   => 'My Blog Title',
        'blog_heading' => 'My Blog Heading',
        'blog_entries' => array(
                array('title' => 'Title 1', 'body' => 'Body 1'),
                array('title' => 'Title 2', 'body' => 'Body 2'),
                array('title' => 'Title 3', 'body' => 'Body 3'),
                array('title' => 'Title 4', 'body' => 'Body 4'),
                array('title' => 'Title 5', 'body' => 'Body 5')
        )
);
```

## Usage Notes
If you include substitution parameters that are not referenced in your template, they are ignored:

```php
// 'Hello, {firstname} {lastname}';
$data = array(
        'title' => 'Mr',
        'firstname' => 'John',
        'lastname' => 'Doe'
);

// Result: Hello, John Doe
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
