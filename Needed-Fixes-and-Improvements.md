
List of app improvements and fixes grouped by type of change, to keep track of what needs to be updated or aligned across features.
This page is **not a replacement for the Scrum board**, it’s a lightweight place to note UI or architectural tweaks, alignment issues, or small ideas that don’t yet justify a dedicated issue.

### [UI / UX](#ui--ux)
- [ ] Replace pixelated images (.png) with `.xml` versions or `Icons` alternatives  
  [status: pending]()
- [ ] Change notification icon in Home screen  
  [status: ongoing](https://github.com/wildex-swent/wildex-app/pull/111) — [#111](https://github.com/wildex-swent/wildex-app/pull/111)
- [ ] Change collection icon in bottom navigation  
  [status: ongoing](https://github.com/wildex-swent/wildex-app/pull/111) — [#111](https://github.com/wildex-swent/wildex-app/pull/111)
- [ ] Fix cropped image issue on large screens and on rotation in `HomeScreen`  
  [status: pending]() 
- [ ] Update “no achievements” display in the `ProfileScreen`  
  [status: ongoing](https://github.com/wildex-swent/wildex-app/pull/111) — [#111](https://github.com/wildex-swent/wildex-app/pull/111)

### [Functionality](#functionality)
- [ ] Add a way to refresh the Home screen  
  [status: ongoing](https://github.com/wildex-swent/wildex-app/pull/111) — [#111](https://github.com/wildex-swent/wildex-app/pull/111)
- [ ] Add a way to refresh the Post screen  
  [status: ongoing](https://github.com/wildex-swent/wildex-app/pull/111) — [#111](https://github.com/wildex-swent/wildex-app/pull/111)
- [ ] Add a way to refresh the User screen  
  [status: ongoing](https://github.com/wildex-swent/wildex-app/pull/111) — [#111](https://github.com/wildex-swent/wildex-app/pull/111)

### [Data & Models](#data--models)
- [ ] Modify `Achievement` to include `tags`  
  [status: ongoing](https://github.com/wildex-swent/wildex-app/pull/108) — [#108](https://github.com/wildex-swent/wildex-app/pull/111)
- [ ] Add a `tag` field to comments to differentiate between report and post comments, or store a list of comment IDs in the report data class  
  [status: pending]()

### [State Management](#state-management)
- [ ] Add `errorMsg` and `isLoading` state to the ViewModels of Post and Home Screens  
  [status: pending]()  
- [ ] To implement automatic refreshes, modify the repositories and make them return `Flow<T>` instead of just `T`  
  [status: pending]()
