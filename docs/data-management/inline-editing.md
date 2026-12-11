---
title: Inline Editing
description: Edit cells in a popover, validate them and save them to the model, refreshing only the edited cell.
---

# Inline Editing

[[toc]]

## Introduction

`editable()` turns a cell into an inline editor. Clicking the cell opens a popover; the value is validated with Laravel rules, saved to the model, and only that cell is re-rendered.

Unlike [Edit on click](/data-management/editing-data.html#edit-on-click), inline editing saves for you: on an Eloquent datasource there is nothing to write in `onPluginUpdated()`. The two are separate plugins, so grids that use `editOnClick()` keep working as before.

```php [app/Livewire/ProductTable.php]
use PowerComponents\LivewirePowerGrid\Column;

public function columns(): array
{
    return [
        Column::make('Name', 'name')
            ->editable() // [!code ++:2]
            ->rules(['required', 'string', 'max:255']),
    ];
}
```

The plugin is registered by default. Enter or the save button saves (in a textarea, only the button), Escape cancels, and a rejected value shows the first validation error in the popover without saving.

## Editors

Pick the editor that matches the column type:

| Method | Editor | Value saved |
| --- | --- | --- |
| `editable()` / `editableAsText()` | Text input | `string` |
| `editableAsTextarea()` | Textarea | `string` |
| `editableAsNumber()` | Number input | numeric |
| `editableAsDate()` | Date picker | `Y-m-d` |
| `editableAsDateTime()` | Date and time picker | `Y-m-d H:i` |
| `editableAsTime()` | Time picker | `H:i` |
| `editableAsCheckbox()` | Checkbox, saves on change | `bool` |
| `editableAsToggle()` | Toggle switch, saves on change | `bool` |
| `editableAsDropdown($options)` | Select, saves on change | one option value |
| `editableAsMultiSelect($options)` | Multi select | list of option values |

Date, date-time and time editors use [Flatpickr](/powergrid/configuration-options.html#flatpickr) when it is loaded, and the browser's native inputs otherwise.

### Options

`editableAsDropdown()` and `editableAsMultiSelect()` take the options as `value => label` pairs, a list of `['value' => ..., 'label' => ...]`, or a closure that returns either:

```php [app/Livewire/ProductTable.php]
Column::make('Status', 'status')
    ->editableAsDropdown(['draft' => 'Draft', 'published' => 'Published']),

Column::make('Category', 'category_id')
    ->editableAsDropdown(fn () => Category::pluck('name', 'id')),

Column::make('Tags', 'tags')
    ->editableAsMultiSelect([
        ['value' => 'news', 'label' => 'News'],
        ['value' => 'events', 'label' => 'Events'],
    ]),
```

The closure runs once per render.

## Validation

`rules()` takes an array, a `|` string, or a closure that receives the model and returns the rules:

```php [app/Livewire/ProductTable.php]
Column::make('Price', 'price')
    ->editableAsNumber()
    ->rules(['required', 'numeric', 'min:0']),

Column::make('SKU', 'sku')
    ->editable()
    ->rules(fn (Product $product) => [
        'required',
        Rule::unique('products', 'sku')->ignore($product->id),
    ]),
```

Each editor also adds its own type check: `string` for text, `numeric` for number, the date or time format for pickers, `boolean` for checkbox and toggle, and the option values for dropdown and multi select (the current value is always accepted). Without `required` in your rules, an empty value is saved as `null`.

Call `withoutEditorRules()` to drop the editor's type check and keep only yours. The date-time and time formats are always checked.

The error message uses the column title as the attribute name.

## Saving

On an Eloquent datasource the value is set on the model attribute and saved with `save()`, so casts, mutators and model events run. The model is loaded through the table's own `datasource()`, so a row the user cannot see cannot be edited.

Use `saveUsing()` when the value does not map to one attribute: a relation, a computed field, or an action class.

```php [app/Livewire/ProductTable.php]
Column::make('Tags', 'tags')
    ->editableAsMultiSelect(fn () => Tag::pluck('name', 'id'))
    ->saveUsing(fn (Product $product, array $value) => $product->tags()->sync($value)),
```

`saveUsing()` is required for relation fields (`category.name`) and aliased columns. The primary key is never saved.

On a Collection or array datasource without `saveUsing()`, the edit is handed to [`onPluginUpdated()`](/data-management/editing-data.html#handling-updates) with the plugin name `inlineEdit` and `['id', 'field', 'value']` params.

### After a save

`afterEdit()` on the column, or the `after:` argument of any `editable*()` method, runs after a successful save:

```php [app/Livewire/ProductTable.php]
Column::make('Name', 'name')
    ->editable()
    ->afterEdit(fn (Product $product, $value) => activity()->performedOn($product)->log('renamed')),
```

To react to every inline edit of the table, override `afterEdit()` on the component. It runs after the column's own callback:

```php [app/Livewire/ProductTable.php]
public function afterEdit(mixed $record, string $field, mixed $value): void
{
    $this->dispatch('product-updated', id: $record->id);
}
```

The order is: `rules()` closure, validation, `saveUsing()` or `save()`, column `afterEdit()`, component `afterEdit()`.

## Refreshing the row

After a save only the edited cell is re-rendered, read again through `datasource()` and `fields()`. When other columns are computed from the edited value (a total, a status badge), re-render the whole row:

```php [app/Livewire/OrderTable.php]
Column::make('Quantity', 'quantity')
    ->editableAsNumber()
    ->refreshRowOnEdit(), // [!code ++]
```

A rejected value re-renders nothing.

## Locking rows

Pass a boolean or a closure that receives the row as the first argument of any `editable*()` method:

```php [app/Livewire/ProductTable.php]
Column::make('Name', 'name')
    ->editable(auth()->user()->can('update-products')),

Column::make('Price', 'price')
    ->editableAsNumber(fn (Product $product) => ! $product->is_locked),
```

Existing `Rule::editOnClick()` [row rules](/table-structure/conditional-rules.html) also lock inline editors:

```php [app/Livewire/ProductTable.php]
public function actionRules(mixed $row): array
{
    return [
        Rule::editOnClick('name')
            ->when(fn ($row) => $row->is_archived)
            ->disable(),
    ];
}
```

A locked cell renders its value without an editor, and a save request for it is refused on the server.

## Reference

| Method | Description |
| --- | --- |
| `editable(bool\|Closure $when = true, ?Closure $after = null)` | Text editor. |
| `editableAs{Text,Textarea,Number,Date,DateTime,Time,Checkbox,Toggle}($when, $after)` | Editor of that type. |
| `editableAs{Dropdown,MultiSelect}(array\|Closure $options, $when, $after)` | Editor with options. |
| `rules(array\|Closure $rules)` | Validation rules; a closure receives the model. |
| `withoutEditorRules()` | Skip the editor's own type check. |
| `saveUsing(Closure $callback)` | Save yourself: `fn ($model, $value)`. |
| `afterEdit(Closure $callback)` | Runs after a save: `fn ($model, $value)`. |
| `refreshRowOnEdit(bool $refresh = true)` | Re-render the whole row after a save. |

The methods can be chained in any order.
