List of app improvements and fixes grouped by type of change, to keep track of what needs to be updated or aligned across features.

### [UI / UX](#ui--ux)
- [ ] Replace pixelated images (.png) with `.xml` versions or `Icons` alternatives
- [ ] Change notification icon in Home screen  
- [ ] Change collection icon in bottom navigation  
- [ ] Fix cropped image issue on large screens and on rotation in `HomeScreen `
- [ ] Update “no achievements” display in the `ProfileScreen  `

### [Functionality](#functionality)
- [ ] Add a way to refresh the Home screen  
- [ ] Add a way to refresh the Post screen  
- [ ] Add a way to refresh the User screen  
-> Remark: to implement automatic refreshes, we should modify the repositories and make them return `Flow<T>` instead of just `T`

### [Data & Models](#data--models)
- [ ] Modify `Achievement` to include `tags`  
- [ ] Add a `tag` field to comments to differentiate between report and post comments, or store a list of comment IDs in the report data class  

### [State Management](#state-management)
- [ ] Add `errorMsg` and `isLoading` state to all ViewModels  
- [ ] Post and Home ViewModels can be updated later, but must follow the same pattern eventually  
