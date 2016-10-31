## Setup
After the boomslang-core and the other components from the boomslang-universe are installed into your eclipse you can start setting up a project. Since groovy code will be generated, your IDE should be able to compile and execute groovy files. Within Eclipse you can start with setting up a new project e.g. of type maven project. 

## Feature DSL 

The feature DSL is used to define test specifications in a .feature file. Before going into the details a sample feature description could look like:


    package samples 
    import org.boomslang.test.CustomerCreation
    import org.boomslang.test.CustomerDetail
    Feature Simple

	    As a "Client manager"
	    I want to "enter the most important customer data"
	    In order to "create a new customer in the system"
	
        Scenario "Create new customer"
		Given I am on the screen CustomerCreation
			when I from the Name textfield I type "John Doe"
			and I from the Title combo I select names "Mr."
			and I from the Submit button I click 
                        then I am on the screen CustomerDetail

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
    
     import org.boomslang.test.CustomerCreation // Import of the screen
     import org.boomslang.test.CustomerCreation.NameOfTabbedPane // Import of the tabbed pane on the screen

### Feature section
The feature section starts with the keyword "Feature" afterwards the name of the feature (that must be the same as the file name) follows. The next three statements have ne effect on the potential automation, in fact, they are a structured documentation of the feature files content. After the keyword "As a" usually the role description of the feature user follows, e.g. "As a Client manager", "As a Manager". In the next line after the keyword "I want to" the actions that should be done are summarized, e.g. "I want to enter the most important customer data", "I want to get a list of all employees currently on vacation". Finally, the purpose of the action described above is stated after the keywords "In order to", e.g. "In order to create a new customer in the system", "In order to do the shift planning".

### Scenario section
The scenario section consists of multiple scenarios for the given feature. 
#### Scenario definition
A sample scenario definition could start like the following example:

     Scenario "Create New Customer"

After the keyword "Scenario" any text can be entered that follows the following conventions
* Only letters a - z and A - Z
* Digits from 0 - 9
* Blanks
* No special characters _,-;.:

#### Given I am on the 
Every Scenario starts with setting an initial context. This context is always a screen that is than used to narrow the scope of available widgets. 
   
    Given I am on the screen CustomerCreation

The statement shown above sets the CustomerCreation screen in the context which means that all proposals that come from this point are specific for this screen. The setting of a context is followed by the command section in which the test scenarios are specified.

If the screen represents a tab of tabbed pane of a component, then the syntax reflects this with a '::' between the component screen and the tab screen:

    Given I am on the tab CustomerView::AddressDetails

#### Component Action Parameter
The commands for the test cases are structured according to the "Command Action Parameter"(CAP) pattern. This pattern not exactly matches the natural english language but allows to propose the correct components, actions and parameters at the current cursor position. The component part always refers to a widget in terms of wireframesketcher and is followed by an action that can be performed on this component. Finally, parameters follow that are specific for the action and for the component on which the action is executed. While the command section is divided into commands and assertions, both follow the CAP pattern. 
##### Component
Components always refer to an wireframesketcher widget or screen.

##### Actions
Actions can be devided into command actions and assertion actions. The first command action of a scenario is always introduced by the keyword "when I", while all following in the same block (successive command actions until an assertion action or screen switch comes are considered a block) start with "and I". In the following the supported command actions will be described in detail.

####### Click Command Action
The click command can be used with all widgets that implement the ClickSupport interface, e.g. button, table. 

     when I from the Submit button I click 

The example shows a click command used to click a button. In this case no parameters are needed, since the button is uniquely identified by its name. In case of clicking a table there could be additional parameters given to specify which table cell should be clicked (s. Table Parameters).

to be continued.....

#### Parameters 
As stated above every action can come with parameters. If and with which parameters an action comes is determined by the component as well as by the action itself. In the following the available parameters are described. 
