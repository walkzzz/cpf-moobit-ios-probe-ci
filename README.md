# CPF-Moonbit iOS native probe CI

Public macOS runner evidence for `Platform/ios` + `Examples/ios`.

- Workflow: `.github/workflows/ios-probe.yml`
- Clones GitCode `Platform` and `Examples`.
- Builds `libcpf_ios.a`, links the Swift WKWebView host, boots iPhone 16 Pro simulator.
- Artifacts: `ios-platform-probe.png`, `ios-platform-openurl.png`, console/device logs.
