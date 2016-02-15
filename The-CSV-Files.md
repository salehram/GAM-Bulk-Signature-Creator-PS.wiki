The script uses two CSV files, both are automatically generated, one is automatically generated but both can be created manually in case of using the CSV parameters for user and information sources.


**userInfo.csv:**  
This file will be automatically generated when using AD as user source, and will be read whether we selected AD or CSV as information source. This file will not be deleted after the process is complete, so it can be copied and used with something else, as it is containing useful information about users and their details. In case of using CSV file as information source, this file will have to be manually created and filled with the correct information according to the following format:  
![](http://i.imgur.com/lqtrBvm.png)
    `mail,DisplayName,City,Company,Department,Fax,HomePhone,MobilePhone,OfficePhone,POBox,PostalCode,State,Country,StreetAddress,Title,IPPhone`

**userList.csv:**  
This file is required in case of using CSV as user list source. The format of this file should be as follows:  
![](http://i.imgur.com/iWNLwY8.png)

EmailAddress  
email1@domain.com  
email2@domain.com  
email3@domain.com  

This file can be named anything, but it is required not to have spaces in the name, otherwise the script will fail. 

