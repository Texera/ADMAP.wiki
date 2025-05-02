# 0. Development Environment Setup

Make sure you have the following set up:
- Java JDK 11
- Git
- sbt
- Node.js & npm
- Yarn (v4.5.1)
- Docker
- Python 3.8+
- PostgreSQL
- Pgroonga

For more information, please follow the [Getting Started Guide](https://github.com/Texera/texera/wiki/Getting-Started) to install the required packages and obtain the codebase.

# 1. Starting ADMAP
1. Build the project (may take several minutes)
```
$ cd core
$ ./scripts/build.sh
```

2. Start the back-end servers.
Run each line in a different terminal

```
$ ./scripts/server.sh
$ ./scripts/file-service.s
```

3. Start the frontend.  
Run in a third terminal
```
cd gui
ng serve
```
4. Open a browser and access http://localhost:4200.

