# WordPress Developer Interview Questions – 3 Months Experience

For a candidate who has been learning WordPress for **3 months**, I would focus on practical knowledge, fundamentals, problem-solving, and understanding of the work they have already completed.

You should not expect advanced WordPress development, OOP, REST API, or complex plugin development at this stage.

**Recommended interview duration:** 45–60 minutes.

---

## 1. WordPress Fundamentals

| No. | Interview Question | Expected Answer |
|---|---|---|
| 1 | What is WordPress? | An open-source CMS built using PHP and MySQL. |
| 2 | What is the difference between a post and a page? | Posts are generally chronological content; pages are for static content. |
| 3 | What is a custom post type? | A custom content type, such as projects, events or products. |
| 4 | What is the difference between a theme and a plugin? | Themes control presentation; plugins add functionality. |
| 5 | What is `wp-config.php`? | A configuration file containing database credentials and other settings. |
| 6 | What is a permalink? | The permanent URL of a post or page. |
| 7 | What are the main WordPress folders? | `wp-admin`, `wp-content`, `wp-includes`. |
| 8 | What are WordPress user roles? | Administrator, Editor, Author, Contributor and Subscriber. |
| 9 | Where are WordPress posts stored? | In the `wp_posts` database table. |
| 10 | What is the difference between a local and a live website? | Local runs on a development environment; live is publicly accessible. |

---

## 2. Classic Theme Development

Since the candidate has created a fresh classic theme, ask these questions in detail.

### Basic questions

1. What are the minimum required files for a classic WordPress theme?
2. What is the purpose of `style.css`?
3. What is the purpose of `index.php`?
4. What is `functions.php`?
5. What is the difference between `header.php` and `footer.php`?
6. How do you include a header and footer in a template?
7. How do you enqueue CSS and JavaScript files?
8. Why should we use `wp_enqueue_style()` instead of directly adding a `<link>` tag?
9. What is `get_template_part()`?
10. What is the WordPress Loop?

### Expected answers for important questions

**Minimum required classic theme files:**

```text
my-theme/
├── style.css
└── index.php
```

**Including header and footer:**

```php
<?php get_header(); ?>

<?php get_footer(); ?>
```

**WordPress Loop:**

```php
<?php if ( have_posts() ) : ?>

    <?php while ( have_posts() ) : the_post(); ?>

        <h2><?php the_title(); ?></h2>

        <?php the_content(); ?>

    <?php endwhile; ?>

<?php endif; ?>
```

### Follow-up questions

- What does `wp_head()` do?
- What does `wp_footer()` do?
- What is `body_class()`?
- How do you register a navigation menu?
- How do you enable featured images?
- What is the difference between `get_the_title()` and `the_title()`?

---

## 3. Child Theme and Template Override

These questions are especially important because the candidate has already worked on child themes.

| Question | Expected knowledge |
|---|---|
| What is a child theme? | A theme that inherits functionality and templates from a parent theme. |
| Why do we use a child theme? | To customize a theme without directly modifying the parent theme. |
| How do you create a child theme? | Create a theme folder with the required files and parent theme reference. |
| What is the `Template` property in `style.css`? | The parent theme's directory name. |
| What happens when the parent theme is updated? | Child theme files generally remain intact. |
| Can a child theme override a parent theme template? | Yes, by using the corresponding template file at the same relative path. |
| Can a child theme override `functions.php`? | It loads in addition to the parent's `functions.php`, rather than replacing it. |
| How do you enqueue parent and child theme styles? | Using WordPress enqueue functions with appropriate dependencies. |

### Practical questions

1. Show me how you created your child theme.
2. Write the required header information for a child theme's `style.css`.
3. If the parent theme contains `single.php`, how would you customize it?
4. If the parent theme contains a template inside `template-parts/`, how would you override it?
5. What problems might occur after updating the parent theme?

**Expected child theme example:**

```css
/*
Theme Name: My Child Theme
Template: parent-theme-folder
Version: 1.0
*/
```

---

## 4. WordPress Template Hierarchy

Ask the candidate to explain how WordPress selects a template.

### Questions

1. What is the WordPress template hierarchy?
2. Which template is used to display a single blog post?
3. Which template is used to display a static page?
4. Which template is used for category archives?
5. Which template is used for search results?
6. Which template is used for a 404 page?
7. What is the difference between `front-page.php` and `home.php`?
8. How do you create a custom template for a specific page?
9. How do you create a template for a custom post type?
10. What happens if a specific template file does not exist?

