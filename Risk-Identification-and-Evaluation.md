This document lists possible risks for the Wildex project, how serious they are, how likely they are to happen, and how we plan to handle them.

Risk | Description | Impact | Likelihood | How to Handle | Notes
-- | -- | -- | -- | -- | --
Unfamiliar Technology (Computer Vision) | Using computer vision to identify animals from photos | High | High | Try out available APIs (Google, Microsoft, TensorFlow) and make a small test project first | Make sure it works well and fast
Offline Functionality | Making sure the app works when the user has no internet | Medium | Medium | Save data on the device and sync when back online | Some features will not work offline
GPS / Sensor Permissions | Users may not allow camera or GPS access | Medium | High | Explain clearly why permissions are needed and handle cases where they are denied | Test app without access
User Data Safety | Storing user collections, photos, and location | High | Medium | Keep data safe using Firebase settings and encryption | Important for all users
Rescue Alerts | Rescue notifications might be delayed or fail | High | Low | Test notifications, use retries if something fails | Critical for professional users
Many Users | Handling many users and lots of sightings at the same time | Medium | Medium | Organize database well and test performance | Important if app becomes popular
User Roles | Mistakes in who can see professional reports | High | Low | Test permissions carefully for different types of users | Prevents mistakes or leaks
Offline Photos | Storing photos when offline might fail | Medium | Medium | Limit storage, handle syncing carefully | Could affect user experience
App Usability | Users may not understand how to use the app | Medium | Medium | Test app with users and give clear instructions | Helps users stay engaged
Fake Animal Photos | Users might upload pictures of printed images or screens instead of real animals | Medium | High | Improve computer vision to detect fakes, add moderation checks | Could reduce data quality
Offline Accounts | How to keep the user account accessible in offline mode | Medium | Medium | Cache account data locally and sync with server when online | Security must be considered
App Aesthetics | App may not look attractive or modern | Low | Medium | Improve UI/UX design, follow design guidelines | Important for user engagement
Content Moderation | How to moderate contents | High | Medium | Don’t accept non-animal images, maybe add moderators or automatic filters | Prevents misuse and keeps data reliable
