

# reference 

https://blogs.sap.com/2014/11/04/automate-powerdesigner-using-microsoft-powershell-script-create-a-model/

new-object              this command allows us create a new object

add-type                we use this command to load external assembly files.

get-member           given an object, list all its member functions

System.Windows.Automation                                     Contains all automation APIs and definitions
System.Windows.Automation.AutomationElement    Defines a window object.
System.Windows.Automation.ControlType                Defines an control object type. Example: Window, Button, Pane.
System.Windows.Automation.PropertyCondition       Stores condition you want to apply to an object.
System.Windows.Automation.AndCondition              You have two conditions and you want both them to be true.
System.Windows.Automation.OrCondition                You have two conditions and you want one of them to be true.
System.Windows.Automation.TreeScope                  Use this structure to define how to find an object.
