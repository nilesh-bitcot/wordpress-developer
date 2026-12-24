# WordPress Developer – Practical Interview Projects

**Experience level:** 3 months  
**Purpose:** Test practical knowledge, independent development, problem-solving, and understanding of WordPress.

Below are **21 small projects divided into 7 categories**, with 3 project options for each category.

You can select one project from each category depending on the skills you want to evaluate.

| Category | Suggested time | Difficulty |
|---|---:|---|
| Block Editor / Block Theme | 45–60 min | Beginner |
| Elementor | 45–60 min | Beginner |
| Classic / Child Theme | 60–90 min | Beginner–Intermediate |
| WP-CLI Migration | 30–45 min | Beginner–Intermediate |
| PHP Basics | 20–30 min | Beginner |
| Custom Plugin | 45–60 min | Intermediate |
| WooCommerce Customization | 45–60 min | Intermediate |

---

# 1. Block Editor / Block Theme Based Projects

## Project 1: Personal Portfolio Website

### Requirements

Create a portfolio website using the native WordPress block editor.

**Pages:**
- Home
- About
- Projects
- Contact

**Homepage sections:**
- Header with navigation
- Hero section with name, image and CTA
- About section
- Three-column project section
- Skills section
- Contact CTA
- Footer

### Technical requirements

- Use native WordPress blocks.
- Create a reusable/synced pattern for the CTA section.
- Use columns, groups, cover and buttons.
- Make the layout responsive.
- Do not use Elementor or other page builders.

### Evaluate

- Understanding of blocks
- Block nesting
- Responsive design
- Reusability
- Content organization

---

## Project 2: Restaurant Website

### Requirements

Build a restaurant website using the block editor.

**Pages:**
- Home
- Menu
- About
- Contact

**Homepage sections:**
- Full-width food banner
- Restaurant introduction
- Popular dishes
- Customer testimonials
- Opening hours
- Footer

### Technical requirements

- Create a custom header and footer if using a block theme.
- Use a consistent color and typography system.
- Create a reusable dish card pattern.
- Add navigation between pages.
- Ensure mobile responsiveness.

### Evaluate

- Design consistency
- Patterns
- Layout building
- Navigation
- Responsive layouts

---

## Project 3: News and Blog Website

### Requirements

Create a simple magazine-style website.

**Pages:**
- Home
- Blog
- About
- Contact

**Homepage sections:**
- Featured article
- Latest articles
- Category-wise articles
- Newsletter CTA

### Technical requirements

- Create at least five sample posts.
- Create at least three categories.
- Use the Query Loop block.
- Display featured images, titles and excerpts.
- Create a custom single-post template using a block theme.
- Create a custom archive template.

### Evaluate

- Query Loop understanding
- Dynamic content
- Site Editor knowledge
- Templates and template parts
- Categories and posts

---

# 2. Elementor Based Projects

## Project 1: Digital Agency Landing Page

### Requirements

Create a single-page digital marketing agency website.

**Sections:**
- Header
- Hero with CTA
- Services
- Why Choose Us
- Client testimonials
- Contact CTA
- Footer

### Technical requirements

- Use Elementor containers.
- Create three service cards.
- Use consistent global colors and typography.
- Configure desktop, tablet and mobile layouts.
- Add hover effects.
- Use minimal custom CSS.

### Evaluate

- Elementor container knowledge
- Flexbox layout
- Responsive controls
- Global styling
- Spacing and alignment

---

## Project 2: Product Landing Page

### Requirements

Create a landing page for a fictional product, such as a smartwatch.

**Sections:**
- Product hero
- Product image
- Product features
- Specifications
- Pricing
- Customer reviews
- Buy Now CTA

### Technical requirements

- Use Elementor widgets and containers.
- Create a two-column hero section.
- Create reusable feature cards.
- Add hover effects to buttons and cards.
- Make the page responsive.
- Do not use a prebuilt complete website template.

### Evaluate

