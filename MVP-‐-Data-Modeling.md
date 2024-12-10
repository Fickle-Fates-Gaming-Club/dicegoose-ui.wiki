Aggressively WIP as of 12/9/2024

## Tables
### User Login Data
- id - PK
- loginName - string
- pwHash - string
- hashAlgoId - FK
- pwSalt - string
- emailAddress - string
- confirmationToken - string - null when completed
- tokenGenerationTime - datetime
- emailValidStatusId - FK
- passwordRecoveryToken - string
- recoveryTokenTime - datetime

### User Hash Algorithms
id - PK
algoName - string

### User Email Validation Status
id - PK
statusDescription - string

### User Profile - nullable other than PK & noted
id - PK
userLoginId - FK - required
displayName - string
pronouns - string

### User Characters
id - PK
userId - FK

### User Games
id - PK
userId - FK