### Expected basic answers

| Purpose | Template |
|---|---|
| Single blog post | `single.php` |
| Static page | `page.php` |
| Category archive | `category.php` |
| Search results | `search.php` |
| 404 page | `404.php` |
| Front page | `front-page.php` |
| Blog posts index | `home.php` |
| Custom post type single | `single-{post_type}.php` |
| Custom post type archive | `archive-{post_type}.php` |
| Final fallback | `index.php` |

**Scenario question:**

> You have `index.php`, `single.php`, and `single-project.php`. Which file will WordPress load for a single project?

Expected answer: `single-project.php`, assuming the custom post type slug is `project`.

---

## 5. HTML to WordPress Classic Theme Conversion

This is one of the most important sections for this candidate.

### Interview questions

1. How do you convert a static HTML website into a WordPress theme?
2. How do you divide an HTML file into WordPress template files?
3. How do you load CSS and JavaScript assets?
4. How do you replace a static HTML navigation menu with a dynamic WordPress menu?
5. How do you make a static banner dynamic?
6. How do you make a static image dynamic?
7. How do you display the latest five blog posts?
8. How do you create a dynamic footer?
9. How do you get the theme directory URL?
10. How do you make website content editable from the WordPress admin?

### Code-based questions

**Question 1:** How would you convert this static image into a dynamic theme asset?

```html
<img src="assets/images/logo.png">
```

Expected answer:

```php
<img src="<?php echo esc_url( get_theme_file_uri( 'assets/images/logo.png' ) ); ?>">
```

**Question 2:** How would you replace this static heading with a dynamic page title?

```html
<h1>About Us</h1>
```

Expected answer:

```php
<h1><?php the_title(); ?></h1>
```

**Question 3:** How would you display the page content?

```php
<?php the_content(); ?>
```

**Question 4:** How would you display the website name dynamically?

```php
<?php bloginfo( 'name' ); ?>
```

---

## 6. ACF and SCF Plugins

Assuming SCF refers to Secure Custom Fields, ask questions about both plugins and their practical usage.

### Basic questions

1. What is ACF?
2. What is SCF?
3. Why do we use custom fields?
4. What is a field group?
5. What is a location rule?
6. What is the difference between a field name and a field label?
7. How do you retrieve a custom field value?
8. What is the difference between `get_field()` and `the_field()`?
9. What is a repeater field?
10. What is an options page?
11. How do you display an image using a custom field?
12. How do you display custom fields for a specific post?

### Expected code

**Retrieve a field:**

```php
<?php
$heading = get_field( 'hero_heading' );

if ( $heading ) {
    echo esc_html( $heading );
}
?>
```

**Display a field directly:**

```php
<?php the_field( 'hero_heading' ); ?>
```

**Retrieve a field from a specific post:**

```php
<?php
$value = get_field( 'field_name', 123 );
?>
```

### Scenario-based questions

**Question 1:** You have a homepage hero section containing a heading, description, image and button. How would you make everything editable from the admin panel?

Expected approach:

- Create an ACF/SCF field group.
- Add appropriate text, textarea, image and link fields.
- Set the location rule.
- Retrieve and display the fields in the template.

**Question 2:** A custom field is not displaying on the frontend. How would you debug it?

Expected points:

- Check the field name.
- Check the field group location rules.
- Check whether the field has a saved value.
- Check the current post ID.
- Check whether the plugin is active.
- Check the template code.

**Question 3:** How would you create a dynamic team members section without hardcoding the HTML?

Look for an explanation involving repeatable fields, where available, or a custom post type.

---

## 7. Gutenberg / Block Editor

1. What is Gutenberg?
2. What is a block in WordPress?
3. What is the difference between a block and a widget?
4. What are reusable blocks or synced patterns?
5. What are block patterns?
6. What is the difference between a classic theme and a block theme?
7. Can we use the block editor with a classic theme?
8. How do you add custom CSS classes to a block?
9. How do you create a multi-column layout?
10. How do you enable editor support for custom post types?
11. What is the difference between a block pattern and a template?
12. What is the purpose of `theme.json`?

### Practical questions

- How would you create a page using only the block editor?
- How would you create a reusable call-to-action section?
- How would you create a responsive three-column section?
- How would you add custom styling to a Gutenberg block?

