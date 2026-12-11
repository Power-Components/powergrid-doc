---
title: Pagination
description: Divide large datasets into pages with per-page controls, record counts, and a customizable paginator.
---

# Pagination

[[toc]]

## Enabling Pagination

Chain `showPerPage()` on `PowerGrid::footer()` to enable the paginator and the per-page dropdown.

```php [app/Livewire/ProductTable.php]
use PowerComponents\LivewirePowerGrid\PowerGridComponent;
use PowerComponents\LivewirePowerGrid\Facades\PowerGrid; // [!code ++]

class ProductTable extends PowerGridComponent
{
    public function setUp(): array
    {
        return [
            PowerGrid::footer()// [!code ++]
                 ->showPerPage(perPage: 10, perPageValues: [0, 50, 100, 500]), // [!code ++]
        ];
    }
}
```

`$perPage` is the default page size (default `10`). `$perPageValues` is the dropdown (default `[10, 25, 50, 100, 0]`). `0` is "show all".

::: tip
If `$perPage` is missing from `$perPageValues`, PowerGrid adds it.
:::

Config `max_per_page` (default `1000`) caps rows fetched in one request. Set `0` to disable the cap. See [Max Per Page](/powergrid/configuration-options.html#max-per-page).

## Disabling Pagination

Without `showPerPage()`, the per-page dropdown is hidden but rows are still paginated, 10 per page. To render every row on one page, use `showPerPage(0, [0])`. `max_per_page` still caps the rows.

```php [app/Livewire/ProductTable.php]
use PowerComponents\LivewirePowerGrid\PowerGridComponent;
use PowerComponents\LivewirePowerGrid\Facades\PowerGrid; // [!code ++]

class ProductTable extends PowerGridComponent
{
    public function setUp(): array
    {
        return [
            PowerGrid::footer()// [!code ++]
                 ->showPerPage(perPage: 0, perPageValues: [0]) // [!code ++]
                 ->showRecordCount(mode: 'full'),
        ];
    }
}
```

## Record Count

Chain `showRecordCount()` on `PowerGrid::footer()`.

| Mode  | Description                                     |
| ----- | ----------------------------------------------- |
| full  | Full sentence: _Showing 1 to 10 of 100 Results_ |
| short | Short: _1 - 10 │ 100_                           |
| min   | Minimal: _1 - 10_                               |

```php [app/Livewire/ProductTable.php]
use PowerComponents\LivewirePowerGrid\PowerGridComponent;
use PowerComponents\LivewirePowerGrid\Facades\PowerGrid; // [!code ++]

class ProductTable extends PowerGridComponent
{
    public function setUp(): array
    {
        return [
            PowerGrid::footer()// [!code ++]
                 ->showRecordCount(mode: 'full'), // [!code ++]
        ];
    }
}
```

## Cursor Pagination

Chain `cursorPagination()` on `PowerGrid::footer()` to page with Laravel's [cursor paginator](https://laravel.com/docs/pagination#cursor-pagination). Instead of an offset, each page starts after the last row of the previous one. Deep pages stay fast on large tables, and no `count` query runs.

```php [app/Livewire/ProductTable.php]
use PowerComponents\LivewirePowerGrid\PowerGridComponent;
use PowerComponents\LivewirePowerGrid\Facades\PowerGrid; // [!code ++]

class ProductTable extends PowerGridComponent
{
    public function setUp(): array
    {
        return [
            PowerGrid::footer()// [!code ++]
                ->showPerPage(perPage: 25, perPageValues: [25, 50, 100])// [!code ++]
                ->cursorPagination(), // [!code ++]
        ];
    }
}
```

Without a total, the footer shows only **Previous** and **Next** buttons: no page numbers, and no [record count](#record-count) even when `showRecordCount()` is set. The per-page dropdown still works.

- **Order.** A cursor needs a unique order, so PowerGrid adds the primary key as the last sort, in the direction of the current sort. Rows that share a sort value are never repeated or skipped.
- **Sorting.** Changing the sort starts over from the first page, since the cursor holds the values of the old sort.
- **URL.** The cursor uses the [page name](#url-page-parameter) set with `pageName()`.
- **Datasources.** Only Eloquent and Query Builder datasources page by cursor. Collection and [Laravel Scout](/data-management/searching-data.html#laravel-scout) datasources, and the "All" per-page option (`0`), keep the regular paginator.

::: warning
Laravel's cursor paginator has its own limits on the order: sort columns must not contain `null` values, and sorting by an expression needs that expression aliased in the `select`. See [Cursor vs. Offset Pagination](https://laravel.com/docs/pagination#cursor-vs-offset-pagination).
:::

A [custom pagination view](#custom-pagination-component) receives a cursor paginator here. Link its buttons with `previousCursor()` and `nextCursor()`:

```blade [resources/views/components/pagination.blade.php]
@if ($paginator->nextCursor())
    <button wire:click="setPage('{{ $paginator->nextCursor()->encode() }}', '{{ $paginator->getCursorName() }}')">
        Next
    </button>
@endif
```

## URL Page Parameter

`pageName()` changes the query-string key (default `page`). Use it when two tables share a page so their paginators do not collide. Non-alphanumeric characters are stripped; an empty result falls back to `page`.

The example below yields `?productPage=2&userPage=5`.

::: code-group

```php [ProductTable.php]
use PowerComponents\LivewirePowerGrid\PowerGridComponent;
use PowerComponents\LivewirePowerGrid\Facades\PowerGrid; // [!code ++]

class ProductTable extends PowerGridComponent
{
    public function setUp(): array
    {
        return [
            PowerGrid::footer()// [!code ++:2]
                ->pageName('productPage'),
        ];
    }
}
```

```php [UserTable.php]
use PowerComponents\LivewirePowerGrid\PowerGridComponent;
use PowerComponents\LivewirePowerGrid\Facades\PowerGrid; // [!code ++]

class UserTable extends PowerGridComponent
{
    public function setUp(): array
    {
        return [
            PowerGrid::footer()// [!code ++:2]
                ->pageName('userPage'),
        ];
    }
}
```

```php [my-view.blade.php]
<div>
    <livewire:product-table />// [!code ++:2]
    <livewire:user-table />
</div>
```

:::

## Custom Pagination Component

Chain `pagination()` on `PowerGrid::footer()` and pass a view path. The view receives `$perPage` and `$perPageValues`.

```php [app/Livewire/ProductTable.php]
use PowerComponents\LivewirePowerGrid\PowerGridComponent;
use PowerComponents\LivewirePowerGrid\Facades\PowerGrid; // [!code ++]

class ProductTable extends PowerGridComponent
{
    public function setUp(): array
    {
        return [
            PowerGrid::footer()// [!code ++]
                ->showPerPage(25)// [!code ++]
                ->showRecordCount()// [!code ++]
                ->pagination(viewPath: 'components.pagination'),// [!code ++]
        ];
    }
}
```
