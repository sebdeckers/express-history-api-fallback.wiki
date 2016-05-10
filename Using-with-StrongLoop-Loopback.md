Using this middleware with Loopback is incredibly easy.  Simply add the following to your `middleware.{env}.json/js`:

``` json
  "final": {
    "express-history-api-fallback": {
      "params": [
        "index.html",
        {
          "root": "$!../client"
        }
      ]
    }
  },
```

The `/client` directory is the default static resources directory.  Feel free to adjust as you see fit.