Welcome to the sql-query-scripting-hook wiki!

## Installation

To install this application for your portal, go to the Liferay Marketplace: 

[![icon](https://github.com/slemarchand/sql-query-scripting-hook/wiki/sql-query-scripting-icon.png)](http://www.liferay.com/fr/marketplace/-/mp/application/24615790)

## Usage 

1. Go to the **_Control Panel_** > **_Configuration_** category > **_Server Administration_** section > **_Script_** tab

2. Select **_Sql Query_** for the **_Language_** field

3. Write your SQL query in the **_Script_** text area

4. Push the **_Execute_** button

5. Enjoy ! 

## Script samples

**Script**

    SELECT 
        uuid_, userId, emailAddress 
    FROM 
        User_

**Output**

![output](https://github.com/slemarchand/sql-query-scripting-hook/wiki/output_html.PNG)

***

**Script**

    -- format=csv
    SELECT 
        uuid_, userId, emailAddress 
    FROM 
        User_

**Output**

![output](https://github.com/slemarchand/sql-query-scripting-hook/wiki/output_csv.PNG)

***

**Script**

    -- format=csv
    -- maxRows=1
    SELECT 
        id_, articleId, structureId, templateId
    FROM
        JournalArticle
    ORDER BY id_ DESC

**Output**

![output](https://github.com/slemarchand/sql-query-scripting-hook/wiki/output_maxrows.PNG) 

***

**Script**

    --help

**Output**

![output](https://github.com/slemarchand/sql-query-scripting-hook/wiki/output_help.PNG)

***