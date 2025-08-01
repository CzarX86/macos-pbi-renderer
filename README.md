# 🍎 macOS PBI Renderer

A native macOS application for rendering and interacting with PowerBI reports (.pbip files) without requiring PowerBI Desktop or web access.

## 📋 Project Overview

The macOS PBI Renderer is a SwiftUI-based application that allows users to open, view, and interact with PowerBI report files (.pbip) directly on macOS. This project aims to provide a lightweight, native alternative to PowerBI Desktop for macOS users who need to view and analyze PowerBI reports without the full PowerBI ecosystem.

### 🎯 Key Features

- **Native macOS Experience**: Built with SwiftUI for seamless integration
- **PBIP File Support**: Direct parsing and rendering of PowerBI report files
- **Interactive Visuals**: Charts, tables, and slicers with full interactivity
- **Cross-Filtering**: Dynamic filtering between report elements
- **Performance Optimized**: Efficient rendering for large datasets
- **Offline Capability**: View reports without internet connection
- **Export Options**: Save reports in various formats

### 🚀 Target Users

- **Business Analysts**: Quick report viewing and analysis
- **Executives**: Dashboard review without PowerBI installation
- **Developers**: Testing and debugging PowerBI reports
- **Mac Users**: Native PowerBI experience on macOS

## 🏗️ Architecture

```
macos-pbi-renderer/
├── PBIXReader.xcodeproj/          # Xcode project
├── PBIXReader/
│   ├── App/                       # App entry point
│   ├── Models/                    # Data models
│   ├── Views/                     # SwiftUI views
│   ├── ViewModels/                # Business logic
│   ├── Services/                  # Core services
│   ├── Utils/                     # Utilities
│   └── Resources/                 # Assets and resources
├── Tests/                         # Unit and UI tests
└── Documentation/                 # Project documentation
```

### Core Components

1. **PBIP Parser**: Extracts data and metadata from .pbip files
2. **Visual Renderer**: Converts PowerBI visuals to SwiftUI components
3. **Data Engine**: Processes and manages report data
4. **Interaction Manager**: Handles cross-filtering and user interactions
5. **Theme System**: Manages visual styling and themes

## 🚀 Implementation Plan

### Phase 1: Foundation (Weeks 1-2)
**Goal**: Basic app structure and PBIP parsing

#### Tasks
- [ ] Create Xcode project with SwiftUI
- [ ] Set up basic app structure and navigation
- [ ] Implement PBIP file parser
- [ ] Create data models for reports and visuals
- [ ] Add file browser integration
- [ ] Basic error handling

#### Deliverables
- [ ] App launches and shows welcome screen
- [ ] Can select and parse PBIP files
- [ ] Basic data models populated
- [ ] Error messages for invalid files

#### Success Criteria
- PBIP parsing success rate > 95%
- App startup time < 3 seconds
- No crashes on valid PBIP files

---

### Phase 2: Visual Rendering (Weeks 3-4)
**Goal**: Render basic PowerBI visuals

#### Tasks
- [ ] Implement visual renderer engine
- [ ] Create chart components (column, bar, line)
- [ ] Create table component with sorting
- [ ] Create slicer/filter components
- [ ] Implement basic layout system
- [ ] Add theme support

#### Deliverables
- [ ] Charts render correctly with mock data
- [ ] Tables display data with sorting
- [ ] Slicers work as interactive filters
- [ ] Visuals positioned correctly on dashboard

#### Success Criteria
- Visual rendering accuracy > 90%
- Layout matches PowerBI Desktop
- Interactive elements respond to user input

---

### Phase 3: Interactivity (Weeks 5-6)
**Goal**: Add interactive features and data processing

#### Tasks
- [ ] Implement cross-filtering between visuals
- [ ] Create data processing engine
- [ ] Add real-time data updates
- [ ] Implement visual state management
- [ ] Add performance optimizations
- [ ] Implement caching system

#### Deliverables
- [ ] Cross-filtering works between all visuals
- [ ] Data updates in real-time
- [ ] Smooth interactions with large datasets
- [ ] Cached data for performance

#### Success Criteria
- Cross-filtering response time < 100ms
- Memory usage < 500MB for typical reports
- No lag during interactions

---

