name: Build CFH Terminal IPA

on:
  push:
    branches: [ main ]
  workflow_dispatch:

jobs:
  build-ipa:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4

      - name: Build IPA
        run: |
          SDK=$(xcrun --sdk iphoneos --show-sdk-path)
          mkdir -p build/Payload/CFHTerminal.app
          swiftc Sources/CFHTerminalApp.swift \
            -parse-as-library \
            -swift-version 5 \
            -sdk "$SDK" \
            -target arm64-apple-ios16.0 \
            -O \
            -o build/Payload/CFHTerminal.app/CFHTerminal
          cp Sources/Info.plist build/Payload/CFHTerminal.app/Info.plist
          cd build && zip -r ../CFHTerminal.ipa Payload

      - name: Upload CFHTerminal.ipa Artifact
        uses: actions/upload-artifact@v4
        with:
          name: CFHTerminal-IPA
          path: CFHTerminal.ipa
