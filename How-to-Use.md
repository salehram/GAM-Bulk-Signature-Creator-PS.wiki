To update the signatures for all users while using Active-Directory as a source for both users and information, use the following method:  
`.\Add-GAppsUserSignature.ps1 -UserSource AD -InfoSource AD`


To update signature for specific users, while reading user sources from CSV and taking the information only from Active-Directory, use the following method:  
`.\Add-GAppsUserSignature.ps1 -UserSource CSV:<FULL_Path_To_CSV.csv> -InfoSource AD`


To update signature for a specific user only, using AD as source for information, use the following method:  
`.\Add-GAppsUserSignature.ps1 -UserSource EMAIL:user@domain.com -InfoSource AD`


To update the signature for all users using AD as source for users and CSV as source for information, use the following method:  
`.\Add-GAppsUserSignature.ps1 -UserSource AD -InfoSource CSV`

Note: no need to give a filename for CSV in information source, as the generated CSV file from querying the AD for user info switch will have all the information.


To update the signature for all users using CSV as source for users, and CSV as source for information, use the following method:  
`.\Add-GAppsUserSignature.ps1 -UserSource CSV:userInfo.csv -InfoSource CSV`

Note: if you name the CSV file for the user source parameter as “userInfo.csv” then you will only need one CSV file for this process, as the name of the file in the InfoSource parameter is hardcoded for “userInfo.csv”.