### Phase 4: Polish & Testing (Weeks 7-8)
**Goal**: Final polish, testing, and bug fixes

#### Tasks
- [ ] Comprehensive error handling
- [ ] Performance optimization
- [ ] Memory management improvements
- [ ] User experience refinements
- [ ] Testing with various PBIP files
- [ ] Bug fixes and stability improvements

#### Deliverables
- [ ] Stable, production-ready app
- [ ] Comprehensive error messages
- [ ] Optimized performance
- [ ] Tested with multiple PBIP files

#### Success Criteria
- Crash rate < 1%
- All basic PowerBI visuals render correctly
- Smooth user experience on various Mac models

## 📊 Progress Tracking

### Overall Progress
- [ ] **Phase 1**: Foundation (0/6 tasks completed)
- [ ] **Phase 2**: Visual Rendering (0/6 tasks completed)
- [ ] **Phase 3**: Interactivity (0/6 tasks completed)
- [ ] **Phase 4**: Polish & Testing (0/6 tasks completed)

### Current Sprint
**Sprint**: Phase 1 - Foundation
**Duration**: Weeks 1-2
**Progress**: 0/6 tasks completed

### Next Milestone
**Milestone**: Basic PBIP Parser
**Target Date**: End of Week 2
**Status**: Not Started

## 🛠️ Technical Stack

- **Language**: Swift 5.9+
- **Framework**: SwiftUI
- **Platform**: macOS 13.0+
- **Charts**: SwiftUI Charts (iOS 16+)
- **Data Processing**: Foundation framework
- **File Handling**: FileManager, URLSession
- **Performance**: Combine, async/await

## 🔧 Development Setup

### Prerequisites
- macOS 13.0 or later
- Xcode 15.0 or later
- Swift 5.9 or later

### Installation
1. Clone the repository
```bash
git clone https://github.com/yourusername/macos-pbi-renderer.git
cd macos-pbi-renderer
```

2. Open in Xcode
```bash
open PBIXReader.xcodeproj
```

3. Build and run
```bash
# In Xcode: Cmd + R
# Or via command line:
xcodebuild -scheme PBIXReader -configuration Debug
```

## 📋 Testing Checklist

### PBIP File Compatibility
- [ ] Test with simple PBIP files
- [ ] Test with complex multi-page reports
- [ ] Test with large datasets
- [ ] Test with custom themes
- [ ] Test with embedded images/resources

### Visual Types
- [ ] Column charts
- [ ] Bar charts
- [ ] Line charts
- [ ] Tables
- [ ] Slicers/filters
- [ ] Text boxes
- [ ] Shapes

### Interactivity
- [ ] Cross-filtering between visuals
- [ ] Slicer interactions
- [ ] Table sorting
- [ ] Chart interactions
- [ ] Real-time updates

### Performance
- [ ] Large dataset handling (>100k rows)
- [ ] Memory usage monitoring
- [ ] Startup time optimization
- [ ] Visual rendering performance
- [ ] Interaction responsiveness

## 🐛 Known Issues

### Current Limitations
- Only supports basic chart types (column, bar, line)
- No drill-down functionality
- Limited custom visual support
- No export capabilities

### Planned Fixes
- [ ] Add support for more chart types
- [ ] Implement drill-down functionality
- [ ] Add custom visual rendering
- [ ] Add export features

## 🤝 Contributing

### Development Guidelines
1. Follow Swift style guidelines
2. Write unit tests for new features
3. Update documentation for API changes
4. Test on multiple macOS versions
5. Ensure accessibility compliance

### Pull Request Process
1. Create feature branch from `main`
2. Implement feature with tests
3. Update documentation
4. Submit pull request
5. Code review and approval
6. Merge to `main`

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Microsoft PowerBI team for the PBIP format
- SwiftUI community for chart implementations
- macOS development community for guidance

## 📞 Support

- **Issues**: [GitHub Issues](https://github.com/yourusername/macos-pbi-renderer/issues)
- **Discussions**: [GitHub Discussions](https://github.com/yourusername/macos-pbi-renderer/discussions)
- **Email**: support@macos-pbi-renderer.com

---

**Status**: 🚧 In Development  
**Version**: 0.1.0  
**Last Updated**: January 2025 