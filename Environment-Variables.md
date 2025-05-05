Laelapa/GoHome needs for specific environment variables to be set. 

There are some hard-coded defaults in the code and it falls back to those if the variables **haven't been explicitly set** by the deployer. 

On the other hand, if they **have been set** but their values are problematic, since **the program does not have validity checks in place yet**, they will probably just go through and wreak havoc. **Please make sure you have entered valid values for your environment variables!**

# List of Environment Variables

## ENVIRONMENT

Specifies whether the application is running in development, testing, or production mode. For now it is used to configure the [logger](https://github.com/Laelapa/GoHome/blob/main/logging/logger.go).

### Values

#### `prod`, `production`: 
Initializes the logger based on the [zap.NewProductionConfig()](https://pkg.go.dev/go.uber.org/zap@v1.27.0#NewProductionConfig) configuration which:
- Logs *InfoLevel* and above,
- Outputs JSON,
- Writes to STDERR,
- Does log sampling at 100:100

#### `test`, `testing`:
Also sets the logger up with the same [zap.NewProductionConfig()](https://pkg.go.dev/go.uber.org/zap@v1.27.0#NewProductionConfig) preset that is used for production to simulate the production environment as faithfully as possible, **but** has some minor differences to aid in testing/debugging. Namely:
- Logs *DebugLevel* and above,
- Sampling is **disabled**,
- The logger is set to [development mode](https://pkg.go.dev/go.uber.org/zap@v1.27.0#Config.Development)

#### `dev`, `development`: 
This configures the logger based on the [zap.NewDevelopmentConfig()](https://pkg.go.dev/go.uber.org/zap@v1.27.0#NewDevelopmentConfig). This:
- Logs *DebugLevel* and above,
- Uses a console encoder and not JSON,
- Writes to STDERR,
- Produces stacktraces for *WarnLevel* and above,
- *DPanicLevel* panics

#### Invalid Values:
For any other value the logger defaults to development mode. All user-controlled headers are run through these [sanitization](https://github.com/Laelapa/GoHome/blob/main/logging/helperFunctions.go#L24-L56) functions regardless of the environment.

## SERVER_PORT
It dictates the port that the server will listen on. It should be a valid port number **without** the preceding colon `:`. **It defaults to `8080`**.

### If you decide to set a different port you should also:
- edit the `docker-run` target in the [Makefile](https://github.com/Laelapa/GoHome/blob/main/Makefile#L48-L57) where it is hard-coded,
- edit the `templ generate` command in the [Makefile](https://github.com/Laelapa/GoHome/blob/main/Makefile#L34) that configures the autorefreshing templ server for local frontend development.
- edit the `EXPOSE` value in the Dockerfile(https://github.com/Laelapa/GoHome/blob/main/Dockerfile#L19)

### If the value is invalid:
the program generates an error level log and falls back to `8080`.
