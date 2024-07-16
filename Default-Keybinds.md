<div align="center">

# :keyboard: Neorg Keybinds :keyboard:
A comprehensive list of all keys available in Neorg.

</div>

### Further Reading

To find out how to rebind the available keys consult the [`core.keybinds`](https://github.com/nvim-neorg/neorg/wiki/User-Keybinds) wiki entry.

## Preset `neorg` (default)

### Available in all Files

#### Normal Mode

- <details>
  <summary>

  #### `<LocalLeader>nn` - Create a new `.norg` file to take notes in

  </summary>

  - Default map: `<Plug>(neorg.dirman.new-note)`
  - Mnemonic: `N`ew `N`ote

  </details>

### Available in Norg Files Only

#### Insert Mode

- <details>
  <summary>

  #### `<C-d>` - Demote an object recursively.

  </summary>

  - Default map: `<Plug>(neorg.promo.demote)`

  </details>

- <details>
  <summary>

  #### `<C-t>` - Promote an object recursively.

  </summary>

  - Default map: `<Plug>(neorg.promo.promote)`

  </details>

- <details>
  <summary>

  #### `<M-CR>` - Create an iteration of e.g. a list item.

  </summary>

  - Default map: `<Plug>(neorg.itero.next-iteration)`

  </details>

- <details>
  <summary>

  #### `<M-d>` - Insert a link to a date at the current cursor position.

  </summary>

  - Default map: `<Plug>(neorg.tempus.insert-date-insert-mode)`
  - Mnemonic: `D`ate

  </details>

#### Normal Mode

- <details>
  <summary>

  #### `<,` - Demote an object non-recursively.

  </summary>

  - Default map: `<Plug>(neorg.promo.demote)`

  </details>

- <details>
  <summary>

  #### `<<` - Demote an object recursively.

  </summary>

  - Default map: `<Plug>(neorg.promo.demote.nested)`

  </details>

- <details>
  <summary>

  #### `<C-Space>` - Switch the task under the cursor between a select few states

  </summary>

  - Default map: `<Plug>(neorg.qol.todo-items.todo.task-cycle)`

  </details>

- <details>
  <summary>

  #### `<CR>` - Hop to the destination of the link under the cursor

  </summary>

  - Default map: `<Plug>(neorg.esupports.hop.hop-link)`

  </details>

- <details>
  <summary>

  #### `<LocalLeader>id` - Insert a link to a date at the given position.

  </summary>

  - Default map: `<Plug>(neorg.tempus.insert-date)`
  - Mnemonic: `I`nsert `D`ate

  </details>

- <details>
  <summary>

  #### `<LocalLeader>li` - Invert all items in a list. Unlike `<LocalLeader>lt`, inverting a list will respect mixed list items, instead of snapping all list types to a single one.

  </summary>

  - Default map: `<Plug>(neorg.pivot.list.invert)`
  - Mnemonic: `L`ist `I`nvert

  </details>

- <details>
  <summary>

  #### `<LocalLeader>lt` - Toggle a list from ordered <-> unordered

  </summary>

  - Default map: `<Plug>(neorg.pivot.list.toggle)`
  - Mnemonic: `L`ist `T`oggle

  </details>

- <details>
  <summary>

  #### `<LocalLeader>ta` - Mark the task under the cursor as "ambiguous"

  </summary>

  - Default map: `<Plug>(neorg.qol.todo-items.todo.task-ambiguous)`
  - Mnemonic: mark `T`ask as ambiguous

  </details>

- <details>
  <summary>

  #### `<LocalLeader>tc` - Mark the task under the cursor as "cancelled"

  </summary>

  - Default map: `<Plug>(neorg.qol.todo-items.todo.task-cancelled)`
  - Mnemonic: mark `T`ask as `C`ancelled

  </details>

- <details>
  <summary>

  #### `<LocalLeader>td` - Mark the task under the cursor as "done"

  </summary>

  - Default map: `<Plug>(neorg.qol.todo-items.todo.task-done)`
  - Mnemonic: mark `T`ask as `D`one

  </details>

- <details>
  <summary>

  #### `<LocalLeader>th` - Mark the task under the cursor as "on-hold"

  </summary>

  - Default map: `<Plug>(neorg.qol.todo-items.todo.task-on-hold)`
  - Mnemonic: mark `T`ask as on `H`old

  </details>

- <details>
  <summary>

  #### `<LocalLeader>ti` - Mark the task under the cursor as "important"

  </summary>

  - Default map: `<Plug>(neorg.qol.todo-items.todo.task-important)`
  - Mnemonic: mark `T`ask as `I`mportant

  </details>

- <details>
  <summary>

  #### `<LocalLeader>tp` - Mark the task under the cursor as "pending"

  </summary>

  - Default map: `<Plug>(neorg.qol.todo-items.todo.task-pending)`
  - Mnemonic: mark `T`ask as `P`ending

  </details>

- <details>
  <summary>

  #### `<LocalLeader>tr` - Mark the task under the cursor as "recurring"

  </summary>

  - Default map: `<Plug>(neorg.qol.todo-items.todo.task-recurring)`
  - Mnemonic: mark `T`ask as `R`ecurring

  </details>

- <details>
  <summary>

  #### `<LocalLeader>tu` - Mark the task under the cursor as "undone"

  </summary>

  - Default map: `<Plug>(neorg.qol.todo-items.todo.task-undone)`
  - Mnemonic: mark `T`ask as `U`ndone

  </details>

- <details>
  <summary>

  #### `<M-CR>` - Same as `<CR>`, except open the destination in a vertical split

  </summary>

  - Default map: `<Plug>(neorg.esupports.hop.hop-link.vsplit)`

  </details>

- <details>
  <summary>

  #### `>.` - Promote an object non-recursively.

  </summary>

  - Default map: `<Plug>(neorg.promo.promote)`

  </details>

- <details>
  <summary>

  #### `>>` - Promote an object recursively.

  </summary>

  - Default map: `<Plug>(neorg.promo.promote.nested)`

  </details>

#### Visual Mode

- <details>
  <summary>

  #### `<` - Demote objects in range.

  </summary>

  - Default map: `<Plug>(neorg.promo.demote.range)`

  </details>

- <details>
  <summary>

  #### `>` - Promote objects in range.

  </summary>

  - Default map: `<Plug>(neorg.promo.promote.range)`

  </details>

