| Property      | Type          | Default       | Required      | Description   |
| ------------- | ------------- | ------------- | ------------- | ------------- | 
| pagination    | Object        | Null          | No            | Stores the information needed to render the pagination.  |
| data          | Array         |               | Yes           | Data that will be displayed in the table.  |
| columns       | Array         |               | Yes           | Stores the information about columns properties.  |
| settings      | Object        |               | Yes           | Stores the information about DataTable properties.  |

### Pagination
``` javascript
{
  total: Integer, // number of rows
  current_page: Integer, // current page number
  last_page: Integer // last page number = number of pages
}
```
### Data
``` javascript
[{...},{...},{...},...]
```
### Columns
``` javascript
[
  {
    label: String, // Label for column 
    name: String, // Column identifier // Required
    value: String, // Column value examples: 'some_data.relation.value', 'some_data.value'
    sortable: Boolean, // Display sorting for column or not // Default: false
    filterable: Boolean // Display filtering for column or not // Default: false
    filterableSettings: Object // if filterable is displayed it stores information about filter
    { 
      type: String // 'select' or empty (text input).
      options: // if type is 'select'
      [
        {
          label: String, // Option label
          value: // Option value
        },
        {...},{...},...
      ]  
    }
  }    
]
```
### Settings
``` javascript
{
  perPage: Boolean // Display the ability to select the number of rows per page
}
```