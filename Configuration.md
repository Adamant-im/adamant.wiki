The configuration file should be named `config.json` if the app starts with the command:

```
npm run start
```

or `test/config.json` when starting the testnet with:

```
npm run start:testnet
```

You can also provide a custom path to your configuration file using the `--config` option:

```
node app.js --config path/to/your/config.json
```

You can copy the configuration file from the default templates:
`config.default.json` for `config.json` or `test/config.default.json` for `test/config.json`.

## Logging

- **Logging Level**

  The logging level can differ between the file and the console for debugging purposes:

  ```json
  {
    "fileLogLevel": "warn",
    "consoleLogLevel": "debug"
  }
  ```

  Possible log levels:

  - `trace`
  - `debug`
  - `log`
  - `info`
  - `warn`
  - `error`
  - `fatal`
  - `none`
