# Loading States Implementation Guide

## Overview

This document describes the comprehensive loading states implementation across the Pronunciation Coach app. The implementation provides consistent, user-friendly loading indicators that improve the overall user experience.

## Implementation Summary

### ✅ Completed Features

1. **Reusable Loading Components** (`app/lib/core/common/loading_widgets.dart`)
   - `FullScreenLoader` - Full-screen overlay with optional message
   - `LoadingButton` - Button with integrated loading state
   - `SkeletonCard` - Shimmer effect skeleton for cards
   - `SkeletonText` - Shimmer effect skeleton for text
   - `SkeletonListItem` - Skeleton for list items
   - `LoadingOverlay` - Overlay that can wrap any widget
   - `InlineLoader` - Small inline loading indicator

2. **Quiz Pages**
   - ✅ Audio Quiz Home Page - Skeleton loaders, loading overlay, button states
   - ✅ Audio Quiz Question Page - Button loading, audio playback loading, duplicate prevention

3. **Dashboard**
   - ✅ User Progress Dashboard - Skeleton loaders for all sections
   - ✅ Error states with retry buttons

4. **Authentication**
   - ✅ Login Page - LoadingButton integration
   - ✅ Sign Up Page - LoadingButton integration

5. **Profile**
   - ✅ Profile Page - Skeleton loaders for achievements section

## Component Details

### LoadingButton

A button component that automatically shows a loading spinner when `isLoading` is true and disables interaction to prevent duplicate actions.

**Usage:**
```dart
LoadingButton(
  onPressed: _handleAction,
  text: 'Submit',
  icon: Icons.check,
  isLoading: _isLoading,
  backgroundColor: AppColors.primary,
)
```

**Features:**
- Automatic disabled state during loading
- Integrated spinner with brand colors
- Prevents duplicate taps/requests
- Consistent styling across the app

### Skeleton Loaders

Skeleton loaders provide visual feedback that content is loading, showing the structure of the content that will appear.

**Usage:**
```dart
// For cards
SkeletonCard(height: 120)

// For text
SkeletonText(width: 200, height: 16)

// For list items
SkeletonListItem(hasIcon: true, hasSubtitle: true)
```

**Features:**
- Shimmer animation effect
- Matches content structure
- Brand-consistent colors
- Smooth animations

### LoadingOverlay

An overlay component that can wrap any widget to show a loading state.

**Usage:**
```dart
LoadingOverlay(
  isLoading: _isLoading,
  message: 'Loading data...',
  child: YourContentWidget(),
)
```

## Implementation Patterns

### 1. Preventing Duplicate Actions

All async operations now check loading state before executing:

```dart
Future<void> _handleAction() async {
  if (_isLoading) return; // Prevent duplicate requests
  
  setState(() {
    _isLoading = true;
  });
  
  try {
    // Perform async operation
  } finally {
    if (mounted) {
      setState(() {
        _isLoading = false;
      });
    }
  }
}
```

### 2. Loading State Management

Each page maintains its own loading state:

```dart
bool _isLoading = false;
bool _isSubmitting = false; // For specific actions
bool _isGeneratingQuiz = false; // For specific operations
```

### 3. Error Handling with Retry

Error states include retry functionality:

```dart
if (_error != null) {
  return ErrorView(
    error: _error!,
    onRetry: _loadData,
  );
}
```

## Pages Updated

### Quiz Pages

1. **Audio Quiz Home Page** (`audio_quiz_home_page.dart`)
   - Skeleton loaders while loading difficulties
   - Loading overlay when generating quiz
   - Disabled refresh button during loading
   - Empty state with retry option

2. **Audio Quiz Question Page** (`audio_quiz_question_page.dart`)
   - LoadingButton for submit action
   - Loading indicator for audio playback
   - Disabled state during submission
   - Prevents duplicate submissions

### Dashboard

1. **User Progress Dashboard** (`user_progress_dashboard.dart`)
   - Skeleton loaders for all sections
   - Loading state for data fetching
   - Error states with retry
   - Guest user handling

### Authentication

1. **Login Page** (`login_page.dart`)
   - LoadingButton for sign-in
   - Existing LoadingSystem integration maintained
   - Disabled state during authentication

2. **Sign Up Page** (`signin_page.dart`)
   - LoadingButton for account creation
   - Existing LoadingSystem integration maintained
   - Disabled state during registration

### Profile

1. **Profile Page** (`profile_page.dart`)
   - Skeleton loaders for achievements
   - Loading state for user progress
   - Error states with retry

## Brand Guidelines

All loading components follow the app's brand guidelines:

- **Primary Color**: `AppColors.primary` (Blue #3B82F6)
- **Animation Duration**: 1500ms for shimmer effects
- **Border Radius**: 12px for cards, 4px for text skeletons
- **Spacing**: Consistent with app's spacing system

## Testing Checklist

### Manual Testing

- [ ] Test loading states on slow network (throttle in DevTools)
- [ ] Test duplicate action prevention (rapid taps)
- [ ] Test error states and retry functionality
- [ ] Test loading states across all screens
- [ ] Test offline mode behavior
- [ ] Verify loading states appear quickly (< 100ms)
- [ ] Verify smooth animations
- [ ] Test on different screen sizes

### Edge Cases

- [ ] Network timeout scenarios
- [ ] Rapid navigation during loading
- [ ] App backgrounding during async operations
- [ ] Memory pressure scenarios
- [ ] Multiple simultaneous async operations

## Future Improvements

1. **Pull-to-Refresh**: Add RefreshIndicator to scrollable lists
2. **Optimistic Updates**: Show immediate feedback for certain actions
3. **Progressive Loading**: Load content in stages for better perceived performance
4. **Caching**: Cache loaded data to reduce loading states
5. **Skeleton Variants**: More specific skeleton types for different content

## Performance Considerations

- Skeleton loaders use efficient animations
- Loading states are lightweight and don't impact performance
- Shimmer effects use optimized gradient animations
- Loading overlays don't block UI thread

## Accessibility

- Loading indicators are visible and clear
- Screen readers announce loading states
- Color contrast meets WCAG guidelines
- Loading states don't trap focus

## Maintenance

### Adding Loading States to New Features

1. Import loading widgets:
```dart
import '../../../../core/common/loading_widgets.dart';
```

2. Add loading state variable:
```dart
bool _isLoading = false;
```

3. Wrap async operations:
```dart
setState(() => _isLoading = true);
try {
  // async operation
} finally {
  setState(() => _isLoading = false);
}
```

4. Use LoadingButton or LoadingOverlay in UI

### Updating Existing Loading States

1. Replace `CircularProgressIndicator` with appropriate skeleton loader
2. Replace `ElevatedButton` with `LoadingButton`
3. Add duplicate action prevention
4. Add error handling with retry

## Related Files

- `app/lib/core/common/loading_widgets.dart` - All loading components
- `app/lib/core/common/colors.dart` - Brand colors
- `app/lib/core/common/text_styles.dart` - Text styling

## Notes

- All loading states respect the `mounted` check before `setState`
- Loading states are cleared in `finally` blocks to ensure cleanup
- Error messages are user-friendly, not technical
- Loading indicators use brand colors for consistency

