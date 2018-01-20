# **Tables Schema**

**1. Countries** : This table contains the list of Countries
     This table contains the list of Countries.

|  ColumnName | DataType  |  Remarks |
| ------------ | ------------ | ------------ |
|  CountryId |  Int (pk) |   |
|  Name |  varchar(100) |   |
| IsActive| bit|     |  


**2. States** : This table contains the list of States associated with Country

|  ColumnName | DataType  |  Remarks |
| ------------ | ------------ | ------------ |
| StateId| Int (pk)| |
|  CountryId |  Int (fk) | Referred from Countries Table  |
|  Name |  varchar(100) |   |
| IsActive| bit|     |


**3. Districts** : This table contains the list of Districts associated with States


|  ColumnName | DataType  |  Remarks |
| ------------ | ------------ | ------------ |
| DistrictId| Int (pk)| |
|  StateId|  Int (fk) | Referred from States Table  |
|  Name |  varchar(100) |   |
| IsActive| bit|     |


**4. Samitis** : This table contains the list of Samitis associated with District

|  ColumnName | DataType  |  Remarks |
| ------------ | ------------ | ------------ |
| SamitiId| Int (pk)| |
|  DistrictId|  Int (fk) | Referred from Districts Table  |
|  Name |  varchar(100) |   |
| IsActive| bit|     |
