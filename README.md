# Podview

A small native window that lists the pods in your Kubernetes cluster and follows their logs.
Written in [Blood](https://github.com/anomalyco/blood). This is a prototype.

Podview never talks to the cluster itself. It runs `kubectl` with your current context, so whatever
login your `kubectl` already uses works here too. It only reads: `config current-context`,
`get pods` and `logs`.

## Run

You need Blood 0.0.28 and `kubectl` on your PATH.

```
blood build podview.main -o build/podview.exe
build/podview.exe
```

Click a pod to follow its logs. Scroll up to pause, and use End or "Jump to latest" to resume.
The last 20,000 lines are kept.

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