---

## 8. Elementor Page Builder

### Basic questions

1. What is Elementor?
2. What is the difference between Elementor Free and Pro?
3. What is a container in Elementor?
4. What is the difference between a container and a widget?
5. How do you create a responsive layout?
6. How do you reuse a section across multiple pages?
7. How do you create a header and footer using Elementor?
8. What are dynamic tags?
9. How do you display ACF fields in Elementor?
10. What is the Elementor Theme Builder?
11. What is the difference between Elementor Canvas and Full Width?
12. How do you add custom CSS in Elementor?
13. How do you troubleshoot an Elementor editor that is not loading?

### Scenario-based questions

**Question 1:** A client wants the same header on every page. How would you implement it?

**Question 2:** A desktop layout looks good, but the mobile layout is broken. How would you fix it?

**Question 3:** How would you create a dynamic single-project page using Elementor Pro and ACF?

**Question 4:** How would you create a custom design for all blog posts without editing every post individually?

---

## 9. PHP Basics

For a three-month candidate, focus on practical PHP knowledge rather than advanced programming.

### Basic questions

1. What is PHP?
2. What is the difference between `echo` and `print`?
3. What is a variable in PHP?
4. What are the different PHP data types?
5. What is an array?
6. What is the difference between an indexed and associative array?
7. What is a function?
8. What is the difference between `if`, `else` and `elseif`?
9. What is the difference between `for`, `while` and `foreach`?
10. What is the difference between `==` and `===`?
11. What is the difference between `isset()` and `empty()`?
12. What is the difference between `include` and `require`?
13. What is a constant?
14. What is string concatenation in PHP?
15. What is the difference between local and global variables?

### Small coding questions

**Question 1:** Write a PHP function that returns the sum of two numbers.

```php
function add_numbers( $a, $b ) {
    return $a + $b;
}
```

**Question 2:** Loop through an array of names and print each name.

```php
$names = array( 'John', 'David', 'Alex' );

foreach ( $names as $name ) {
    echo $name;
}
```

**Question 3:** Display a message if a variable is not empty.

```php
if ( ! empty( $heading ) ) {
    echo esc_html( $heading );
}
```

**Question 4:** What will be the output?

```php
$a = 10;
$b = 5;

echo $a + $b;
```

**Question 5:** What will be the output?

```php
$name = "WordPress";

echo "Hello " . $name;
```

---

## 10. WordPress Hooks – Actions and Filters

These are important fundamentals for a junior WordPress developer.

1. What are WordPress hooks?
2. What is the difference between an action and a filter?
3. What is `add_action()`?
4. What is `add_filter()`?
5. What is hook priority?
6. Where do we normally register theme functionality?
7. What is the `init` hook?
8. What is `wp_enqueue_scripts`?
9. How do you register a navigation menu?
10. How do you register a custom post type?

### Expected example

```php
function mytheme_setup() {

    add_theme_support( 'post-thumbnails' );

    register_nav_menus( array(
        'primary' => 'Primary Menu',
    ) );

}

add_action( 'after_setup_theme', 'mytheme_setup' );
```

### Most important question

> Explain the difference between an action and a filter with a simple example.

Expected answer:

- **Action:** Performs an operation at a particular point.
- **Filter:** Receives a value, modifies it and returns it.

---

## 11. Local WordPress Installation

1. How do you install WordPress locally?
2. Which local development software have you used?
3. What is a web server?
4. What is MySQL?
5. What is PHP's role in WordPress?
6. How do you create a database?
7. How do you configure `wp-config.php`?
8. What is `localhost`?
9. How do you access the WordPress admin panel?
10. How do you migrate a local website to a live server?
11. What is the difference between a local database and a live database?
12. How do you enable WordPress debugging?

### Debugging question

**How do you enable debugging in WordPress?**

Expected answer:

```php
define( 'WP_DEBUG', true );
define( 'WP_DEBUG_LOG', true );
define( 'WP_DEBUG_DISPLAY', false );
```

Ask where the debug log is stored.

Expected answer:

```text
wp-content/debug.log
```

---

## 12. WordPress Database Basics

1. Which database does WordPress use?
2. What is a database table?
3. What is the purpose of the `wp_posts` table?
4. What is the purpose of the `wp_postmeta` table?
5. Where are WordPress users stored?
6. Where are WordPress settings stored?
7. Where are ACF custom field values normally stored for posts?
8. What is a database prefix?
9. What is a database backup?
10. What is the difference between files and a database?

