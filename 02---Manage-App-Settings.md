# Manage App Settings

The Settings page is dedicated to setup main parameters in the app. It is structured in these following sections

* General Settings
* Metadata
* Attribut
* Mails
* BigQuery

## General Settings

This section permits to setup the general settings

![general](https://github.com/anas3636/softydocs/blob/master/screens/settings/settings_general.PNG)

* Application name : The place to set the name of the application, that is displayed in the welcome page and all through the application itself
* User : The place to set the Google Group that contains the application users
* Admin : The place to set the Google Group that contains the application admins
* Thumbnail : The place to set the cover image of the application, that is displayed in the welcome page
* Section : The place to set the application section. It defines in which section the application will be grouped
* Save : By clicking on this button, you can save the current changes added on this section

## Metadata

This section permits to setup the metadata used in the application documents. Metadata are linked to document version. To add new metadata, these are the fields to be filled

![metadatad](https://github.com/anas3636/softydocs/blob/master/screens/settings/settings_metadata_dialog.PNG)


* Key : The field ID, that stands for a variable name in documents
* Name : The display name, that is seen in document form
* Type : The type of data of this item
* Required : If the metadata will be required to be filled or not
* Close : To close the dialog without saving anything
* Save : To register as a new item in the metadata list

***

Concerning the types : 

* Text
![text](https://github.com/anas3636/softydocs/blob/master/screens/settings/settings_metadata_text.PNG)

* Text area
![textarea](https://github.com/anas3636/softydocs/blob/master/screens/settings/settings_metadata_textarea.PNG)

* Number
![number](https://github.com/anas3636/softydocs/blob/master/screens/settings/settings_metadata_number.PNG)

* Checkbox
![checkbox](https://github.com/anas3636/softydocs/blob/master/screens/settings/settings_metadata_checkbox.PNG)

* Radio Button
![radiobutton](https://github.com/anas3636/softydocs/blob/master/screens/settings/settings_metadata_radio.PNG)

* User picker
![userpicker](https://github.com/anas3636/softydocs/blob/master/screens/settings/settings_metadata_userpicker.PNG)

* Link
![link](https://github.com/anas3636/softydocs/blob/master/screens/settings/settings_metadata_link.PNG)


***

On the metadata list, you can : 

* Move : move up or move down an item to setup its order in document form
* Update
* Delete

![metadata](https://github.com/anas3636/softydocs/blob/master/screens/settings/settings_metadata.PNG)

## Attribut

This section permits to setup the application attributes. Attributes are some general and static data such as countries names, cities, gender, ... They can have hierarchical dependencies such as country with city. To add new metadata, these are the fields to be filled

![attributd](https://github.com/anas3636/softydocs/blob/master/screens/settings/settings_attribut_dialog.PNG)


* Key : The field ID, that stands for a variable name in attributes management page
* Name : The display name, that is seen in attributes management page
* Dependancy : Another attribute on depends that one. Can be null
* Close : To close the dialog without saving anything
* Save : To register as a new item in the attributes list


***

On the attributes list, you can : 

* Update
* Delete

![attribut](https://github.com/anas3636/softydocs/blob/master/screens/settings/settings_attribut.PNG)


## Mails

This section permits to setup the automatic mails that have to be sent

![mails](https://github.com/anas3636/softydocs/blob/master/screens/settings/settings_mails.PNG)

* Tabs : there are three (3) tabs : **new**, **approved**, **rejected**. They concern respectively mails sent for new pending approval, validation or rejection of version
* Mail subject : It indicates the mail subject
* Mail content : The place to set the mail content. There's possibility to inject variables in mail content by preceding the variable by **#** like this "_#land_"
* Metadata checkboxes : It is possible to include a sum-up table of metadata in the mail to be sent, by checking the boxes corresponding to items we want to have in the table
* Save : By clicking on this button, you can save the current changes added on this section

## BigQuery

This section permits to synchronize the database with a BigQuery instance

![bigquery](https://github.com/anas3636/softydocs/blob/master/screens/settings/settings_bigquery.PNG)
