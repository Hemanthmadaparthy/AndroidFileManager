# Files — Material 3 Android File Manager

Kotlin + Jetpack Compose, Material 3 with Material You dynamic colors (Android 12+), light/dark aware.

## Features
- Browse internal storage with breadcrumb navigation and back-stack
- List and grid views
- Sort by name / date / size / type (ascending or descending), folders always first
- Show / hide hidden files
- Search recursively inside the current folder
- Category views: images, videos, audio, documents, APKs, archives
- Quick-access drawer: Downloads, Pictures, DCIM, Music, Movies, Documents
- Multi-select (long-press): copy, cut, paste, delete, rename, share, details
- Create new files and folders
- Open files with other apps (FileProvider), share files
- Folder size calculation in the details dialog
- Storage usage bar
- Handles name collisions on paste ("name (1).ext")

## Build
1. Open this folder in Android Studio (Ladybug or newer). It will generate the Gradle wrapper and sync.
2. Run on a device or emulator (minSdk 26, targetSdk 35).
3. On first launch grant "All files access" (Android 11+) or storage permission (older).

## Structure
- `FileRepository.kt` — file operations, listing, search, intents
- `FileViewModel.kt` — UI state, navigation, selection, clipboard
- `ui/FileManagerApp.kt` — all Compose screens and dialogs
- `ui/Theme.kt` — Material 3 theme

## Notes
`MANAGE_EXTERNAL_STORAGE` is required for a full file manager but Google Play restricts it
to approved use cases. Fine for sideloading or personal use.
