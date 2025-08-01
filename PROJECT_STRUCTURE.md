# 📁 Project Structure

This document outlines the planned structure for the macOS PBI Renderer project.

## 🏗️ Directory Structure

```
macos-pbi-renderer/
├── README.md                    # Project overview and documentation
├── LICENSE                      # MIT License
├── .gitignore                   # Git ignore rules
├── PROJECT_STRUCTURE.md         # This file
├── CONTRIBUTING.md              # Contribution guidelines
├── CHANGELOG.md                 # Version history
│
├── PBIXReader.xcodeproj/        # Xcode project file
│   ├── project.pbxproj          # Project configuration
│   ├── project.xcworkspace/     # Workspace settings
│   └── xcuserdata/              # User-specific settings (gitignored)
│
├── PBIXReader/                  # Main app target
│   ├── App/                     # App entry point
│   │   ├── PBIXReaderApp.swift  # Main app file
│   │   └── AppDelegate.swift    # App delegate (if needed)
│   │
│   ├── Models/                  # Data models
│   │   ├── PBIPFile.swift       # PBIP file structure
│   │   ├── Report.swift         # Report data model
│   │   ├── Visual.swift         # Visual component model
│   │   ├── DataSet.swift        # Dataset model
│   │   └── Theme.swift          # Theme configuration
│   │
│   ├── Views/                   # SwiftUI views
│   │   ├── Main/                # Main app views
│   │   │   ├── ContentView.swift
│   │   │   ├── WelcomeView.swift
│   │   │   └── FileBrowserView.swift
│   │   │
│   │   ├── Report/              # Report-related views
│   │   │   ├── ReportView.swift
│   │   │   ├── ReportPageView.swift
│   │   │   └── ReportToolbarView.swift
│   │   │
│   │   ├── Visuals/             # Visual component views
│   │   │   ├── ChartViews/      # Chart components
│   │   │   │   ├── ColumnChartView.swift
│   │   │   │   ├── BarChartView.swift
│   │   │   │   ├── LineChartView.swift
│   │   │   │   └── PieChartView.swift
│   │   │   │
│   │   │   ├── TableViews/      # Table components
│   │   │   │   ├── DataTableView.swift
│   │   │   │   └── TableSortView.swift
│   │   │   │
│   │   │   ├── FilterViews/     # Filter components
│   │   │   │   ├── SlicerView.swift
│   │   │   │   └── FilterPanelView.swift
│   │   │   │
│   │   │   └── Common/          # Common visual components
│   │   │       ├── VisualContainerView.swift
│   │   │       └── LoadingView.swift
│   │   │
│   │   ├── Settings/            # Settings and preferences
│   │   │   ├── SettingsView.swift
│   │   │   ├── ThemeSettingsView.swift
│   │   │   └── PerformanceSettingsView.swift
│   │   │
│   │   └── Common/              # Common UI components
│   │       ├── ErrorView.swift
│   │       ├── LoadingSpinner.swift
│   │       └── CustomButton.swift
│   │
│   ├── ViewModels/              # Business logic and state management
│   │   ├── AppViewModel.swift   # Main app state
│   │   ├── ReportViewModel.swift # Report state management
│   │   ├── VisualViewModel.swift # Visual state management
│   │   └── SettingsViewModel.swift # Settings state
│   │
│   ├── Services/                # Core services
│   │   ├── PBIPParserService.swift    # PBIP file parsing
│   │   ├── VisualRendererService.swift # Visual rendering
│   │   ├── DataProcessingService.swift # Data processing
│   │   ├── InteractionService.swift   # Cross-filtering
│   │   ├── ThemeService.swift         # Theme management
│   │   ├── CacheService.swift         # Data caching
│   │   └── ExportService.swift        # Export functionality
│   │
│   ├── Utils/                   # Utility classes and extensions
│   │   ├── Extensions/          # Swift extensions
│   │   │   ├── Color+Extensions.swift
│   │   │   ├── String+Extensions.swift
│   │   │   └── Date+Extensions.swift
│   │   │
│   │   ├── Helpers/             # Helper functions
│   │   │   ├── FileHelper.swift
│   │   │   ├── ValidationHelper.swift
│   │   │   └── PerformanceHelper.swift
│   │   │
│   │   └── Constants/           # App constants
│   │       ├── AppConstants.swift
│   │       ├── VisualConstants.swift
│   │       └── ErrorConstants.swift
│   │
│   ├── Resources/               # App resources
│   │   ├── Assets.xcassets/     # Images and icons
│   │   │   ├── AppIcon.appiconset/
│   │   │   ├── ChartIcons.imageset/
│   │   │   └── UIElements.imageset/
│   │   │
│   │   ├── Localizable.strings  # Localization
│   │   ├── Info.plist           # App configuration
│   │   └── DefaultThemes/       # Default theme files
│   │       ├── Default.json
│   │       ├── Dark.json
│   │       └── Light.json
│   │
│   └── Supporting Files/        # Supporting files
│       ├── Entitlements.plist   # App entitlements
│       └── LaunchScreen.storyboard
│
├── Tests/                       # Test targets
│   ├── PBIXReaderTests/         # Unit tests
│   │   ├── Models/              # Model tests
│   │   │   ├── PBIPFileTests.swift
│   │   │   ├── ReportTests.swift
│   │   │   └── VisualTests.swift
│   │   │
│   │   ├── Services/            # Service tests
│   │   │   ├── PBIPParserServiceTests.swift
│   │   │   ├── VisualRendererServiceTests.swift
│   │   │   └── DataProcessingServiceTests.swift
│   │   │
│   │   ├── ViewModels/          # ViewModel tests
│   │   │   ├── ReportViewModelTests.swift
│   │   │   └── VisualViewModelTests.swift
│   │   │
│   │   └── Utils/               # Utility tests
│   │       ├── FileHelperTests.swift
│   │       └── ValidationHelperTests.swift
│   │
│   └── PBIXReaderUITests/       # UI tests
│       ├── MainFlowTests.swift  # Main user flow tests
│       ├── ReportViewTests.swift # Report view tests
│       └── VisualInteractionTests.swift # Visual interaction tests
│
├── Documentation/               # Project documentation
│   ├── API/                     # API documentation
│   │   ├── PBIPParserAPI.md
│   │   ├── VisualRendererAPI.md
│   │   └── DataProcessingAPI.md
│   │
│   ├── Guides/                  # User and developer guides
│   │   ├── UserGuide.md
│   │   ├── DeveloperGuide.md
│   │   └── ContributingGuide.md
│   │
│   └── Architecture/            # Architecture documentation
│       ├── ArchitectureOverview.md
│       ├── DataFlow.md
│       └── PerformanceConsiderations.md
│
├── Scripts/                     # Build and deployment scripts
│   ├── build.sh                 # Build script
│   ├── test.sh                  # Test runner
│   ├── deploy.sh                # Deployment script
│   └── setup.sh                 # Development setup
│
└── Samples/                     # Sample PBIP files for testing
    ├── SimpleReport.pbip
    ├── ComplexReport.pbip
    └── LargeDatasetReport.pbip
```

