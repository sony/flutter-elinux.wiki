## Snapshot

flutter-elinux tool creates its snapshot (compiled Dart code) when it's run for the first time. To force the snapshot to be re-generated, delete `bin/cache/flutter-elinux.s*` files.

## Debugging with VSCode

### Create launch.json

Create a [launch.json file](https://code.visualstudio.com/docs/editor/debugging#_launch-configurations) like the following.

```
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "flutter-elinux",
      "request": "launch",
      "type": "dart",
      "cwd": "${workspaceFolder}",
      "program": "${workspaceFolder}/bin/flutter_elinux.dart",
      "args": ["doctor"]
    }
  ]
}
```

### Start debugging

![image](https://github.com/sony/flutter-elinux/assets/62131389/618e883a-2143-4ca9-90f9-b462ed93dcaa)
