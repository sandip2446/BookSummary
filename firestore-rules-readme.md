# Firestore Security Rules

This file contains the Firestore security rules for the Book Summary application.

## Installation

1. Open the [Firebase Console](https://console.firebase.google.com/)
2. Select your project: `booksummary-5a18e`
3. Go to **Firestore Database** → **Rules** tab
4. Copy and paste the contents of `firestore.rules` into the rules editor
5. Click **Publish** to deploy the rules

## Rule Structure

### Data Structure
- `users/{userId}/books/{bookId}` - Individual book entries
- `users/{userId}/settings/goals` - Reading goals

### Security Features

1. **Authentication Required**: All operations require user authentication
2. **User Isolation**: Users can only access their own data
3. **Data Validation**: Book data is validated for structure and constraints
4. **Default Deny**: All other paths are denied by default

### Permissions

#### Books Collection (`/users/{userId}/books/{bookId}`)
- ✅ **Read**: Users can read their own books
- ✅ **Create**: Users can create books in their own collection
- ✅ **Update**: Users can update their own books
- ✅ **Delete**: Users can delete their own books

#### Settings Collection (`/users/{userId}/settings/{settingId}`)
- ✅ **Read**: Users can read their own settings
- ✅ **Create/Update**: Users can create/update their own settings
- ✅ **Delete**: Users can delete their own settings

### Data Validation

The rules validate:
- Required fields: `title`, `author` (must be non-empty strings)
- Optional fields: `status`, `rating`, `summary`, `tags`, `totalPages`, `pagesRead`
- Status must be one of: `reading`, `completed`, `toread`
- Rating must be between 0 and 5
- `pagesRead` cannot exceed `totalPages`

## Testing Rules

You can test these rules in the Firebase Console:
1. Go to **Firestore Database** → **Rules** tab
2. Click **Rules Playground**
3. Test various scenarios to ensure rules work as expected

## Important Notes

- These rules use **anonymous authentication** - users are automatically signed in anonymously
- Each user's data is completely isolated from other users
- The rules prevent users from accessing or modifying other users' data
- All write operations validate data structure to prevent invalid data

