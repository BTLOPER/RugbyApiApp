# Rugby API WPF Application

A modern WPF application built with .NET 10 that provides a comprehensive interface for managing rugby data, watching video content, and integrating with YouTube search functionality.

## Overview

The Rugby API WPF Application is a feature-rich desktop client that displays rugby leagues, teams, matches, and associated video content. It features a clean tabbed interface with advanced filtering, pagination, and video management capabilities.

## Prerequisites

- Visual Studio 2026 or later
- .NET 10 SDK
- api-sports.io API key (from https://api-sports.io/)
- YouTube API key (for video search functionality)

## Project Structure

```
RugbyApiApp.MAUI/
├── Views/                      # MVVM View layer
│   ├── MainWindow.xaml
│   ├── HomeTabView.xaml
│   ├── DataTabView.xaml
│   ├── WatchTabView.xaml
│   └── SettingsTabView.xaml
├── ViewModels/                 # MVVM ViewModel layer
│   ├── MainViewModel.cs
│   ├── HomeViewModel.cs
│   ├── DataViewModel.cs
│   ├── WatchViewModel.cs
│   └── SettingsViewModel.cs
├── Models/                     # Data models
├── Services/                   # Business logic services
├── Converters/                 # Value converters
├── Resources/                  # XAML resources
│   ├── SharedResources.xaml
│   └── Themes/
│       ├── LightTheme.xaml
│       └── DarkTheme.xaml
├── Documentation/              # Detailed documentation
└── README.md                   # This file
```

## Features

### 📊 Home Tab
- Application overview
- Quick statistics dashboard
- Recent activity summary

### 📋 Data Tab
- Browse leagues, seasons, teams, and matches
- Advanced filtering capabilities
- Manage favorite teams
- CRUD operations for data entities

### 🎬 Watch Tab
- Browse games with associated videos
- YouTube search integration
- Video management (add, edit, delete)
- Rating system (1-5 stars)
- Pagination with customizable page size
- Search filters (duration, definition, league)
- Favorites filtering

### ⚙️ Settings Tab
- Application preferences
- API configuration
- Theme selection (Light/Dark mode)
- User preferences

## Architecture

The application follows the **MVVM (Model-View-ViewModel)** architectural pattern:

- **View Layer** - XAML files defining the UI
- **ViewModel Layer** - Business logic and state management
- **Model Layer** - Data structures and entities
- **Services** - Data access and external API integration

### Design Principles

- ✅ Separation of Concerns
- ✅ Testable architecture
- ✅ SOLID principles
- ✅ DRY (Don't Repeat Yourself)
- ✅ Consistent patterns across all tabs

## Dark Mode Support

The application includes a user-switchable dark mode theme:

```csharp
// Access theme service
ThemeService.Instance.CurrentTheme = ThemeMode.Dark;

// Or toggle current theme
ThemeService.Instance.ToggleTheme();
```

Theme preference is automatically saved and persists across application restarts.

**Location:** See `Documentation/DARK_MODE_IMPLEMENTATION.md`

## Key Technologies

- **WPF** - Windows Presentation Foundation
- **MVVM Toolkit** - ViewModel base classes and utilities
- **RestSharp** - HTTP client for API calls
- **Entity Framework Core** - ORM for data access
- **MahApps.Metro** - Modern UI theming
- **Icon Packs** - Material Design icons
- **YouTube Data API** - Video search integration

## NuGet Dependencies

Refer to `RugbyApiApp.MAUI.csproj` for the complete list of package dependencies.

## Building and Running

### Build
```bash
dotnet build
```

### Run
```bash
dotnet run
```

### Configuration

Ensure the following environment variables are set:
- `RUGBY_API_KEY` - Your api-sports.io API key
- `YOUTUBE_API_KEY` - Your YouTube Data API key (for video search)

## Usage

### Video Management (Watch Tab)

1. **Search YouTube:**
   - Click the "Search" button
   - Optional: Set duration, definition, and league filters
   - Results display with thumbnails and metadata

2. **Add/Rate Videos:**
   - Click "Add" to add video to selected game
   - Use star rating system to rate videos (1-5 stars)
   - Click "Delete" to remove videos

3. **Pagination:**
   - Select items per page
   - Use navigation buttons or page selector
   - Current page info displayed at bottom

### Filtering (Data & Watch Tabs)

- **By League:** Select from available leagues
- **By Season:** Choose specific season
- **By Team:** Filter by team name
- **Favorites Only:** Toggle to show only favorite items

### Data Management (Data Tab)

- Add new teams, matches, or leagues
- Edit existing records
- Delete obsolete data
- View relationships between entities

## Documentation

Comprehensive documentation is available in the `Documentation/` folder:

- `DARK_MODE_IMPLEMENTATION.md` - Theme system details
- `DARK_MODE_USAGE.md` - User and developer theme usage
- `ARCHITECTURE_DIAGRAM.md` - System architecture visualization
- And more detailed guides...

## API Integration

### api-sports.io
The application fetches rugby data from api-sports.io:
- Teams and players
- Match schedules and results
- League information
- Season data

### YouTube Data API
Integrates with YouTube for:
- Video search by team/match
- Video metadata (duration, likes, views)
- Channel information

## Troubleshooting

### Videos not loading?
- Verify YouTube API key is set correctly
- Check network connectivity
- Review API rate limits

### Data not displaying?
- Verify RUGBY_API_KEY environment variable is set
- Check api-sports.io API status
- Ensure internet connection is active

### Theme not persisting?
- Check that `Properties.Settings` is properly configured
- Verify user profile has write permissions
- Review `ThemeService` logs

## Contributing

When adding new features:

1. Follow the existing MVVM pattern
2. Create corresponding View and ViewModel files
3. Place UI elements in `Resources/SharedResources.xaml` if reusable
4. Document significant changes
5. Ensure build succeeds without warnings

## Build Status

✅ **Builds successfully with .NET 10**
✅ **All XAML bindings functional**
✅ **MVVM pattern consistently applied**

## License

This application is provided as-is for educational and professional use.

---

**Application Version:** 1.0  
**Build Framework:** .NET 10  
**UI Framework:** WPF  
**Architecture:** MVVM  
**Last Updated:** 2025

For detailed technical documentation, see the `Documentation/` folder.
