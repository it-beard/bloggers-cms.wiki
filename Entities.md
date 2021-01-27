The main entity of the system is **Person**

## Person

### Fields
- First name (string)
- Last name (string)
- Third Name (string, отчество)
- Locations (many-to-many)
- Resources (many-to-many)
- Info (text)
- Rate (int) - can be from 0 to 100 and used to understanding how attractable/hot user for the show
- Status (0 - Archived, 1 - Active)
- CreatedAt (UTC DateTime, not null)
- UpdatedAt (UTC DateTime, nullable)
- ArchivedAt (UTC DateTime, nullable)
- UnarchivedAt (UTC DateTime, nullable)


## Location
- To be discussed how to save location in uniq standard (up to the city, without certain address)

### Fields
- Country
- City (from the base???)
- Coordinates - from Google API
- IsDefault (bool) - only one location can be the default


## Resources 
Just a bunch of string links to the internet-resources about\owned by a person. Link validation should be implemented (https://, dot)
- ID
- Name
- Url

### Fields 
- ID
- Link
- Description
