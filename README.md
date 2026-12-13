# nioman-css

nioman-css is a component-based CSS framework. It has no build step: include
`nioman.css` in a page to use the framework.

```html
<link rel="stylesheet" href="nioman.css">

<button class="n-button n-button--primary">Save</button>

<section class="n-card">
  <h2 class="n-card__title">Profile</h2>
  <label class="n-label" for="name">Name</label>
  <input class="n-input" id="name" name="name">
</section>

<div class="n-alert n-alert--success" role="status">Saved successfully.</div>
```

Customize the framework by editing the CSS custom properties in `config.css`.
For example, change `--n-color-primary` to update primary buttons and focused
form controls throughout the framework. The component styles are organized in
the `components/` directory and can be extended or replaced as needed.