- Layout creation
- Widget selection
- Responsive design
- Independent design implementation

---

## Project 3: Real Estate Website

### Requirements

Create a small real estate website.

**Pages:**
- Home
- Properties
- About
- Contact

**Homepage sections:**
- Hero banner
- Featured properties
- Property cards
- Agent introduction
- Contact form

### Technical requirements

- Create at least three property cards.
- Include property image, title, location and price.
- Create a consistent design across pages.
- Use Elementor's responsive controls.
- Add a contact form using an available form plugin or Elementor Pro.

**Bonus:** Use ACF fields and Elementor Pro dynamic tags to display property information dynamically.

### Evaluate

- Multi-page website building
- Reusable layouts
- Dynamic content understanding
- Responsive design

---

# 3. Classic Theme / Child Theme Development

These projects should be completed using PHP, HTML, CSS and WordPress functions.

## Project 1: Custom Business Theme

### Requirements

Convert a simple static business website into a custom classic WordPress theme.

**Pages:**
- Home
- About
- Services
- Contact
- Blog

### Required theme structure

```text
business-theme/
├── style.css
├── functions.php
├── index.php
├── header.php
├── footer.php
├── front-page.php
├── page.php
├── single.php
├── archive.php
├── assets/
│   ├── css/
│   ├── js/
│   └── images/
└── template-parts/
```

### Technical requirements

- Create the theme from scratch.
- Register a navigation menu.
- Enable featured image support.
- Enqueue CSS and JavaScript.
- Use `get_header()` and `get_footer()`.
- Display dynamic page content.
- Display the latest three blog posts.
- Use the WordPress Loop.
- Make the homepage content editable using ACF or SCF.
- Escape dynamic output appropriately.

### Evaluate

- Classic theme architecture
- WordPress functions
- PHP implementation
- Template hierarchy
- Dynamic content
- ACF/SCF integration

---

## Project 2: Child Theme Customization

### Requirements

Install an existing classic parent theme and customize it using a child theme.

### Tasks

1. Create and activate a child theme.
2. Override the single blog post template.
3. Override the page template.
4. Add a custom stylesheet.
5. Add a custom author information section.
6. Display the post publication date.
7. Display three related posts.
8. Create a custom page template called "Full Width Page."

### Restrictions

- Do not modify parent theme files.
- Do not modify WordPress core files.
- Use proper WordPress functions and hooks.

### Evaluate

- Child theme creation
- Template overriding
- Parent-child theme relationship
- WordPress hooks
- Template hierarchy
- PHP knowledge

---

## Project 3: Dynamic Team Members Website

### Requirements

Create a company website with a dynamic team members section.

### Homepage sections

- Hero
- About company
- Our team
- Our services
- Contact CTA

### Technical requirements

- Create a custom classic theme.
- Register a custom post type called `team`.
- Create custom fields using ACF or SCF.

**Team member fields:**

- Name
- Designation
- Profile image
- Email
- LinkedIn URL
- Biography

### Frontend requirements

- Display team members in a three-column grid.
- Create an individual team member page.
- Create a team archive page.
- Display custom fields dynamically.
- Provide fallback content if a field is empty.

### Expected templates

```text
single-team.php
archive-team.php
```

### Evaluate

- Custom post types
- Custom fields
- Dynamic templates
- WordPress queries
- Template hierarchy
- Conditional statements

---

# 4. WP-CLI Based Website Migration

For these projects, provide the candidate with two WordPress environments, such as a local system and a staging server.

## Project 1: Migrate a WordPress Website

### Scenario

A website is running on the candidate's local system. The client wants to move it to a staging server.

### Tasks

1. Check whether WP-CLI is installed.
2. Check the WordPress version.
3. List installed plugins.
4. List installed themes.
5. Export the database using WP-CLI.
6. Transfer the database and website files.
7. Import the database on the destination.
8. Replace the old URL with the new URL.
9. Flush rewrite rules.
10. Verify that the website works.