## 📋 File Naming Conventions

### Swift Files
- **Views**: `ComponentNameView.swift`
- **ViewModels**: `ComponentNameViewModel.swift`
- **Models**: `ComponentName.swift`
- **Services**: `ComponentNameService.swift`
- **Extensions**: `Type+ExtensionName.swift`
- **Helpers**: `ComponentNameHelper.swift`
- **Constants**: `ComponentNameConstants.swift`

### Test Files
- **Unit Tests**: `ComponentNameTests.swift`
- **UI Tests**: `ComponentNameUITests.swift`
- **Performance Tests**: `ComponentNamePerformanceTests.swift`

### Resource Files
- **Images**: `ComponentName.imageset/`
- **Localization**: `Localizable.strings`
- **Themes**: `ThemeName.json`

## 🎯 Key Components

### 1. PBIP Parser Service
- **File**: `Services/PBIPParserService.swift`
- **Purpose**: Parse .pbip files and extract report data
- **Dependencies**: Foundation framework, FileManager

### 2. Visual Renderer Service
- **File**: `Services/VisualRendererService.swift`
- **Purpose**: Convert PowerBI visuals to SwiftUI components
- **Dependencies**: SwiftUI, Charts framework

### 3. Data Processing Service
- **File**: `Services/DataProcessingService.swift`
- **Purpose**: Process and transform report data
- **Dependencies**: Foundation framework, Combine

### 4. Interaction Service
- **File**: `Services/InteractionService.swift`
- **Purpose**: Handle cross-filtering and user interactions
- **Dependencies**: Combine, SwiftUI

### 5. Theme Service
- **File**: `Services/ThemeService.swift`
- **Purpose**: Manage visual themes and styling
- **Dependencies**: SwiftUI, JSON parsing

## 🔧 Development Workflow

### 1. Feature Development
1. Create feature branch from `main`
2. Implement feature in appropriate directory
3. Add unit tests for new functionality
4. Update documentation if needed
5. Submit pull request

### 2. Testing Strategy
- **Unit Tests**: Test individual components and services
- **Integration Tests**: Test component interactions
- **UI Tests**: Test user workflows
- **Performance Tests**: Test with large datasets

### 3. Code Organization
- Keep related files together in appropriate directories
- Use clear, descriptive file names
- Follow Swift naming conventions
- Maintain separation of concerns

## 📊 Performance Considerations

### Memory Management
- Use lazy loading for large datasets
- Implement proper cleanup in deinit methods
- Monitor memory usage during development

### Rendering Performance
- Use SwiftUI's built-in optimizations
- Implement view recycling for large lists
- Cache rendered visuals when appropriate

### Data Processing
- Use background queues for heavy processing
- Implement pagination for large datasets
- Cache processed data to avoid recomputation

## 🔒 Security Considerations

### File Access
- Validate all file inputs
- Implement proper error handling
- Use secure file access methods

### Data Privacy
- Don't log sensitive data
- Implement proper data sanitization
- Follow macOS security guidelines

## 📱 Accessibility

### VoiceOver Support
- Add proper accessibility labels
- Implement accessibility actions
- Test with VoiceOver enabled

### Keyboard Navigation
- Support full keyboard navigation
- Implement proper focus management
- Add keyboard shortcuts for common actions

---

This structure provides a solid foundation for the macOS PBI Renderer project while maintaining flexibility for future enhancements and modifications. 