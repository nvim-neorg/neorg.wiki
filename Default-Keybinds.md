<div align="center">

# :keyboard: Neorg Keybinds :keyboard:
A comprehensive list of all keys available in Neorg.

</div>

### Further Reading

To find out how to rebind the available keys consult the [`core.keybinds`](https://github.com/nvim-neorg/neorg/wiki/User-Keybinds) wiki entry.

## Preset `neorg` (default)

### Available in all Files

#### Normal Mode

- `<LocalLeader>nn` - Create a new `.norg` file to take notes in
    - Default map: `<Plug>(neorg.dirman.new-note)`
    - Mnemonic: `N`ew `N`ote

### Available in Norg Files Only

#### Insert Mode

- `<C-d>` - Demote an object recursively.
    - Default map: `<Plug>(neorg.promo.demote)`

- `<C-t>` - Promote an object recursively.
    - Default map: `<Plug>(neorg.promo.promote)`

- `<M-CR>` - Create an iteration of e.g. a list item.
    - Default map: `<Plug>(neorg.itero.next-iteration)`

- `<M-d>` - Insert a link to a date at the current cursor position.
    - Default map: `<Plug>(neorg.tempus.insert-date-insert-mode)`
    - Mnemonic: `D`ate

#### Normal Mode

- `<,` - Demote an object non-recursively.
    - Default map: `<Plug>(neorg.promo.demote)`

- `<<` - Demote an object recursively.
    - Default map: `<Plug>(neorg.promo.demote.nested)`

- `<C-Space>` - Switch the task under the cursor between a select few states
    - Default map: `<Plug>(neorg.qol.todo-items.todo.task-cycle)`

- `<CR>` - Hop to the destination of the link under the cursor
    - Default map: `<Plug>(neorg.esupports.hop.hop-link)`

- `<LocalLeader>id` - Insert a link to a date at the given position.
    - Default map: `<Plug>(neorg.tempus.insert-date)`
    - Mnemonic: `I`nsert `D`ate

- `<LocalLeader>li` - Invert all items in a list. Unlike `<LocalLeader>lt`, inverting a list will respect mixed list items, instead of snapping all list types to a single one.
    - Default map: `<Plug>(neorg.pivot.list.invert)`
    - Mnemonic: `L`ist `I`nvert

- `<LocalLeader>lt` - Toggle a list from ordered <-> unordered
    - Default map: `<Plug>(neorg.pivot.list.toggle)`
    - Mnemonic: `L`ist `T`oggle

- `<LocalLeader>ta` - Mark the task under the cursor as "ambiguous"
    - Default map: `<Plug>(neorg.qol.todo-items.todo.task-ambiguous)`
    - Mnemonic: mark `T`ask as ambiguous

- `<LocalLeader>tc` - Mark the task under the cursor as "cancelled"
    - Default map: `<Plug>(neorg.qol.todo-items.todo.task-cancelled)`
    - Mnemonic: mark `T`ask as `C`ancelled

- `<LocalLeader>td` - Mark the task under the cursor as "done"
    - Default map: `<Plug>(neorg.qol.todo-items.todo.task-done)`
    - Mnemonic: mark `T`ask as `D`one

- `<LocalLeader>th` - Mark the task under the cursor as "on-hold"
    - Default map: `<Plug>(neorg.qol.todo-items.todo.task-on-hold)`
    - Mnemonic: mark `T`ask as on `H`old

- `<LocalLeader>ti` - Mark the task under the cursor as "important"
    - Default map: `<Plug>(neorg.qol.todo-items.todo.task-important)`
    - Mnemonic: mark `T`ask as `I`mportant

- `<LocalLeader>tp` - Mark the task under the cursor as "pending"
    - Default map: `<Plug>(neorg.qol.todo-items.todo.task-pending)`
    - Mnemonic: mark `T`ask as `P`ending

- `<LocalLeader>tr` - Mark the task under the cursor as "recurring"
    - Default map: `<Plug>(neorg.qol.todo-items.todo.task-recurring)`
    - Mnemonic: mark `T`ask as `R`ecurring

- `<LocalLeader>tu` - Mark the task under the cursor as "undone"
    - Default map: `<Plug>(neorg.qol.todo-items.todo.task-undone)`
    - Mnemonic: mark `T`ask as `U`ndone

- `<M-CR>` - Same as `<CR>`, except open the destination in a vertical split
    - Default map: `<Plug>(neorg.esupports.hop.hop-link.vsplit)`

- `>.` - Promote an object non-recursively.
    - Default map: `<Plug>(neorg.promo.promote)`

- `>>` - Promote an object recursively.
    - Default map: `<Plug>(neorg.promo.promote.nested)`

#### Visual Mode

- `<` - Demote objects in range.
    - Default map: `<Plug>(neorg.promo.demote.range)`

- `>` - Promote objects in range.
    - Default map: `<Plug>(neorg.promo.promote.range)`

