# Podview

A small native window that lists the pods in your Kubernetes cluster and follows their logs.
Written in [Blood](https://github.com/anomalyco/blood). This is a prototype.

![Podview listing pods on the left and following one pod's log on the right](docs/screenshot.png)

Podview never talks to the cluster itself. It runs `kubectl` with your current context, so whatever
login your `kubectl` already uses works here too. It only reads: `config current-context`,
`get pods` and `logs`.

## Install

Download `podview-windows-x64.zip` from the [latest release](https://github.com/msdmirzaei/podview/releases/latest),
unzip it and run `podview.exe`. You need `kubectl` on your PATH and, if Windows says `VCRUNTIME140.dll`
is missing, the [Visual C++ runtime](https://aka.ms/vs/17/release/vc_redist.x64.exe).

The program isn't signed, so Windows may warn you the first time you open it.

Click a pod to follow its logs. Scroll up to pause, and use End or "Jump to latest" to resume.
Drag over log lines to select them and press Ctrl+C to copy. The last 20,000 lines are kept.

## Known limits

- Only Windows 11 has been tested.
- Selecting takes whole lines. Long lines are cut off at the window's edge, but copy in full up to 2,000 bytes.
- Persian and Arabic text is drawn reversed, which is a [Blood bug](https://github.com/anomalyco/blood/issues/2076).

## Build

You need Blood 0.0.28.

```
blood build podview.main --release -o build/podview.exe
build/podview.exe
```

## Try it without a cluster

`src/fake.blood` is a stand-in for `kubectl` with made-up pods.

```
blood build podview.fake.main -o build/fake-kubectl.exe
$env:PODVIEW_KUBECTL = "$PWD\build\fake-kubectl.exe"
build/podview.exe
```

## Test

```
blood test
```

## License

[MIT](LICENSE)