### Expected commands

```bash
wp --info

wp core version

wp plugin list

wp theme list

wp db export backup.sql
```

On the destination:

```bash
wp db import backup.sql

wp search-replace 'http://oldsite.local' 'https://staging.example.com' --dry-run

wp search-replace 'http://oldsite.local' 'https://staging.example.com'

wp rewrite flush

wp cache flush
```

### Evaluate

- Terminal knowledge
- Database export/import
- URL replacement
- File migration
- Serialization awareness
- Post-migration verification

**Important:** Use a disposable staging environment and take a backup before changing the destination database.

---

## Project 2: Website Backup and Restoration

### Scenario

A WordPress website has been accidentally modified. The candidate needs to restore it from a backup.

### Tasks

1. Export the existing database.
2. Back up themes, plugins and uploads.
3. Create a fresh WordPress installation.
4. Import the database.
5. Restore the required files.
6. Update the website URL.
7. Verify the administrator login.
8. Verify images, pages and plugins.

### Expected commands

```bash
wp db export backup.sql

wp db import backup.sql

wp option get siteurl

wp option get home

wp plugin list

wp theme list

wp core verify-checksums
```

### Evaluate

- Backup and restoration process
- Database configuration
- File structure
- Troubleshooting
- Understanding of `wp-config.php`

---

## Project 3: WordPress Server Management

### Scenario

The candidate has been given access to a staging WordPress website and must perform routine maintenance.

### Tasks

- Check WordPress version.
- List active and inactive plugins.
- List installed themes.
- Create a temporary administrator account.
- Export a database backup.
- Check available plugin updates.
- Update a specified plugin.
- Clear the cache.
- Check website URLs.
- Delete the temporary account after testing.

### Expected commands

```bash
wp core version

wp plugin list

wp theme list

wp user list

wp db export backup.sql

wp plugin update --dry-run --all

wp plugin update plugin-name

wp cache flush

wp option get siteurl
```

### Bonus tasks

- Export posts using WP-CLI.
- Import content into another WordPress installation.
- Regenerate image thumbnails.

### Evaluate

- WP-CLI command knowledge
- Safe server management
- Backup awareness
- User management
- Troubleshooting

---

# 5. PHP Basics Projects

These projects should be completed without WordPress to test whether the candidate understands PHP independently.

## Project 1: Student Result System

### Requirements

Create a PHP-based student result system.

### Sample data

```php
$students = [
    [
        'name' => 'Rahul',
        'marks' => 85
    ],
    [
        'name' => 'Priya',
        'marks' => 72
    ],
    [
        'name' => 'Amit',
        'marks' => 35
    ]
];
```

### Tasks

- Display all students in an HTML table.
- Display their marks.
- Display Pass if marks are 40 or above.
- Display Fail if marks are below 40.
- Calculate the average marks.
- Find the highest-scoring student.
- Display the total number of students.

### Expected PHP knowledge

- Variables
- Arrays
- Associative arrays
- `foreach`
- Conditional statements
- Functions
- Arithmetic operations

### Bonus

Sort students by marks in descending order.

---

## Project 2: Product Listing System

### Requirements

Create a simple product listing page using PHP arrays.

### Sample data

```php
$products = [
    [
        'name' => 'Laptop',
        'price' => 45000,
        'stock' => 5
    ],
    [
        'name' => 'Mouse',
        'price' => 500,
        'stock' => 0
    ],
    [
        'name' => 'Keyboard',
        'price' => 1500,
        'stock' => 10
    ]
];
```

### Tasks

- Display products as HTML cards.
- Display product name and price.
- Show "In Stock" if stock is greater than zero.
- Show "Out of Stock" if stock is zero.
- Apply a 10% discount to products above ₹1,000.
- Create a function to calculate the discounted price.
- Display the total value of available inventory.

### Expected PHP knowledge

- Arrays
- Functions
- Loops
- Conditions
- Return values
- String concatenation
- HTML and PHP integration

