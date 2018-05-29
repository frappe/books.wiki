FrappeJS has following components. Also refer Frappe Python User Environment to find similarities.

### Desk (Frappe Python)
Landing page for user (after login in case login available),  
In frappe python it is a view with icons.  
In frappe JS it is a 3 column view with set of menu items in first column, listing in second column, and form in third column.

### Form
View to CRUD DocType. Opeining a form shows the fields in doctype.  
Generally 2 column form, 6 fields in a section.

### List View
Listing of doctype instances,it can be filtered as per need. It is a common for users to enter form view from the user filtered listing of docnames/titles.

### Form View
Form has fields, fields are call controls, there are currently following controls:
**Check** : Checkbox can be used as a Boolean with 0 or 1, checked or unchecked.  
**Code** : Code field with more capacity than data, in view it shows field with fixed width characters  
**Currency** : Signed Float field with Currency Symbol  
**Data** : 140 characters data field for storing unicode.  
**Date** : Stores as a string. Stores GMT ISO Date as string. easy for doing operations across time zone.  
**DynamicLink** : It is interdependent field, in which you select a doctype, and it shows avaliable docnames/instances of the selected doctype.  
**File** : File attachment field. Attaches 1 file to doctype and stores relative url of the stored file in field.  
**Float** : Signed Float with precision point.  
**Int** : Signed Integer  
**Link** : Foreign Key, Stores Name of the referenced DocType.  
**Password** : Password type field, Stores string  
**Select** : Select option from drop down options  
**Table** : Shows Rows of Child Table DocType  
**Text** : Text field, bigger capacity than data.  

### Form Modal
Form modal is a Form rendered in a bootstrap modal / Dialog box.
It becomes easy for user to use modal when moving away from form is not expected.

### Print View
Print Preview. like view. Printer priendly view.

### Tree View
DocType which is a `NestedSet` can be represented in a tree view. Tree view is extendible as per the need of nestedset doctype

### Kanban View
It is a scheduling system.
Columns represent stages or any logical sections. They are options of a select field on which the view is based.
The card represents an instance of doctype. It is place in appropriate column as per the selected option.
