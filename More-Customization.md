In order to add a new field or property to the extracted data from Active-Directory, we will need to know the following points before we start working on this activity:

1. The property place holder: this is the string in the signature file that will hold the location of the actual data. with this script, an example for a place holder is: _DisplayName or _Title… these values will be take from the template signature file and then will be replaced in the resulting runtime file.
2. The Active-Directory property name in case of using AD as the source of information. These properties can be taken from Active-Directory by using the PowerShell or any other way of exposing actual Active-Directory object properties.
3. All the lines starting with a hash ( # ), are comments and ignored when executing the script.

In this section, I will use a property called “Manager” from Active-Directory to demonstrate how to make the change.

Before you start doing the change, you need to write the property placeholder string in the original signature.txt file and copy the whole new file to signature-runtime.txt. This can be any string, but it is preferred to be a unique string that reflects the actual value in its place. For our example for the Manager property, I will use _ManagerName placeholder.

In order to do the change, we will need to take a quick look to the code, there will be four (4) code blocks similar to the ones shown below:

The below section is responsible for calling the Active-Directory Get-ADUser cmdlet that will list all the users we have based on the criteria of the baseDN. It is here where the actual properties will be retrieved, and we will start our work at this point.
![](http://i.imgur.com/iVcw5gN.png)

This below section is responsible to assigning values to the variables, then finding the corresponding placeholder for each variable, and replace the placeholder with the correct value from the variable.
![](http://i.imgur.com/UrBqMeV.png)

The first step to add a new property to the script is to actually make the script query Active-Directory about it. Find all the instances of code lines that start with the command:

`Get-ADUser -Filter {mail -eq $UserEmail} -Properties * | Select-Object mail, DisplayName, City, Company,...`

All the instances of this command are located between two comment lines: 

`# Listing AD users to show what we will work on`

You notice the part after “Select-Object”... That is where the properties are getting queried. We will add our property to the set of properties that are currently visible. We want to add the “Manager” property, so our new command will look like:

`Get-ADUser -Filter {mail -eq $UserEmail} -Properties * | Select-Object Manager, mail, DisplayName, City, Company,...`

You will need to do the above change for all instances of this code line.

The next step is to find all instances of variables that are located between the two comment lines:

`# Variables section`  
`...`  
`...`  
`...`  
`# End of variables section`

We will need to add one new line under the last variable line, that variable we will use it for storing our property value.

For our case, we will add the following line:

`$Manager = $Entry.Manager`

Note: The name of the variable can be anything, however, it is better to use a good name that will let you know what is stored in this variable

All the variables section should look like the following after you edit them with the new variable:

`# Variables section`  
`$FullName = $Entry.DisplayName`  
`$EmailAddr = $Entry.mail`  
`$CityName = $Entry.City`  
`$CompanyName = $Entry.Company`  
`$DepartmentName = $Entry.Department`  
`$FaxNo = $Entry.Fax`  
`$HomePhoneNo = $Entry.HomePhone`  
`$MobilePhoneNo = $Entry.MobilePhone`  
`$OfficePhoneNo = $Entry.OfficePhone`  
`$PoBoxNo = $Entry.POBox`  
`$PostalCodeNo = $Entry.PostalCode`  
`$StateName = $Entry.State`  
`$CountryName = $Entry.Country`  
`$StreetAddrDesc = $Entry.StreetAddress`  
`$TitleName = $Entry.Title`  
`$Manager = $Entry.Manager`  
`# End of variables section`  

The last step is to edit all the instances of the code between these two comment lines:

`# Replacing variables section`  
`...`  
`...`  
`...`  
`# End of replacing variables section`  

All what is needed is to copy the last line of code such as:

`(Get-Content signature-runtime.txt) -Replace "_StreetAddress",$StreetAddrDesc | Out-File signature-runtime.txt -Encoding utf8`

And modify it to become like this:

`(Get-Content signature-runtime.txt) -Replace "_ManagerName",$Manager | Out-File signature-runtime.txt -Encoding utf8`

Make sure you do this for all instances of the code blocks similar to this.

Once you finish this edit, the change is now complete, and you should get the value of Manager property showing in the signature of the user or users.
