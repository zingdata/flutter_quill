# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Flutter Quill is a rich text WYSIWYG editor built for Android, iOS, web, and desktop platforms. It's based on the Quill Delta format and provides a customizable editor with toolbar controls for rich text editing.

This is a **mature, production-ready package** published to pub.dev. The project currently prioritizes bug fixes and code quality improvements over new features.

## Essential Commands

### Development
```bash
# Run the example app
cd example && flutter run

# Run tests (main package)
flutter test

# Run tests for all packages
flutter test
flutter test --working-directory=flutter_quill_extensions
flutter test --working-directory=flutter_quill_test

# Analyze code
flutter analyze

# Format code
dart format .

# Apply automated fixes
dart fix --apply
```

### Pre-commit Checks
```bash
# Run comprehensive pre-push checks (includes analyze, test, format, build)
dart ./scripts/before_push.dart
```

### Working with Translations
```bash
# Verify translation completeness
dart ./scripts/translations_check.dart

# Regenerate translation files
dart ./scripts/regenerate_translations.dart
```

## Architecture Overview

### Core Components

**Document Model (Delta-based)**
- Uses Quill Delta format for document representation
- `QuillController` manages document state and operations
- `Document` class contains Delta operations and attributes
- Delta operations: insert, delete, retain, format

**Editor Rendering Pipeline**
```
QuillEditor (wrapper)
  → RawEditor (core editor state)
    → _Editor (MultiChildRenderObjectWidget)
      → RenderEditor (custom RenderBox)
        → EditableTextLine/TextBlock (individual segments)
          → RenderEditableTextLine (selection & caret rendering)
            → TextLine (actual text rendering via RichTextProxy)
```

**Key Classes**
- `QuillController`: Central controller managing document state, selection, and operations
- `RawEditor`/`RawEditorState`: Core editor implementation with mixins for clipboard, keyboard, gestures
- `RenderEditor`: Custom RenderBox coordinating multi-line rendering and selection
- `RenderEditableTextLine`: Handles text selection, caret, and decorations per line
- `Document`: Contains Delta operations and provides insert/delete/format methods

**Toolbar System**
- `QuillSimpleToolbar`: Default toolbar implementation
- `QuillToolbar*Button`: Individual button widgets for formatting actions
- Toolbar commands the controller, which updates the document and triggers re-render
- Custom toolbar buttons can be added via configuration

### Directory Structure

```
lib/src/
├── common/          # Shared utilities and extensions
├── controller/      # QuillController and related state management
├── delta/           # Delta operations and utilities
├── document/        # Document model and node tree
├── editor/          # Core editor widgets (QuillEditor, RawEditor, RenderEditor)
├── l10n/            # Localization files (58 languages)
├── rules/           # Business logic for delta operations (e.g., line split rules)
└── toolbar/         # Toolbar widgets and button implementations
```

### Multi-Package Repository

This is a mono-repo containing related packages:
- `flutter_quill` (main package)
- `flutter_quill_extensions` (image/video embed blocks)
- `flutter_quill_test` (testing utilities)
- `quill_native_bridge` (platform-specific APIs)
- `dart_quill_delta` (Delta implementation)

## Code Style

Follow the strict lint rules in `analysis_options.yaml`:
- Prefer single quotes
- Prefer const constructors
- Prefer final fields and locals
- Use relative imports
- Omit local variable types where possible
- Always declare return types
- Sort constructors first

## Testing

- Tests are organized by feature in `test/` directory
- Widget tests for UI components
- Unit tests for document operations and controllers
- Use `flutter_quill_test` package for testing utilities
- See `test/bug_fix_test.dart` for regression test examples

## Important Constraints

**Version Management**
- Never modify `version` in `pubspec.yaml` (handled by maintainers/CI)
- Add changes to `Unreleased` section in `CHANGELOG.md` using Keep a Changelog format
- Follow semantic versioning

**Contribution Policy**
- Prioritize bug fixes and code quality over new features
- Large feature additions require prior discussion via issue
- Breaking changes may occur in non-major versions with migration guides

**Platform Configuration**
- Android requires FileProvider setup in `AndroidManifest.xml` for clipboard image support
- See README.md platform setup section for details

## Key Implementation Details

**Custom Rendering**
- Uses custom RenderBox (`RenderEditor`, `RenderEditableTextLine`) for performance
- Implements Flutter's text selection and editing protocols
- Uses CompositedTransformTarget for overlay positioning
- Proxy boxes mimic child properties while adding custom behavior

**Text Selection & Gestures**
- EditorTextSelectionGestureDetectorBuilder handles tap/drag gestures
- TextSelection converted to render boxes via `getBoxesForSelection()`
- Mobile context menu via `EditorTextSelectionOverlay`
- Keyboard shortcuts via Flutter's Actions/Intents system

**Document Operations**
- All edits go through QuillController methods
- Controller notifies 15+ listeners on changes
- History (undo/redo) managed by controller
- Custom rules can intercept and modify operations

**Embed Blocks**
- Custom embed blocks via `embedBuilder` parameter
- `flutter_quill_extensions` provides image/video implementations
- Embeds are Delta operations with block-level rendering

## Localization

- 58+ language translations in `lib/src/l10n/`
- Uses Flutter's localization system
- Must add `FlutterQuillLocalizations.delegate` to app
- Translation completeness checked via `scripts/translations_check.dart`

## Reference Documentation

For deeper understanding, see:
- `doc/code_introduction.md` - Detailed code walkthrough
- `CONTRIBUTING.md` - Contribution guidelines
- README.md - Usage examples and API documentation
- Example app at `example/lib/main.dart`
