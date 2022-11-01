# Add your config

The configuration is passed to the application in Drupal style. The app expects a JSON script tag in the body of the page (or alternatively that the configuration is set in the global window object).

````
    <script type="application/json" data-drupal-selector="drupal-settings-json">
      {
        "cookiesjsr": {
        "config": {...},
        "services": {...},
        "translation": {...},
      }
    }
    </script>
```` 