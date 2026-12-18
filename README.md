# PaperPage1: Modern Business HTML Prototype

A multipage static website prototype based on the Bootstrap 3 “Modern Business” template. It contains portfolio, blog, pricing, FAQ, service, about, contact, and error pages, with a PHP contact-form endpoint and jQuery validation.

This repository is a frontend template exercise, not a production publishing platform or an established paper-management system.

## Current architecture

```mermaid
flowchart LR
    A[Static HTML pages] --> B[Bootstrap 3 and jQuery]
    B --> C[Shared CSS and JavaScript]
    C --> D[Browser navigation]
    D --> E[Contact form]
    E --> F[POST bin/contact_me.php]
    F --> G[PHP mail function]
```

## Implemented areas

- Responsive multipage Bootstrap layout
- Portfolio and portfolio-detail pages
- Blog listing and article pages
- About, services, pricing, FAQ, and 404 pages
- jQuery and `jqBootstrapValidation` form checks
- PHP contact-form submission handler

## Requirements

- A modern web browser
- A PHP-capable local server for contact-form testing
- Optional PHP configuration for `mail()` in deployment

No package manager or build step is currently required for the static pages.

## Run locally

From the repository root, serve the files with PHP:

```bash
php -S 127.0.0.1:8080
```

Open:

```text
http://127.0.0.1:8080/index.html
```

The `contact.html` page can submit to `bin/contact_me.php` when PHP is available.

## Sample contact I/O

The browser JavaScript sends a POST request with the following fields:

```text
name=Alex Example
phone=555-0100
email=alex@example.com
message=I would like to discuss the project.
```

The PHP handler validates the required fields and email address, then attempts to send mail. Before deployment, replace the placeholder values in `bin/contact_me.php`:

```php
$to = 'your-email@your-domain.com';
$headers = "From: noreply@your-domain.com\n";
```

The repository currently reports success from the JavaScript request even though delivery depends on server `mail()` configuration. The handler should return explicit HTTP status codes and avoid reflecting submitted content in the response.

## Development checks

No automated test suite or package manifest is included. A useful baseline check is:

```bash
python3 -m http.server 8080
```

Static navigation can be reviewed with that server, while contact submission requires the PHP server above. Before deployment, validate HTML, test every internal link, verify mobile navigation, and test the contact form against success, validation, and server-error responses.

## HCI and visual analytics direction

Future work should use the Cyber-Gold/Emerald-Leaf palette only as a restrained accent system:

- Preserve strong contrast in navigation, form feedback, and text.
- Use labels and icons as well as color for success, warning, and error states.
- Keep keyboard focus visible and make the Bootstrap carousel pausable and operable.
- Provide reduced-motion alternatives for hover, carousel, and decorative transitions.
- Replace placeholder imagery and generic lorem-ipsum content with authored portfolio or paper content.
- If glassmorphism or shimmer is introduced, keep it away from validation messages and critical controls.

For a visual analytics or research portfolio expansion, D3 could render timelines, citation networks, or document metadata; WebGL should be reserved for datasets dense enough to benefit from hardware acceleration.

## Proposed publishing architecture

The following describes a possible modernization, not current repository behavior:

```mermaid
flowchart LR
    A[Markdown or structured content] --> B[Static content builder]
    B --> C[Typed HTML pages]
    C --> D[Build validation]
    D -->|pass| E[Static deploy]
    D -->|fail| F[Build report]
    F --> G[Author review]
    G --> B
```

A modern build could validate required metadata, broken links, image alternatives, and responsive layout before publication. The contact form could move to a serverless or mail provider endpoint with spam protection and explicit rate limits.

## Deployment note

Before production use:

- Replace placeholder email addresses and subject text.
- Add server-side length limits, request method checks, spam controls, and a rate limiter.
- Set safe email headers and verify mail infrastructure.
- Return accurate success and failure HTTP responses.
- Replace external placeholder images and unmaintained dependencies.
- Add security headers, CSP, cache policy, and HTTPS.
- Update or replace obsolete Bootstrap 3 and jQuery code.

## Project structure

- `index.html` — main landing page and carousel
- `portfolio-*.html` — portfolio layouts
- `blog-*.html` — blog and article layouts
- `about.html`, `services.html`, `faq.html`, `pricing.html` — supporting pages
- `bin/contact_me.php` — PHP contact handler
- `js/contact_me.js` — jQuery AJAX submission
- `css/` and `font-awesome/` — local presentation assets

## License

See [LICENSE](LICENSE). Verify third-party template attribution and license obligations before reuse or redistribution.
