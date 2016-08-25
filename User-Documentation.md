## Setup
After the boomslang-core and the other components from the boomslang-universe are installed into your eclipse you can start setting up a project. Since groovy code will be generated, your IDE should be able to compile and execute groovy files. Within Eclipse you can start with setting up a new project e.g. of type maven project. 

## Feature DSL 

The feature DSL is used to define test specifications in a .feature file. Before going into the details a sample feature description could look like:


    package samples 
    import org.boomslang.test.Simple
    import org.boomslang.test.CustomerDetail
    Feature Simple

	    As a "Frontdesk employee"
	    I want to "enter the most important customer data"
	    In order to "create a new customer in the system"
	
        Scenario "Create new customer"
		Given I am on the Simple screen 
			when I from the Name textfield I type "John Doe"
			and I from the Title combo I select names "Mr."
			and I from the Submit button I click 
                        then I am on the CustomerDetail screen

Every feauture file contains the following sections:
* Package declaration
* Import section
* Feature section
* Scenario section

### Package declaration
The package declaration specifies the location of the feature file in the surounding project. The package declaration can be added automatically. In an empty file do the following steps to automatically add the package declaration:
* Place the cursor at the beginning of the file. Hit CTRL + SPACE --> `package` is automatically written at the beginning
* Enter a space
* Hit CTRL + SPACE again and the package name is added

### Import section
The import section contains fullqualified references to all imported screen files. Further, if there are nested elements on a screen like table or tabbed panes the name of the tabbed pane name also needs to be imported. The later is needed to make sure that the contained elements like tabs can also be accessed in the feature file.
    
     import org.boomslang.test.Simple // Import of the screen
     import org.boomslang.test.Simple.NameOfTabbedPane // Import of the tabbed pane on the screen

