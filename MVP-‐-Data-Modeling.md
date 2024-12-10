Aggressively WIP as of 12/10/2024

# Tables
## User Tables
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

### User Email Validation Status
- id - PK
- statusDescription - string

### User Profile - nullable other than PK & noted
- id - PK
- userLoginId - FK - required
- displayName - string
- pronouns - string

### User Permissions
- id - PK
- userId - FK
- Permissions? Or Groups of permissions? Need to model

### User Characters
- id - PK
- userId - FK
- characterId - FK

### User Games
- id - PK
- userId - FK
- gameId - FK

## Security & Permissions Tables
### Hash Algorithms
- id - PK 
- algoName - string

### Permissions
- id - PK
- name - string

## Character Tables
### Characters
- id - PK
- authorIds - [FK] - userIds

## Game Tables (no pun intended)
### Games
- id - PK
- name - string
- authorIds - [FK] - userIds
- gamePlayers - [FK] - gamePlayerIds
- openSlots - number
- ruleSystemId - FK

### Game Players
- id - PK
- gameId - FK
- userId - FK
- characterId - FK

## Rule System Tables
### Rule Systems
- id - PK
- name - string
- authorIds - [FK] - userIds
- published - bool