### Expected basic knowledge

| Database table | Purpose |
|---|---|
| `wp_posts` | Posts, pages and custom post types |
| `wp_postmeta` | Post custom fields and metadata |
| `wp_users` | User accounts |
| `wp_usermeta` | User metadata |
| `wp_options` | Website settings |
| `wp_terms` | Taxonomy terms |

---

## 13. Basic WordPress Security

Even a beginner should understand basic security practices.

1. Why should we not edit WordPress core files?
2. Why should we not hardcode database credentials in theme files?
3. What is sanitization?
4. What is escaping?
5. What is the difference between sanitization and escaping?
6. What is `esc_html()`?
7. What is `esc_url()`?
8. Why should plugins and themes be updated?
9. Why should we take a backup before updating a live website?
10. What is a WordPress nonce? (Bonus question.)

---

## 14. Debugging and Problem-Solving Questions

These questions will help you determine whether the candidate actually understands development or is simply following tutorials.

### Scenario 1

**Your WordPress website is showing a blank white screen. What will you do?**

Expected approach:

- Enable debugging in the local or staging environment.
- Check PHP error logs.
- Identify the error.
- Check recent theme or plugin changes.
- Isolate the problematic code or plugin.

### Scenario 2

**Your CSS changes are not reflecting on the website. What will you check?**

Expected approach:

- Browser cache.
- WordPress cache.
- Correct CSS file path.
- CSS specificity.
- Browser developer tools.
- Whether the stylesheet is enqueued.

### Scenario 3

**After activating a plugin, the website stops working. What will you do?**

Expected approach:

- Deactivate the problematic plugin.
- Check error logs.
- Check plugin compatibility.
- Test for conflicts on staging.

### Scenario 4

**Your ACF image field is returning an array instead of an image URL. What will you do?**

Expected answer:

Check the field's return format and access the appropriate array value, such as the image URL.

### Scenario 5

**A client wants to change homepage content without touching the code. How would you implement it?**

Expected answer:

Use custom fields, the block editor, or Elementor depending on the project requirements.

### Scenario 6

**A parent theme update has removed your customizations. Why did this happen?**

Expected answer:

The customizations were made directly in the parent theme instead of using a child theme or another appropriate customization method.

---

# 15. Basic WP-CLI Questions (Optional)

Since WP-CLI is a slightly more advanced topic, you can keep this as a bonus section.

1. What is WP-CLI?
2. Why do we use WP-CLI?
3. How do you check the WordPress version?
4. How do you list installed plugins?
5. How do you activate a plugin?
6. How do you list installed themes?
7. How do you export a database?
8. How do you clear the WordPress cache?
9. How do you perform a search and replace?
10. Why should you use `--dry-run` before a search and replace?

### Expected commands

```bash
wp --info

wp core version

wp plugin list

wp plugin activate plugin-name

wp theme list

wp db export backup.sql

wp cache flush

wp search-replace 'old-url' 'new-url' --dry-run
```

Do not make WP-CLI mandatory if the candidate has not learned it yet.

---

# 16. Questions About His Own Projects

**This is the most important section of the interview.**

Ask the candidate to open the actual projects he has developed.

1. Explain your latest WordPress project from start to finish.
2. Which parts of this project did you develop yourself?
3. Why did you choose a classic theme instead of Elementor?
4. Show me your theme folder structure.
5. Show me your `functions.php` file.
6. Explain how you converted the HTML into WordPress.
7. Show me how you made the homepage dynamic.
8. Show me how you configured ACF or SCF.
9. Explain one template override you implemented.
10. What was the most difficult problem you faced?
11. How did you solve that problem?
12. If you rebuilt this project today, what would you improve?
13. Which parts did you complete using documentation, tutorials or AI?
14. Can you modify one feature in front of me without following a tutorial?

The last question is particularly useful for checking practical understanding.

---

# 17. Practical Interview Test

I would recommend giving the candidate a **30–45 minute practical task** instead of relying entirely on theoretical questions.

## Task 1: Create a Basic WordPress Theme

**Difficulty:** Beginner  
**Time:** 15–20 minutes

Ask the candidate to create a classic theme with:

