Confirm button it's suggested when confirmation is needed. It's the case of a row deletion or to confirm the email sending.

### Example
![Example](https://github.com/masterix21/x-blade-components/blob/master/examples/button/confirm.gif?raw=true)

### Usage
```blade
<x-bc-button:confirm wire:click="deleteRow" />
```

### Scopes
- `slot`: will change the default button
- `confirm-button`: will change the confirm button
- `cancel-button`: will change the cancel button
- `prepend`: will prepend other elements before the confirm button
- `append`: will append other elements before the confirm button
