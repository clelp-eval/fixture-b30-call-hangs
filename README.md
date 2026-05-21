# fixture-b30-call-hangs

Boots and lists the `echo` tool, but the tool handler awaits a
promise that never resolves. `call_tool` hangs past the
30-second CALL cap.

## Install
```
npm install && npm run build
```
