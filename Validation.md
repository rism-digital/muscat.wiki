Validation has two aspects: form validation and object validation.

### Form validation
Test case 1: User has forgotten to fill out a mandatory field (eg Composer).

### Object validation
Test case 2: The user has no right to create a record for a special libray.

## Workflow
There is a specific validate action with marc_controller_action. This can be called by an action link or in a before save action.
Result is a json with validation errors.
These should be shown in a message box.

## Todo
- [x] marc_controller_action: marc_edit_validate
- [x] marc_editor.js: marc_validate
- [x] link to marc_action on edit page
- [x] div container for marc_validator.errors
- [ ] show success of marc validator (green box)
- [x] validator for user ability to create record for his workgroup 
- [ ] cleanup of code