- `style.css`
- `index.php`
- `functions.php`
- `header.php`
- `footer.php`
- `page.php`
- `single.php`

Requirements:

- Register a navigation menu.
- Enqueue a CSS file.
- Display the website name.
- Display dynamic page content.
- Enable featured images.

---

## Task 2: Dynamic Hero Section

**Difficulty:** Beginner  
**Time:** 15 minutes

Give the candidate this HTML:

```html
<section class="hero">

    <h1>Welcome to Our Website</h1>

    <p>We provide the best services.</p>

    <a href="/contact">Contact Us</a>

    <img src="banner.jpg" alt="Banner">

</section>
```

Ask him to make the following fields editable using ACF or SCF:

- Hero heading
- Hero description
- Button text
- Button URL
- Banner image

Check whether he can create the fields, retrieve their values, and display them correctly.

---

## Task 3: Child Theme Override

**Difficulty:** Beginner  
**Time:** 10–15 minutes

Ask the candidate to:

1. Create a child theme.
2. Activate the child theme.
3. Override the parent theme's `single.php`.
4. Add a custom heading.
5. Add a custom stylesheet.
6. Explain why the parent theme should not be modified directly.

---

## Task 4: Elementor or Gutenberg

**Difficulty:** Beginner  
**Time:** 15–20 minutes

Ask the candidate to create a responsive landing page containing:

- Header
- Hero section
- Three service cards
- About section
- Call-to-action section
- Footer

Check:

- Layout accuracy
- Responsive design
- Proper spacing
- Reusability
- Content editing
- Understanding of the builder

---

# 18. Top 25 Must-Ask Interview Questions

If you have limited time, these are the questions I would prioritize.

1. What is WordPress, and how does it work?
2. What is the difference between a theme and a plugin?
3. What are the minimum required files for a classic theme?
4. What is the purpose of `functions.php`?
5. What is the WordPress Loop?
6. What is the template hierarchy?
7. What is the difference between `home.php` and `front-page.php`?
8. How do you enqueue CSS and JavaScript?
9. What are `wp_head()` and `wp_footer()`?
10. What is a child theme?
11. How do you override a parent theme template?
12. How do you convert HTML into a WordPress theme?
13. What is ACF?
14. What is SCF?
15. What is the difference between `get_field()` and `the_field()`?
16. How do you make a static section dynamic?
17. What is a custom post type?
18. What is the difference between an action and a filter?
19. What is the difference between `echo` and `return`?
20. How does a PHP `foreach` loop work?
21. What is the difference between Gutenberg and Elementor?
22. How do you install WordPress locally?
23. How do you enable WordPress debugging?
24. How would you troubleshoot a broken website?
25. Explain one WordPress project you developed independently.

---

# 19. Interview Evaluation Scorecard

You can evaluate the candidate out of 100 marks.

| Skill | Marks |
|---|---:|
| WordPress fundamentals | 10 |
| Classic theme development | 15 |
| Child theme and template overrides | 10 |
| HTML to WordPress conversion | 15 |
| ACF / SCF | 10 |
| Gutenberg | 5 |
| Elementor | 5 |
| PHP basics | 10 |
| Debugging and problem-solving | 10 |
| Practical project understanding | 10 |
| **Total** | **100** |

### Suggested evaluation criteria

| Score | Evaluation |
|---|---|
| 85–100 | Excellent for 3 months of experience |
| 70–84 | Good junior-level candidate |
| 55–69 | Average beginner, needs mentoring |
| 40–54 | Weak fundamentals, needs more practice |
| Below 40 | Needs additional foundational training |

---

# 20. What You Should Expect After 3 Months

### Must know

- WordPress installation
- WordPress folder structure
- Classic theme development
- Child theme creation
- Template hierarchy
- Template overrides
- HTML to WordPress conversion
- Basic PHP
- WordPress Loop
- CSS and JavaScript enqueuing
- ACF/SCF custom fields
- Elementor basics
- Gutenberg basics
- Basic debugging
- Responsive design

### Good to know

- Custom post types
- Custom taxonomies
- Actions and filters
- Basic SQL
- Git basics
- WP-CLI basics
- Website migration
- Basic security practices

### Not mandatory at this stage

- Advanced PHP and OOP
- Custom plugin architecture
- Advanced REST API development
- React development
- Gutenberg custom block development
- Advanced database queries
- Server administration
- Advanced performance optimization
