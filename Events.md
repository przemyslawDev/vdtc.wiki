### @per-page
* payload:
  Integer - selected number of rows per page
* desciption:
 This event is fired if settings.perPage = true is set
 and the number of rows per page is changed.
### @throw-page
* payload:
  Integer - current page number
* desciption:
 This event is fired when the page is changed.
### @filter
* payload:
  Object 
  ``` Javascript
  { column.name: value, column.name: value, ...}
  ```
  current filtering values
* description:
  This event is fired when the filtering values change.
### @sort
* payload:
  Object
  ``` Javascript
  { column.name: value, column.name: value, ...} value = 'asc' or 'desc'
  ```
* description:
  This event is fired when the sorting values change.