---

## Project 3: Simple Contact Form

### Requirements

Create a contact form using PHP and HTML.

**Fields:**
- Name
- Email
- Phone
- Message

### Tasks

- Submit the form using POST.
- Validate required fields.
- Validate the email address.
- Display appropriate error messages.
- Display a success message after valid submission.
- Preserve entered values when validation fails.
- Escape values when displaying them.

### Expected PHP knowledge

- `$_POST`
- `$_SERVER`
- `isset()`
- `empty()`
- `filter_var()`
- `htmlspecialchars()`
- Conditional statements

### Bonus

Add a CSRF token using PHP sessions.

---

# 6. Custom WordPress Plugin Development

## Project 1: Custom Testimonials Plugin

### Requirements

Create a custom WordPress plugin called **Simple Testimonials**.

### Backend functionality

- Register a custom post type called Testimonials.
- Add a custom admin menu icon.
- Support title, editor and featured image.
- Add custom fields for:
  - Client name
  - Company name
  - Designation
  - Rating

### Frontend functionality

Create a shortcode:

```text
[testimonials]
```

The shortcode should display all published testimonials.

### Additional requirements

- Display testimonials in a responsive grid.
- Load plugin CSS properly.
- Do not modify the active theme.
- Handle cases where no testimonials exist.
- Sanitize saved data and escape displayed data.

### Expected plugin structure

```text
simple-testimonials/
├── simple-testimonials.php
├── assets/
│   └── css/
│       └── style.css
└── includes/
    └── post-type.php
```

### Evaluate

- Plugin structure
- Custom post types
- Shortcodes
- WordPress hooks
- Custom metadata
- CSS enqueuing
- Security basics

---

## Project 2: Custom Admin Notice Plugin

### Requirements

Create a plugin called **Admin Announcement**.

### Backend functionality

Create a settings page under:

```text
Settings → Admin Announcement
```

### Settings fields

- Announcement message
- Notice type
- Enable/disable notice

**Notice types:**
- Success
- Warning
- Error
- Information

### Functionality

- Save settings in the WordPress database.
- Display the notice in the WordPress admin dashboard.
- Change the notice style based on the selected type.
- Allow administrators to disable the notice.
- Restrict settings access to authorized users.

### Expected WordPress functions and hooks

```php
add_action()

admin_menu

admin_notices

register_setting()

get_option()

update_option()
```

### Evaluate

- Admin menu creation
- Settings API
- WordPress options
- Actions and hooks
- Form handling
- Sanitization

---

## Project 3: Business Information Plugin

### Requirements

Create a plugin called **Business Information**.

### Admin settings

Create a settings page with the following fields:

- Company name
- Phone number
- Email address
- Address
- Business hours
- Google Maps URL

### Frontend functionality

Create a shortcode:

```text
[business_info]
```

The shortcode should display the saved business information.

Create individual shortcodes as well:

```text
[business_phone]

[business_email]

[business_address]
```

### Additional requirements

- Use proper HTML markup.
- Make phone numbers clickable.
- Make email addresses clickable.
- Validate and sanitize settings.
- Escape frontend output.
- Add a settings link on the Plugins screen.

### Evaluate

- Plugin development
- Settings API
- Shortcodes
- Database options
- Data validation
- WordPress security

---

# 7. WooCommerce Customization Plugin

These projects are slightly more advanced. Since the candidate has only three months of experience, I would treat them as bonus or intermediate-level tests.

The main objective is to check whether the candidate can extend WooCommerce through hooks without modifying its core files.

## Project 1: Custom Product Information Plugin

### Requirements

Create a plugin called **Product Additional Information**.

### Backend functionality

Add the following fields to the WooCommerce product edit screen:

- Warranty period
- Manufacturer name
- Product material
- Delivery information

### Frontend functionality

Display the information on the single product page.

Example:

