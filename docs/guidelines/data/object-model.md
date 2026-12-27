---
topic: object-model
status: proposed
since: 2.0
summary: New persistent objects extend icms_ipf_Object with an icms_ipf_Handler; icms_core_Object is for existing core classes only.
---

## Rule
Model new persistent data as an `icms_ipf_Object` subclass with an `icms_ipf_Handler`, declaring every field with `initVar()`. Do not create new subclasses of `icms_core_Object` or `icms_core_ObjectHandler`.

## Do / Don't
- ✓ An IPF object and handler in a module:
  ```php
  class mod_news_Item extends icms_ipf_Object {
      public function __construct(&$handler) {
          parent::__construct($handler);
          $this->quickInitVar('item_id', XOBJ_DTYPE_INT, true);
          $this->quickInitVar('title', XOBJ_DTYPE_TXTBOX, true);
      }
  }
  class mod_news_ItemHandler extends icms_ipf_Handler {
      public function __construct(&$db) {
          parent::__construct($db, 'item', 'item_id', 'title', 'summary', 'news');
      }
  }
  ```
- ✗ `class NewsItem extends icms_core_Object` with a hand-written `icms_core_ObjectHandler` that builds its own SQL
- ✗ `XoopsObject` and `XoopsObjectHandler`

## Why
Current state on this branch (see "Counts in Why sections" in the README):

| Direct subclasses of | Name in the `Icms\` namespace | Classes |
|---|---|---|
| `icms_core_Object` | `Icms\Core\Entity` | 18 |
| `icms_core_ObjectHandler` | `Icms\Core\EntityHandler` | 18 |
| `icms_ipf_Object` | `Icms\Ipf\Entity` | 12 |
| `icms_ipf_Handler` | `Icms\Ipf\Handler` | 12 |

In 2.1 the `Object` classes were renamed to `Entity`; the old names are aliases of the same classes. `icms_ipf_Object` is itself one of the subclasses of `icms_core_Object`, and the same goes for the handlers. `XoopsObject` only occurs in comments of three language files.

The IPF (ImpressCMS Persistable Framework) gives an object its storage, forms (`getForm()`), admin tables (`icms_ipf_view_Table`), permissions and SEO support from one field definition. `icms_core_Object` only holds variables, so every class built on it needs a hand-written handler with its own SQL. The older core classes (users, groups, modules, configuration) are still built on `icms_core_Object`; this rule does not ask to convert them.

Options for the core team:
1. **IPF for all new persistent objects** (this draft).
2. **IPF for module objects, `icms_core_Object` still allowed in the core libraries**, where IPF features are rarely needed.
