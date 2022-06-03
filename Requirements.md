## Version 0.1 Requirements

### Syntax Highlighting
- [ ] Improve CLS to include embedded code types
- [ ] Support other ICS types
- [ ] Provide custom theme(s) specific to ObjectScript
- [ ] Provide ability to customise theme

### UI
- [ ] Resize dragbars
- [ ] Collapse explorer / focus mode
- [ ] Mask an area leading into a menu section to allow diagonal mouse movements (prevent menu closing when mouse movement is not precise)

### File Menu
- [ ] Save All
- [ ] Save As
- [ ] Save Copy As
- [ ] Rename
- [ ] Auto Save
- [ ] Print

### Edit Menu

- [ ] Undo / Redo
- [ ] Cut, Copy, Paste, Delete
- [ ] Select All
- [ ] Find / Replace
- [ ] Search in Files

### View Other Code

- [ ] View > View Other Code
- [ ] Add quick button
- [ ] Add context menu (specify other name / type)
- [ ] View DTL Other
  - [ ] DTL by default  
  - [ ] DTL other opens CLS  
  - [ ] CLS other opens INT
- [ ] DTL Save  
  - [ ] Save on DTL generates XML into "result" element  
  - [ ] Inject XML into CLS and save CLS  
  - [ ] DTL and CLS need to be opened at same time and sync'd as a symbiotic entity

### Build
- [ ] Compile All

### Tools
- [ ] Export(s)
- [ ] Integrate "classic" Add-ins
  - [ ] .NET Gateway Wizard
  - [ ] Java Gateway Wizard
  - [ ] SOAP Wizard
  - [ ] XML Schema Wizard
  - [ ] XSL Transform Wizard

### Utilities
- [ ] Launch Management Portal
- [ ] Launch Web Terminal (show option only if installed)

## Version 0.2 Requirements

### Code Tracker
- [ ] Code tracking class - A really simple "never lose an important change" solution
  - [ ] Trigger on item save
  - [ ] Harvest snapshots of changed code into a history log (start / end states of a code session)
  - [ ] Deep freeze code items that are tagged into a project version
  - [ ] Clean up older items. Keep frozen items / final version that day / that week / that month, depending on time elapsed

### Code Difference
- [ ] A solution to view tracked versions and compare to current version (model on WebStorm IDE solution)
      
### Projects

- [ ] Never auto open project items :)
- [ ] Create an abstract project class with augmented meta data
  - [ ] Track version numbers (tags)
  - [ ] Track items in a tagged version (CompilationSignature)
  - [ ] Pack into native $list projection and store as Base64 in XDATA (will have read / management views) 
- [ ] Explorer Panel
  - [ ] Add Project name to explorer title
  - [ ] Add Recent Projects to explorer quick menu
- [ ] Project Menu Actions
- [ ] Project Management Page

## General Requirements (not yet pinned to a version)

### General
- [ ] ZPM Install
- [ ] Move class page data into API functions (reduce to a single index page)
- [ ] Move client code towards TypeScript (when the design is stable) and build tools
- [ ] Move action code into a redux library
- [ ] Create a unit test solution around redux action
- [ ] Move UI widgets into a separate vanilla library for reuse
- [ ] Integrate Web Terminal
- [ ] Improve recovery from F5 events (recover to the previous state)
- [ ] Save and name an edit session / workspace (opened documents, position, settings)
- [ ] Open / swap seemlessly between named edit sessions / workspaces
- [ ] CSP Preview with "on compile" reloading 
- [ ] Code suggestion / completion
- [ ] Type checking
- [ ] Built in refactoring
- [ ] Integration Debugger (time traveller)
- [ ] Live coding
- [ ] Integrated Unit Testing
 




