# Nomenclature

## Purpose

Name the parts of an admin panel the same way in designs, code, tasks and conversations, so everyone means the same thing by the same word.

## Terms

| Term          | What it means                                                                                          | Example                                          |
| ------------- | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------ |
| **App**       | Top-level item in the black rail. A self-contained product area                                        | CRM, Work, Inbox, Accounting, Org, Settings      |
| **Module**    | An item in the white panel inside an App. Usually maps to one database table (one list and one item)   | Contacts, Customers, Vehicles, Deals, Quotations |
| **Submodule** | A module nested under another module                                                                   | Templates (under Quotations)                     |
| **Page**      | A single screen of a module: a *list page* or an *item page*                                           | Customers list, a single Customer item           |
| **Tab**       | A routed sub-view inside an item page                                                                  | Customer › Vehicles tab                          |
| **Section**   | A visual block on a page, nothing more                                                                 | the "Address" card on a Customer page            |
| **Feature**   | A capability, not a place you navigate to                                                              | Export, bulk assign, filters, search             |

## Related

- [app.md](app.md)
- [routes.md](routes.md)
- [list-pages.md](list-pages.md)
- [item-pages.md](item-pages.md)
