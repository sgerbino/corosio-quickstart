# corosio-quickstart

## Build
```sh
cmake -B build
cmake --build build
```

## Run
```sh
./build/echo_server
```

## Test
```sh
echo "Hello World" | nc localhost 8080
```

### Output
```sh
Hello World
```

