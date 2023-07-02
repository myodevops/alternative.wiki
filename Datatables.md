You can use the <x-alternative-datatable> Laravel Blade control of the Alternative package for creating a datatables with few easy passages. Here is the mindmap of that is necessary:
```mermaid
mindmap
  root((datatable))
    API
      WS GET for the list 
      WS GET for the single record
      WS GET for deleting
      WS POST for creating/saving record
    Wiew
      Head definition
      modal form for deleting record
      modal form for editing record
      datatable definition
      datatable script definition
```