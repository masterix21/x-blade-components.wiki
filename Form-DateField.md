Render an input field that allow date value(s), and display a calendar using [Flatpickr](https://flatpickr.js.org/).

### Properties

| name | type | default value | description |
|-|-|-|-|
| id | ?string | null | Field ID |
| name | ?string | null | Field name |
| label | ?string | null | Label visible on the form |
| errorBag | ?string | null | Error field returned from the bag |
| disabled | bool | false | Determs if the field is disable (or not) |
| readOnly | bool | false | Determs if the field is read-only (or not) |
| value | mixed | null | Field value |
| placeholder | ?string | null | Field placeholder |
| hint | ?string | null | Hint text shown above the form component |
| help | ?string | null | Hint text shown after the form component |
| valueFormat | ?string | null | Input form value |
| displayFormat | ?string | null | Alternative value shown to the UI |
| mode | ?string | null | Determs if the calendar will works as single value (default), range or multiple values. |

### Usage
```blade
<x-bc-form:date-field label="Date field" error-bag="dateField" value-format="Y-m-D" display-format="d/m/Y" />
```

or, if you use Laravel Livewire:
```blade
<x-bc-form:date-field label="Date field" error-bag="dateField" value-format="Y-m-D" display-format="d/m/Y" wire:model.lazy="moneyField" />
```

### Scopes

- `prepend`
- `append`

Example:
```blade
<x-bc-form:date-field>
    <x-slot name="prepend">Prepend</x-slot>
    <x-slot name="append">Append</x-slot>
</x-bc-form:date-field>
```