```text
Product Information

Warranty: 12 Months
Manufacturer: ABC Electronics
Material: Aluminium
Delivery: 3–5 Days
```

### Technical requirements

- Add fields using WooCommerce hooks.
- Save values as product metadata.
- Display the values on the single product page.
- Hide fields that have no saved value.
- Sanitize and escape values.
- Do not modify WooCommerce core files.

### Relevant hooks

```php
woocommerce_product_options_general_product_data

woocommerce_process_product_meta

woocommerce_single_product_summary
```

### Evaluate

- WooCommerce hooks
- Product metadata
- Admin field creation
- Frontend customization
- Plugin architecture

---

## Project 2: Custom Cart Discount Plugin

### Requirements

Create a plugin called **Cart Discount Rules**.

### Business rules

- Cart subtotal below ₹1,000: No discount.
- Cart subtotal between ₹1,000 and ₹4,999.99: 5% discount.
- Cart subtotal of ₹5,000 or more: 10% discount.

### Frontend functionality

Display the calculated discount in the cart totals.

Example:

```text
Cart Subtotal: ₹6,000
Discount: ₹600
Total: ₹5,400
```

### Technical requirements

- Implement the functionality through a custom plugin.
- Use WooCommerce hooks.
- Calculate the discount dynamically.
- Recalculate when cart quantities change.
- Avoid applying the discount multiple times.
- Do not modify WooCommerce core files.

### Relevant hook

```php
woocommerce_cart_calculate_fees
```

### Bonus

Add an admin setting to enable or disable the discount.

### Evaluate

- WooCommerce cart understanding
- PHP calculations
- Conditional logic
- Hooks
- Cart recalculation
- Business rule implementation

---

## Project 3: Custom Checkout Fields Plugin

### Requirements

Create a plugin called **Custom Checkout Fields**.

### Add the following checkout fields

| Field | Type | Required |
|---|---|---|
| Company Name | Text | No |
| GST Number | Text | No |
| Delivery Instructions | Textarea | No |
| Order Type | Dropdown | Yes |

### Order type options

- Personal
- Business

### Functionality

- Display the fields on the checkout page.
- Validate the required field.
- Save values with the order.
- Display the values in the admin order details.
- Display relevant values in the order confirmation email.

### Technical requirements

- Use WooCommerce-supported checkout APIs and hooks.
- Use WooCommerce order CRUD methods for saving metadata.
- Sanitize and validate submitted values.
- Maintain compatibility with the checkout type provided for the test.
- Do not modify WooCommerce core files.

For a beginner test, provide a **classic shortcode-based checkout** so the candidate can use the traditional checkout hooks. Checkout Block customization uses different extension APIs.

### Relevant classic checkout hooks

```php
woocommerce_checkout_fields

woocommerce_checkout_process

woocommerce_checkout_create_order

woocommerce_admin_order_data_after_billing_address
```

### Evaluate

- Checkout customization
- Form validation
- Order metadata
- WooCommerce hooks
- Data security
- Understanding of plugin extensibility

---

# 8. Common Evaluation Criteria

You can use the following scorecard for any of the 21 projects.

| Evaluation parameter | Marks |
|---|---:|
| Understanding the requirements | 10 |
| Project structure | 10 |
| Technical implementation | 20 |
| Functionality | 20 |
| Code quality | 10 |
| WordPress best practices | 10 |
| Problem-solving | 10 |
| Ability to explain the code | 10 |
| **Total** | **100** |

For visual website projects, include responsive design and visual accuracy within the technical implementation and functionality marks.

## Performance rating

| Score | Candidate level |
|---|---|
| 90–100 | Excellent |
| 75–89 | Good |
| 60–74 | Satisfactory |
| 45–59 | Needs improvement |
| Below 45 | Weak fundamentals |

These are suggested assessment thresholds, not standardized industry benchmarks.

---

# 9. How to Conduct the Practical Interview

I would recommend conducting the interview in four stages.

### Stage 1: Requirement understanding – 5 minutes

