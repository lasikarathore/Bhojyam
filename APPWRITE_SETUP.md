# Appwrite Database Setup for User Profiles

## Collection Setup

You need to create a collection called `user_profiles` in your Appwrite database with the following structure:

### Collection ID: `user_profiles`
### Database ID: `68a80162002e7f4da4d7`

## Attributes

### Required Attributes:

1. **userId** (String, Required)
   - Type: String
   - Required: Yes
   - Size: 36 characters

2. **userEmail** (String, Required)
   - Type: String
   - Required: Yes
   - Size: 255 characters

3. **userName** (String, Required)
   - Type: String
   - Required: Yes
   - Size: 255 characters

4. **userType** (String, Required)
   - Type: String
   - Required: Yes
   - Size: 50 characters
   - Allowed values: ["startup", "established"]

5. **websiteLink** (String, Optional)
   - Type: String
   - Required: No
   - Size: 500 characters
   - This stores the user's website or LinkedIn profile link
   - Automatically formatted with https:// if not present

6. **startupProfile** (Object, Optional)
   - Type: Object
   - Required: No (only for startup users)
   - Contains: startupName, productIdea, teamSize, primaryGoal, mainChallenge, targetAudience, uniqueness, feature, competition, websiteLink

7. **establishedProfile** (Object, Optional)
   - Type: Object
   - Required: No (only for established company users)
   - Contains: companyName, yourRole, employeeCount, mainChallenge, primaryProduct, userBase, productGoal, biggestChallenge, websiteLink

8. **rawProfileData** (String, Required)
   - Type: String
   - Required: Yes
   - Size: 15000 characters
   - This will store the JSON string of all user answers as backup

9. **createdAt** (String, Required)
   - Type: String
   - Required: Yes
   - Size: 255 characters

10. **updatedAt** (String, Required)
   - Type: String
   - Required: Yes
   - Size: 255 characters

## Permissions

### Read Permissions:
- Users can read their own profile: `user:{{user.$id}}`

### Write Permissions:
- Users can create their own profile: `user:{{user.$id}}`
- Users can update their own profile: `user:{{user.$id}}`

### Delete Permissions:
- Users can delete their own profile: `user:{{user.$id}}`

## Indexes

Create the following indexes for better performance:

1. **userId_index**
   - Attribute: userId
   - Type: Key
   - Orders: ASC

2. **userEmail_index**
   - Attribute: userEmail
   - Type: Key
   - Orders: ASC

3. **userType_index**
   - Attribute: userType
   - Type: Key
   - Orders: ASC

## How to Create in Appwrite Console:

1. Go to your Appwrite Console
2. Navigate to Databases → Your Database (ID: 68a80162002e7f4da4d7)
3. Click "Add Collection"
4. Set Collection ID: `user_profiles`
5. Add all the attributes listed above
6. Set the permissions as specified
7. Create the indexes
8. Save the collection

## Data Flow:

1. User signs up/logs in via Auth.jsx
2. User is redirected to StartupOrNotPage
3. User selects startup or established company
4. User answers profile questions
5. Data is saved to `user_profiles` collection
6. User is redirected to `/analytics` page

## Example Profile Data Structure:

### Startup User Example:
```json
{
  "userId": "68a9cd55bb1e61008383",
  "userEmail": "user@example.com",
  "userName": "John Doe",
  "userType": "startup",
  "websiteLink": "https://innovateinc.com",
  "startupProfile": {
    "startupName": "Innovate Inc.",
    "productIdea": "AI-powered productivity tool for remote teams",
    "teamSize": 5,
    "primaryGoal": "Launch MVP and get first 100 users",
    "mainChallenge": "Managing remote team collaboration effectively",
    "targetAudience": "Remote-first companies with 10-50 employees",
    "uniqueness": "Real-time AI-powered meeting summaries and action items",
    "feature": "Uses GPT-4 to automatically generate meeting notes and follow-up tasks",
    "competition": "Exclusive partnerships with major video conferencing platforms",
    "websiteLink": "https://innovateinc.com"
  },
  "establishedProfile": null,
  "rawProfileData": "{\"startupName\":\"Innovate Inc.\",\"productIdea\":\"AI-powered productivity tool...\"}",
  "createdAt": "2025-01-24T10:00:00.000Z",
  "updatedAt": "2025-01-24T10:00:00.000Z"
}
```

### Established Company User Example:
```json
{
  "userId": "68a9cd55bb1e61008384",
  "userEmail": "manager@company.com",
  "userName": "Jane Smith",
  "userType": "established",
  "websiteLink": "https://globaltechsolutions.com",
  "startupProfile": null,
  "establishedProfile": {
    "companyName": "Global Tech Solutions",
    "yourRole": "Product Manager",
    "employeeCount": 25,
    "mainChallenge": "Streamlining customer onboarding process",
    "primaryProduct": "Enterprise SaaS platform for workflow management",
    "userBase": "Mid-sized tech companies, marketing agencies",
    "productGoal": "Increase user retention and reduce churn rate",
    "biggestChallenge": "High user churn after the first month",
    "websiteLink": "https://globaltechsolutions.com"
  },
  "rawProfileData": "{\"companyName\":\"Global Tech Solutions\",\"yourRole\":\"Product Manager\"...}",
  "createdAt": "2025-01-24T10:00:00.000Z",
  "updatedAt": "2025-01-24T10:00:00.000Z"
}
```
