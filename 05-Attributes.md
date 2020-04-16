# Attributes page

As we've seen in the **Manage App Settings** section, attributes are static data we have to provide as countries, cities, gender...

![attributes](https://github.com/anas3636/softydocs/blob/master/screens/attributes/attributes.PNG)

On the top, we have a dropdown list of attributes already set in Settings. The table is a list of values related to the current attribute. We have possibility to
* Update an item
* Delete an item

## Adding an attribut

By hitting **+** button, we can create a new item related to the current attribute selected

![attributesnew](https://github.com/anas3636/softydocs/blob/master/screens/attributes/attributes_new.PNG)

* Name : It stands for the display name
* Value : It stands for the key we will use
* Dependency : Only when the attribute selected has been set with dependency to another in Settings, we have possibility to choose which value of the dependency attribute the item in creation depends on. For example, if we are adding a city, and the _city_ attribute depends on _country_ attribute, we can now choose **Morocco** as the dependency of **Rabat**
* Close : Close without saving
* Save : Create a new item

## Attribut an dependences

Dependences are the soltion that has been implemented to resolve the hearchy issue in attributs.

For Example let's say that :

Your business is devided by Region then by Country then By City Then By Factory 
* Start by creating this four attributs in **App Settings** (Region, Country, City, Factory) 
* Country should depend on Region
* City should depend on Country
* Factory should depend on City
* Then fill the Attributes

The result is the following :

## Attributs mass Upload

By hitting the cloud-form button, we can import attributes values from a CSV file

![attributesimport](https://github.com/anas3636/softydocs/blob/master/screens/attributes/attributes_import.PNG)

* Close : Close without saving
* Save : Import values from file

![attributesfile](https://github.com/anas3636/softydocs/blob/master/screens/attributes/attributes_file.PNG)

The file should conform to the preceding model

* Name
* Value
* Key
* Dependency