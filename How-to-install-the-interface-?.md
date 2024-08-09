WINDOWS : 

- Download **MARGE + marcos_client + marcos_extras + marcos_server** from GITHUB and unzip them.

- Put them in the same folder (eg : MARCOS MARGE)

- Remove "master" from all folder's names (eg : marcos_server-master -> marcos_server)

- Open PowerShell and navigate to the main folder where your files are located: 
>> **`cd path\to\your\folder`**

- Use a recursive command to rename the files by removing .copy from the end: 

WINDOWS : 

>> **`Get-ChildItem -Recurse -Filter *.copy | ForEach-Object {`**
    **`$newName = $_.FullName -replace '\.copy$', ''`**
    **`Rename-Item -Path $_.FullName -NewName $newName`**
**`}`**

LINUX : 

>>**`find . -type f -name "*.copy" -exec sh -c 'mv "" "${0%.copy}" {} \`**


- In main.py : demo=True for the eg.