Ask the candidate to explain:

- What is the project requirement?
- How will you implement it?
- Which files or plugins will you use?
- What is your development approach?

### Stage 2: Project development – 45–90 minutes

Allow the candidate to develop the project.

You can allow:

- Official documentation
- Google searches
- Existing personal notes

If you want to test independent coding ability, restrict AI-generated solutions and complete tutorial copying during the assessment.

### Stage 3: Code explanation – 10 minutes

Ask the candidate to explain:

- Why did you use this function?
- Why did you create this file?
- How does the data flow?
- What happens if the field is empty?
- How would you debug this?
- Is there another way to implement it?

### Stage 4: Unexpected requirement change – 10–15 minutes

After the candidate completes the project, introduce one small change.

For example:

| Original project | Additional requirement |
|---|---|
| Portfolio website | Add a reusable testimonial section |
| Elementor website | Fix the mobile layout |
| Classic theme | Add a new custom field |
| Child theme | Override another template |
| WP-CLI migration | Change the destination domain |
| PHP student system | Sort students by marks |
| Testimonial plugin | Add a rating filter |
| WooCommerce product plugin | Add a new warranty field |
| Cart discount plugin | Change the discount threshold |

This is one of the best ways to identify whether the candidate actually understands the implementation.

---

# 10. My Recommended Projects for This Candidate

Considering the candidate has been learning WordPress for three months and has already worked with classic themes, child themes, ACF, SCF, Elementor and Gutenberg, I would prioritize the following projects.

| Skill | Recommended project | Priority |
|---|---|---|
| Block Editor | News and Blog Website | High |
| Elementor | Digital Agency Landing Page | High |
| Classic Theme | Dynamic Team Members Website | Very high |
| Child Theme | Template Override | Very high |
| WP-CLI | Website Migration | Medium |
| PHP | Product Listing System | Very high |
| Custom Plugin | Testimonials Plugin | High |
| WooCommerce | Custom Product Information | Bonus |

---

# 11. Recommended Final Practical Test

If you want to give the candidate a **single 3–4 hour assessment**, I would combine multiple skills into one small project.

## Project: Dynamic Company Website

### Objective

Build a dynamic WordPress company website with a custom classic theme and a custom plugin.

### Part A: Theme Development

Create a classic theme with:

- Header
- Footer
- Homepage
- About page
- Blog page
- Single post page
- Responsive layout
- Dynamic navigation menu

### Part B: ACF / SCF

Create a dynamic homepage hero section with:

- Heading
- Description
- Background image
- Button text
- Button URL

### Part C: Custom Post Type

Create a Services custom post type with:

- Service title
- Service description
- Featured image
- Service icon

Display the services dynamically on the homepage.

### Part D: Custom Plugin

Create a testimonial plugin.

Use a shortcode:

```text
[testimonials]
```

Display testimonials on the homepage.

### Part E: WP-CLI

- Export the database.
- Transfer the website to another local environment or staging server.
- Import the database.
- Update URLs.
- Verify the website.

### Part F: Security and Coding Standards

- No modifications to WordPress core.
- No hardcoded database credentials.
- Proper CSS and JavaScript enqueuing.
- Proper escaping of dynamic content.
- Proper sanitization of saved data.
- Meaningful function names.
- No PHP warnings or errors.

### Final scoring

| Module | Marks |
|---|---:|
| Classic theme development | 20 |
| ACF/SCF integration | 15 |
| Custom post type | 15 |
| Custom plugin | 15 |
| PHP fundamentals | 10 |
| WP-CLI migration | 10 |
| Responsive design | 5 |
| Security and coding standards | 5 |
| Code explanation | 5 |
| **Total** | **100** |

**My recommendation:** For a three-month candidate, prioritize classic theme development, PHP fundamentals, dynamic content, and debugging. Custom plugin development, WP-CLI migration, and WooCommerce customization should be treated as additional skills rather than mandatory requirements.