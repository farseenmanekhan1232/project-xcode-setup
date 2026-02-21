# Project Setup Guide for Coding Agents

## macOS Xcode Development Environment Setup

### Prerequisites

1. **Xcode Installation**
   - Install Xcode from Mac App Store (free)
   - Or install via command line: `xcode-select --install`
   - Verify installation: `xcode-select -p` (should show `/Applications/Xcode.app/Contents/Developer`)

2. **Required Tools**
   - **Homebrew** (package manager): `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
   - **Git**: Pre-installed on macOS, or `brew install git`
   - **CocoaPods** (if using): `sudo gem install cocoapods`
   - **SwiftLint** (optional, for linting): `brew install swiftlint`

### Project Opening

1. Open the Xcode project:
   ```bash
   open Project.xcodeproj
   ```
   Or open via Xcode: File → Open → Select `Project.xcodeproj`

2. Select a simulator or device from the device selector (top-right of Xcode window)

3. Build and run: `Cmd + R`

### Building from Command Line

```bash
# Build for simulator
xcodebuild -project Project.xcodeproj -scheme Project -configuration Debug -destination 'platform=iOS Simulator,name=iPhone 16' build

# Build for device (requires code signing)
xcodebuild -project Project.xcodeproj -scheme Project -configuration Debug -destination 'generic/platform=iOS' build
```

### Code Signing (for physical devices)

1. Open Xcode → Settings → Accounts
2. Sign in with Apple ID
3. Enable "Automatic Signing"
4. Select your team in project settings

### Common Issues & Solutions

- **"No such module" errors**: Run `File → Packages → Reset Package Caches`
- **Build failures**: Clean build folder (`Cmd + Shift + K`) then rebuild
- **Simulator not found**: Check installed simulators in `Window → Devices and Simulators`
- **Permission issues**: Grant necessary permissions in System Settings → Privacy & Security

### Project Structure

```
Project/
├── Project.xcodeproj/    # Xcode project file
├── Project/             # Source files
│   ├── ProjectApp.swift # App entry point
│   └── ContentView.swift # Main view
└── README.md            # This file
```

### Dependencies

If using Swift Package Manager or CocoaPods:
- **SPM**: Dependencies are defined in `Project.xcodeproj/project.pbxproj`
- **CocoaPods**: Run `pod install` and use `.xcworkspace` instead of `.xcodeproj`

---

For any issues, consult Apple's official documentation or the Xcode Help menu.
